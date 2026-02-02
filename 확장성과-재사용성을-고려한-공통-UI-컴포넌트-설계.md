# STAR 기법 - 기술적 문제 해결 경험 (컴포넌트)

> **주제**: iOS 앱에서 재사용 가능한 UI 컴포넌트 설계 및 일관된 디자인 시스템 구축

---

## **Situation (상황)**

팀원과 함께 "개발자 키우기" 육성 시뮬레이션 게임을 기획 및 개발하게 되었습니다.
게임 특성상 4종의 미니게임(코드짜기, 언어 맞추기, 버그 피하기, 데이터 쌓기), 상점·스킬·미션·커리어 등 다양한 탭 화면이 필요했고, 피그마 디자인 단계에서 버튼·카드·세그먼트 컨트롤·팝업 등 동일한 UI 패턴이 여러 화면에서 반복되는 것을 확인했습니다.
4명이 동시에 각자 화면을 개발하면 스타일·동작이 제각각이 될 수 있었고, 이후 디자인 변경 시 모든 화면을 일일이 수정해야 하는 비효율이 예상되었습니다.
이에 프로젝트 초기 기획 단계부터 컴포넌트 단위로 UI를 분리하고, 재사용 가능한 디자인 시스템을 먼저 구축하기로 결정하였습니다.

---

## **Task (과제)**

프로젝트 시작 전에 피그마 디자인을 분석해 공통 UI 요소를 추출하고, DesignSystem 폴더 구조와 컴포넌트 인터페이스를 먼저 설계해야 했습니다.
ViewBuilder·ViewModifier를 활용해 유연한 API를 제공하고, AppColors·Constant 등 디자인 토큰을 정의해 4명이 동시에 개발해도 일관된 스타일을 유지할 수 있는 구조를 만드는 것이 목표였습니다.

---

## **Action (행동)**

### 1. 디자인 시스템 기반 구축

- **#38 디자인 시스템 구조 설계**: DesignSystem 폴더 구조 구축. Bars, Buttons, Cards 등 컴포넌트 카테고리 분류. 일관된 UI 개발을 위한 기본 골격 수립.
- **#75 컬러 시스템 구현**: Asset Catalog Color Set vs 코드(Hex/Extension) 관리 방식 비교 검토 후, Asset Catalog 선택. Gray/Orange/Beige 100~700 단계로 AppColors 타입 정의.

### 2. Popup 컴포넌트 설계 (PR #116)

- ViewBuilder 클로저 방식과 ContentView 인스턴스 직접 전달 방식의 **이중 초기화 패턴** 적용.
- contentView 내부 뷰 크기에 따라 Popup 크기 자동 결정.
- PopupConfiguration에 AnyView 사용해 다양한 View 타입을 하나의 설정 객체로 관리. 제네릭 `Popup<ContentView>`로 타입 안전성 확보.

### 3. Toast ViewModifier 구현 (PR #173)

- ViewModifier로 `.toast(isShowing:message:duration:)` 형태의 선언적 API 제공.
- 글자 길이에 맞춰 너비 확장, 줄바꿈 시 높이 자동 조절. 일정 Padding 유지.
- `onChange(of: isShowing)`로 상태 감지, `withAnimation`으로 표시/숨김 애니메이션 처리. 화면 너비 70% 기준 최대 너비 적용.

### 4. DefaultSegmentControl의 Binding 설계 (PR #86)

- `@Binding var selection: Int`로 선택 상태를 화면에 위임.
- private `SegmentButton` 분리로 단일 책임 원칙 적용.
- 세그먼트 높이 40pt, 내부 패딩 4pt, TabBar와 동일한 Shadow 스타일. Constant enum으로 색상·크기·패딩 관리.
- `#Preview`로 2/3/4개 세그먼트 조합 검증.

### 5. MissionCard 조합형 구조 (PR #107)

- **MissionCardButton**: acquired(획득하기)/completed(달성 완료) 상태 지원. 추후 inProgress(진행률 표시) 확장.
- **MissionCard**: MissionCardContentView·MissionCardButton·CurrencyLabel 등 작은 컴포넌트로 분리.
- `buttonState` enum으로 클릭 가능/완료/진행 중 상태별 UI 분기. 상위 View에서 상태 제어.

### 6. 기타 핵심 컴포넌트 설계 원칙

- **HousingCard (PR #101)**: 초기 4가지 복합 상태 대신 `isEquipped`, `isSelected`로 표현 분리. 컴포넌트는 표현만 담당.
- **QuizButton (PR #97)**: LargeButton과 유사 인터페이스. `isSelected` 파라미터로 상위 View의 `selectedIndex`와 연동.
- **Button 시리즈 (PR #95, #98, #99)**: LargeButton/SmallButton/MediumButton 공통 Constant 패턴. fillStyle에 따른 backgroundColor·overlay 분기.
- **WorkSegmentControl (PR #93)**: 기존 DefaultSegmentControl과 유사 인터페이스. 화면 넓이에 따른 유동적 레이아웃.

### 7. 디자인 토큰 통합

- AppColors, Constant enum을 컴포넌트 전반에 적용. Typography(textStyle) 확장으로 색상·간격·타이포그래피 일관성 확보.

---

## **Result (결과)**

- **29개 컴포넌트** 구축: Popup, Toast, DefaultSegmentControl, MissionCard, ProgressBar, StatusBar, TabBar, GameToolBar, LargeButton, MediumButton, SmallButton, CurrencyLabel, HousingCard 등.
- **14개 이상 화면**에서 공통 컴포넌트 재사용.
- 화면당 **50~100줄 이상** 코드 중복 제거.
- 스타일 변경 시 컴포넌트 한 곳만 수정해 전체 앱에 반영 가능.
- 새 화면 추가 시 기존 컴포넌트 조합으로 개발 속도 향상.

---

## **관련 링크**

### 디자인 시스템 기반
| PR | 제목 |
|----|------|
| [#38](https://github.com/boostcampwm2025/iOS01-Hmm/pull/38) | 디자인 시스템 구조를 설계합니다.
| [#75](https://github.com/boostcampwm2025/iOS01-Hmm/pull/75) | 컬러 시스템을 구현합니다.

### 핵심 UI 컴포넌트
| PR | 제목 |
|----|------|
| [#86](https://github.com/boostcampwm2025/iOS01-Hmm/pull/86) | DefaultSegmentControl 컴포넌트를 구현합니다.
| [#93](https://github.com/boostcampwm2025/iOS01-Hmm/pull/93) | WorkItemButton, WorkSegmentControl 컴포넌트를 구현합니다.
| [#91](https://github.com/boostcampwm2025/iOS01-Hmm/pull/91) | ProgressBar 컴포넌트를 구현합니다.
| [#116](https://github.com/boostcampwm2025/iOS01-Hmm/pull/116) | Popup 컴포넌트를 구현합니다.
| [#173](https://github.com/boostcampwm2025/iOS01-Hmm/pull/173) | Toast 컴포넌트를 구현합니다.

### 카드·버튼 컴포넌트
| PR | 제목 |
|----|------|
| [#74](https://github.com/boostcampwm2025/iOS01-Hmm/pull/74) | CurrencyLabel 컴포넌트를 구현합니다.
| [#95](https://github.com/boostcampwm2025/iOS01-Hmm/pull/95) | LargeButton 컴포넌트를 구현합니다.
| [#98](https://github.com/boostcampwm2025/iOS01-Hmm/pull/98) | SmallButton 컴포넌트를 구현합니다.
| [#99](https://github.com/boostcampwm2025/iOS01-Hmm/pull/99) | MediumButton 컴포넌트를 구현합니다.
| [#97](https://github.com/boostcampwm2025/iOS01-Hmm/pull/97) | QuizButton 컴포넌트를 구현합니다. 
| [#101](https://github.com/boostcampwm2025/iOS01-Hmm/pull/101) | HousingCard 컴포넌트를 구현합니다.
| [#107](https://github.com/boostcampwm2025/iOS01-Hmm/pull/107) | MissionCard 컴포넌트를 구현합니다.

### 기타 컴포넌트
| PR | 제목 |
|----|------|
| [#77](https://github.com/boostcampwm2025/iOS01-Hmm/pull/77) | StatusBar 컴포넌트를 구현합니다.
| [#78](https://github.com/boostcampwm2025/iOS01-Hmm/pull/78) | TabBar 컴포넌트를 구현합니다.
| [#79](https://github.com/boostcampwm2025/iOS01-Hmm/pull/79) | GameToolBar 컴포넌트를 구현합니다.
| [#84](https://github.com/boostcampwm2025/iOS01-Hmm/pull/84) | EffectLabel 컴포넌트를 구현합니다.
| [#96](https://github.com/boostcampwm2025/iOS01-Hmm/pull/96) | CareerProgressBar 컴포넌트를 구현합니다.
