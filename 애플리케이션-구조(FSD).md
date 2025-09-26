## 🚩 FSD(Feature-Sliced Design)
<img width="1094" height="496" alt="image" src="https://github.com/user-attachments/assets/784f5329-9c58-4b1d-9953-a6c7224e35d5" />

[FSD개념](https://feature-sliced.design/kr/docs/get-started/overview)을 프로젝트에 맞게 수정하여 사용합니다.

## 🚩 Layers
**1. app**
   - Routing, Provider, 전역 상태, 전역 스타일 등 앱을 실행하는 모든 요소

**2. pages**
   - 페이지 경로별로 구성

**3. widgets**
   - 독립적으로 동작하는 UI 또는 `features + entities` UI 조합으로 이루어진 요소  

**4. features**
   - `POST`, `PATCH`, `DELETE` API 요청이 포함된 UI 또는 관련 로직

**5. entities**
   - 비즈니스 도메인 entity(`clothes`, `weather` 등) 관련 로직
   - `GET` API 요청이 포함된 UI

**6. shared**
   - 프로젝트 전반에서 사용되는 상수, UI, 라이브러리 등

> [!IMPORTANT]
> 상위 Layer의 모듈은 자신보다 하위 Layer만 참조할 수 있습니다.    
> - widgets은 features, entities, shared의 코드를 import 할 수 있습니다.    
> - widgets은 app, pages의 코드를 import 할 수 없습니다.

## 🚩 Slice
- Layer 내부를 비즈니스 도메인별로 나눕니다.
   - app과 shared는 다른 도메인들과 달리 slice를 가지지 않으며, 직접 segment로 구성됩니다.
- 같은 Layer내 다른 Slice를 참조할 수 있습니다.

## 🚩 Segment
기술적 목적에 따라 코드를 그룹화합니다.
- **ui**
  - UI 컴포넌트와 스타일
- **api**
  - 백엔드 통신
- **model**
  - 도메인 모델(redux slice) → `entities layer에 정의`
  - typescript의 type
  - 상수 데이터
- **lib**
  - 해당 slice에서 여러 모듈이 함께 사용하는 라이브러리 코드

   