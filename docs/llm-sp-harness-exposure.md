# LLM SP 추가 → 인증 → 정보 수집 → 하네스 노출 : 현황 검토 및 설계안

- 작성일: 2026-08-24
- 대상 저장소: `muzaby/mock`
- 검토 요청: "LLM SP 추가 시 인증 후 내부적으로 여러 fetch를 통해 url / token / model 정보를 읽은 뒤
  하네스(모델 & 엔진)에 노출하려 한다. 구현이 진행되었는지, 됐다면 어떻게 추가할지 검토"

---

## 1. 결론 (요약)

**구현은 전혀 진행되지 않았습니다.** 저장소는 초기 커밋 1개(`README.md`, `.gitignore`)뿐이며,
`identity/`, `llm/` 디렉터리도 아직 존재하지 않습니다. 따라서 "추가" 가 아니라 **바닥부터 신설**이며,
LLM SP 하나만 만들 수는 없고 **선행 의존물인 SSO IdP mock 부터** 필요합니다.

아래 3~9절에 신설 설계안을 정리했습니다.

---

## 2. 조사 근거 (현황)

| 확인 항목 | 결과 |
| --- | --- |
| 전체 커밋 | `b846946 init: mock 서비스 저장소 초기 구성` 1개 |
| 추적 파일 | `README.md`, `.gitignore` 뿐 |
| 원격 브랜치 | `main` 만 존재 (작업 브랜치는 init 커밋과 동일 지점) |
| PR / Issue | 0건 |
| `identity/`, `llm/` 디렉터리 | 없음 |
| Bun 프로젝트 스캐폴딩(`package.json`, `bun.lockb`, `Dockerfile`, `docker-compose.yml`) | 없음 |

README에 선언된 방향성(카테고리 구조, "SP별 독립 session", "SP별 service token",
`llm/openai-compatible` 예시)만 있고 **코드·설정·fixture는 0** 입니다.

---

## 3. 요구 흐름 해석

검토 요청의 문장을 단계로 분해하면 다음과 같습니다. (아래 용어 정의가 실제와 다르면 8절 확인 필요 사항 참고)

```
[1] LLM SP 등록 요청
      ↓
[2] 인증 (SSO/OIDC) — 사용자 로그인, SP별 세션 확립
      ↓
[3] 내부 fetch 체인 (여러 번)
      3-1. SP 서비스 토큰 발급   → token
      3-2. SP 설정/디스커버리 조회 → url (API base URL)
      3-3. 모델 목록 조회        → model[] (+ engine 매핑)
      ↓
[4] 정규화 후 하네스(모델 & 엔진)에 노출
```

여기서 **[2]~[3]은 mock이 제공해야 할 서버 측**이고, **[4]는 애플리케이션(하네스 소비자) 측**입니다.
이 저장소의 책임은 [2]~[3]을 **재현 가능하게** 만드는 것이며, 추가로 [4]의 기대 결과를
**골든 픽스처**로 제공하면 계약 테스트가 가능해집니다(6절).

핵심 설계 원칙: **fetch 체인의 각 leg를 독립 엔드포인트로 분리**해야
"토큰은 받았는데 모델 조회만 실패" 같은 부분 실패 시나리오를 정확히 겨냥할 수 있습니다.

---

## 4. Mock이 제공해야 하는 엔드포인트 (fetch 체인 leg별)

| Leg | 엔드포인트 | 인증 | 반환 | 대응 정보 |
| --- | --- | --- | --- | --- |
| 0 | `GET /.well-known/openid-configuration` | 없음 | OIDC 메타데이터 | (디스커버리) |
| 1 | `GET /oidc/authorize` → 로그인 → `GET /sp/{spId}/callback?code=` | 없음 → 코드 | SP 세션 쿠키 | **인증** |
| 2 | `POST /sp/{spId}/service-token` | SP 세션 | `{ service_token, token_type, expires_in }` | **token** |
| 3 | `GET /sp/{spId}/config` | service token | `{ api_base_url, auth_scheme, models_endpoint, capabilities }` | **url** |
| 4 | `GET {api_base_url}/v1/models` | service token | OpenAI 호환 목록 + 확장 필드 | **model** |
| 5 | `GET {api_base_url}/v1/models/{id}` (선택) | service token | 모델 상세 / 엔진 정보 | **engine** |
| 6 | `POST {api_base_url}/v1/chat/completions` | service token | 최소 응답 (연결 검증용) | 헬스체크 |

### Leg 2 응답 예시 — SP별 독립 service token

```json
{
  "service_token": "svc_sp-alpha_5f3c...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "scope": "llm:invoke llm:list-models"
}
```

### Leg 3 응답 예시 — url 및 능력 정보

```json
{
  "sp_id": "sp-alpha",
  "api_base_url": "http://localhost:8081/sp/sp-alpha/api",
  "auth_scheme": "bearer",
  "models_endpoint": "/v1/models",
  "capabilities": { "streaming": true, "tool_calling": true, "embedding": false }
}
```

### Leg 4 응답 예시 — model + engine 매핑

OpenAI 호환 스키마를 유지하되, 하네스가 필요로 하는 **engine** 은 벤더 확장 필드로 싣습니다.

```json
{
  "object": "list",
  "data": [
    {
      "id": "alpha-chat-large",
      "object": "model",
      "created": 1756000000,
      "owned_by": "sp-alpha",
      "x_engine": "vllm-0.6",
      "x_context_window": 128000,
      "x_max_output_tokens": 8192,
      "x_status": "ready"
    },
    {
      "id": "alpha-chat-small",
      "object": "model",
      "owned_by": "sp-alpha",
      "x_engine": "tgi-2.3",
      "x_context_window": 32000,
      "x_status": "degraded"
    }
  ]
}
```

---

## 5. 하네스 노출 계약 (모델 & 엔진)

애플리케이션이 위 체인을 모두 통과한 뒤 하네스에 넘길 정규화 형태를 다음과 같이 제안합니다.

```ts
type HarnessProvider = {
  spId: string;
  displayName: string;
  baseUrl: string;                      // leg 3
  auth: {
    type: "bearer";
    tokenRef: string;                   // raw token 직접 노출 대신 참조(9절 리스크 2)
    expiresAt: string;                  // ISO8601
  };
  models: HarnessModel[];               // leg 4~5
  fetchedAt: string;
};

type HarnessModel = {
  key: string;                          // `${spId}:${id}` — 다중 SP 충돌 방지(9절 리스크 4)
  id: string;                           // SP가 부르는 원래 모델 id
  displayName: string;
  engine: string;                       // 서빙 백엔드 식별자
  contextWindow: number;
  maxOutputTokens: number;
  capabilities: {
    chat: boolean; embedding: boolean; streaming: boolean;
    toolCalling: boolean; vision: boolean;
  };
  status: "ready" | "degraded" | "unavailable";
};
```

**mock 측 편의 엔드포인트 (권장)**

```
GET /sp/{spId}/harness-descriptor   →  위 HarnessProvider 를 완전히 조립한 기대값
```

이것은 실제 제품 흐름의 일부가 아니라 **테스트 기준값(골든 픽스처)** 입니다.
애플리케이션이 leg 1~5를 직접 순회해 조립한 결과를 이 응답과 diff 하면
"여러 fetch → 하네스 노출" 전체 파이프라인을 한 번에 계약 검증할 수 있습니다.

---

## 6. 디렉터리 및 구성 제안

README의 기술 기준(Bun + TypeScript, Docker 우선, 오픈소스 조합 우선)에 맞춘 구조입니다.

```
mock/
├── identity/
│   └── sso/                       # 선행 의존물: OIDC IdP
│       ├── docker-compose.yml     # Keycloak(또는 Dex) 이미지 사용 — 자체 구현 지양
│       ├── realm/realm-export.json# 선언적 realm/client(SP) fixture
│       └── README.md
└── llm/
    └── sp-gateway/                # LLM SP: 인증 연동 + 디스커버리 + OpenAI 호환 API
        ├── src/
        │   ├── server.ts          # Bun.serve 진입점
        │   ├── auth/session.ts    # SP별 독립 세션
        │   ├── auth/service-token.ts
        │   ├── discovery/config.ts
        │   ├── discovery/models.ts
        │   ├── openai/chat.ts     # 최소 chat/completions
        │   ├── harness/descriptor.ts
        │   └── scenario.ts        # 시나리오 스위치
        ├── fixtures/
        │   ├── sps.yaml           # SP별 endpoint / token 정책 / 권한
        │   └── models.yaml        # 모델 ↔ 엔진 매핑
        ├── docker-compose.yml
        └── README.md
```

- IdP는 **Keycloak 이미지 + realm import** 로 해결(README의 "오픈소스 적극 활용" 원칙).
- SP 게이트웨이는 OpenAI 호환 응답 + 커스텀 디스커버리 + 시나리오 주입이 동시에 필요하므로
  **`Bun.serve` 자체 구현이 정당화되는 영역**입니다.
- 각 mock은 자체 `docker-compose.yml`로 독립 실행 가능해야 합니다(README 운영 원칙).

### 시나리오 선택 방식

전역 상태 오염을 피하기 위해 **요청 단위 선택**을 권장합니다.

```
X-Mock-Scenario: token_expired        # 헤더 방식 (권장)
GET /sp/sp-alpha/config?scenario=slow # 쿼리 방식 (브라우저 수동 테스트용)
```

---

## 7. 시나리오 fixture 매트릭스

README가 요구하는 정상 / 실패 / 지연 / 만료를 leg별로 겨냥합니다.

| 시나리오 | 겨냥 leg | 동작 | 검증 목적 |
| --- | --- | --- | --- |
| `ok` | 전체 | 정상 | 해피 패스 |
| `auth_required` | 1 | 세션 없음 → 302/401 | 미인증 시 SP 추가 차단 |
| `session_expired` | 2 | SP 세션 만료 → 401 | 재로그인 유도 |
| `token_expired` | 3,4 | 토큰 TTL 초과 → 401 | 토큰 자동 재발급 처리 |
| `token_rotating` | 2 | 호출마다 토큰 회전 | 캐시된 토큰 무효화 |
| `config_5xx` | 3 | 500 | url 획득 실패 시 롤백 여부 |
| `models_5xx` | 4 | 500 | **부분 실패** — url/token은 성공, model만 실패 |
| `models_slow` | 4 | 지연(기본 3s, `?delay=` 조정) | 타임아웃 / 로딩 UX |
| `models_empty` | 4 | 빈 목록 | 모델 0개 SP 노출 처리 |
| `models_paginated` | 4 | 커서 페이징 | 다중 fetch 루프 |
| `engine_missing` | 4,5 | `x_engine` 누락 | 엔진 미상 시 fallback |
| `model_forbidden` | 4 | 일부 모델 403 | SP별 권한 차등 |
| `duplicate_model_id` | 4 | 서로 다른 SP가 동일 id | 하네스 네임스페이싱 |
| `status_degraded` | 4 | `x_status: degraded` | 상태 뱃지/라우팅 제외 |

---

## 8. 확인 필요 사항 (선행 결정)

아래는 설계를 확정하기 전에 사실 확인이 필요한 항목입니다. 현 저장소만으로는 확인 불가합니다.

1. **하네스의 실제 스키마** — "모델 & 엔진"의 정확한 필드 정의. 5절 `HarnessModel`은 일반적인
   형태로 제안한 것이며, 실제 하네스 타입에 맞춰야 합니다. (engine = 서빙 백엔드인지,
   라우팅 대상인지, 별도 리소스인지)
2. **인증 프로토콜** — OIDC / SAML 중 무엇인지. README는 둘 다 언급하지만 fetch 체인 기반
   흐름은 OIDC(+ 서비스 토큰)에 훨씬 자연스럽습니다. 본 문서는 OIDC를 가정했습니다.
3. **fetch 체인의 주체** — 브라우저(프론트)인지 서버 사이드인지. CORS·쿠키 정책과
   토큰 노출 범위가 달라집니다. 본 문서는 서버 사이드를 가정했습니다.
4. **모델 목록 갱신 주기** — SP 등록 시 1회인지, 주기적 폴링인지.

---

## 9. 설계 리스크 (구현 전 합의 필요)

1. **체인 원자성** — leg 2~4 중 일부만 성공했을 때 SP 등록을 롤백할지 부분 등록할지.
   *권장*: 인증 + url 까지 성공하면 SP는 등록하고, 모델 목록은 지연 로딩 + 재시도.
   모델 목록은 변동성이 크므로 등록 실패 사유로 삼으면 운영이 취약해집니다.
2. **토큰 수명** — 하네스에 raw token을 그대로 박아두면 만료 후 복구가 불가능합니다.
   *권장*: 토큰 참조(provider/getter)를 노출하고 만료 시 재발급. mock은 짧은 TTL(예: 60s)
   fixture로 이 경로를 강제 검증.
3. **비밀 정보 경계** — IdP access/refresh token은 하네스에 **절대 노출 금지**,
   SP service token만 전달. 로그 마스킹 규칙 필요.
4. **식별자 충돌** — 다중 SP가 동일 model id를 제공할 수 있으므로 `{spId}:{modelId}`
   네임스페이싱 필요. `duplicate_model_id` 시나리오로 검증.
5. **캐시 무효화** — 모델 목록 캐시 TTL, SP 재인증 시 강제 무효화 시점 정의.
6. **동시 등록** — 같은 SP 동시 추가 시 중복 토큰 발급 방지(요청 병합 또는 락).

---

## 10. 단계별 구현 계획

| 단계 | 범위 | 산출물 | 선행 |
| --- | --- | --- | --- |
| 0 | `identity/sso` IdP | Keycloak compose + realm fixture, SP 클라이언트 2개 이상 | - |
| 1 | SP 인증/세션 | `llm/sp-gateway` 스캐폴딩, OIDC 콜백, SP별 세션, service token(leg 1~2) | 0 |
| 2 | 디스커버리 | `/sp/{id}/config`, `/v1/models` + engine 매핑 fixture(leg 3~4) | 1 |
| 3 | 최소 추론 | `/v1/chat/completions` 스텁 — 연결 검증용(leg 6) | 2 |
| 4 | 시나리오 | 7절 매트릭스 fixture + `X-Mock-Scenario` 스위치 | 2 |
| 5 | 계약 검증 | `/sp/{id}/harness-descriptor` 골든 픽스처 + `bun test` 예제 | 3,4 |

최소 실증(walking skeleton)은 **단계 0~2**입니다. 이 지점에서 이미
"인증 → 여러 fetch → url/token/model 확보" 전 구간을 실제로 돌려볼 수 있습니다.

---

## 부록. 다중 SP 구성 fixture 예시

```yaml
# llm/sp-gateway/fixtures/sps.yaml
sps:
  - id: sp-alpha
    display_name: Alpha LLM
    oidc_client_id: sp-alpha
    service_token:
      ttl_seconds: 3600
      scopes: [llm:invoke, llm:list-models]
    models: [alpha-chat-large, alpha-chat-small]

  - id: sp-beta
    display_name: Beta LLM
    oidc_client_id: sp-beta
    service_token:
      ttl_seconds: 60          # 만료 경로 강제 검증용
      scopes: [llm:invoke]     # list-models 권한 없음 → 403 시나리오
    models: [beta-chat, alpha-chat-large]   # alpha 와 id 충돌 → 네임스페이싱 검증
```

```yaml
# llm/sp-gateway/fixtures/models.yaml
models:
  - id: alpha-chat-large
    engine: vllm-0.6
    context_window: 128000
    max_output_tokens: 8192
    capabilities: { chat: true, streaming: true, tool_calling: true, vision: false }
    status: ready

  - id: alpha-chat-small
    engine: tgi-2.3
    context_window: 32000
    max_output_tokens: 4096
    capabilities: { chat: true, streaming: true, tool_calling: false, vision: false }
    status: degraded

  - id: beta-chat
    engine: ollama-0.5
    context_window: 8192
    max_output_tokens: 2048
    capabilities: { chat: true, streaming: false, tool_calling: false, vision: false }
    status: ready
```
