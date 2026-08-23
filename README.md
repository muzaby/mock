# mock

다양한 테스트용 Mock 서비스를 모아두는 공용 저장소입니다.
특정 애플리케이션에 종속되지 않고 재사용 가능한 테스트 인프라를 제공합니다.

## 목적

- 외부 시스템 없이 인증, API, LLM, SaaS 등의 연동 시나리오를 재현합니다.
- 정상 / 실패 / 지연 / 만료 같은 통합 테스트 fixture를 제공합니다.
- Docker 기반으로 로컬에서 쉽게 실행 가능한 환경을 제공합니다.

## 기술 기준

- 런타임 및 패키지 관리: Bun
- 구현 언어: TypeScript
- 외부 오픈소스 mock 서비스는 Docker 이미지를 적극 활용
- 필요할 때만 `Bun.serve` 기반 custom mock 구현

## 카테고리 구조

```
mock/
├── identity/    # IdP, SSO, OAuth, SAML, LDAP
├── api/         # REST / GraphQL 등 일반 API
├── llm/         # LLM provider / gateway
└── ...
```

### Identity 카테고리 예시

```
identity/
└── sso/
```

- 다중 IdP/SP
- SSO browser session
- SP별 독립 session
- SP별 service token
- OIDC / SAML 시나리오
- 로그인 / 만료 / 권한 오류 테스트

## 운영 원칙

- mock마다 독립적으로 실행 가능해야 합니다.
- 설정 및 fixture는 repository에서 선언적으로 관리합니다.
- 가능한 경우 기존 오픈소스를 조합하고 불필요한 자체 구현은 피합니다.
- production 서비스 구현보다 재현성 · 단순성 · 테스트 편의성을 우선합니다.

## 향후 확장 예시

```
identity/sso
identity/oauth
api/rest
llm/openai-compatible
llm/anthropic-compatible
```

각 mock의 구현 기술과 실행 방법은 하위 프로젝트의 README에서 설명합니다.
