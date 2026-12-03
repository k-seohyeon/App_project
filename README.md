# ☁️ Day Store

> 달력에서 날짜를 고르고, 그날의 하루를 짧게 기록하는 모바일 다이어리 앱

React Native(Expo)로 만든 개인 프로젝트입니다.
날짜별로 메모를 남기면 기기에 저장되고, 기록이 있는 날은 달력에 점으로 표시됩니다.

| 시작 화면 | 메인 화면 | 기록 목록 |
|:---:|:---:|:---:|
| <img src="docs/splash.png" width="220"/> | <img src="docs/home.png" width="220"/> | <img src="docs/list.png" width="220"/> |

<br/>

## ✨ 주요 기능

- **스플래시 화면**: 앱 실행 시 1.5초 동안 로고 화면을 보여준 뒤 메인으로 자동 이동합니다.
- **달력에서 날짜 선택**: `react-native-calendars`로 달력을 보여주고, 선택한 날짜를 강조합니다.
- **하루 기록 추가/삭제**: 선택한 날짜에 메모를 저장하고, 필요 없는 기록은 삭제할 수 있습니다.
- **기록 있는 날 표시**: 메모가 하나라도 있는 날짜는 달력에 점(dot)으로 표시됩니다.
- **로컬 저장**: `AsyncStorage`에 저장되므로 앱을 껐다 켜도 기록이 유지됩니다.
- **입력 예외 처리**: 날짜를 고르지 않았거나 내용이 비어 있으면 저장되지 않습니다.

<br/>

## 🛠 기술 스택

| 구분 | 사용 기술 |
|---|---|
| Framework | React Native 0.81, Expo SDK 54 |
| Language | TypeScript |
| Routing | Expo Router (파일 기반 라우팅) |
| Storage | @react-native-async-storage/async-storage |
| UI | react-native-calendars, 커스텀 폰트(expo-font) |

<br/>

## 📁 프로젝트 구조

```text
App_project/
├── app/
│   ├── _layout.tsx   # 폰트 로딩, 스플래시 제어, 화면 전환(Stack) 설정
│   ├── index.tsx     # 시작(스플래시) 화면 → 1.5초 후 /home 이동
│   └── home.tsx      # 달력 + 기록 입력/목록/삭제 (메인 화면)
├── assets/
│   └── images/       # 배경 이미지, 앱 아이콘, 폰트(monggle)
├── app.json          # Expo 앱 설정
└── package.json
```

<br/>

## 🔍 구현 포인트

**1. 데이터 저장 구조**

기록은 하나의 배열로 관리하고, 변경될 때마다 통째로 `AsyncStorage`에 저장합니다.

```ts
type Day = { id: string; date: string; text: string };
// id: Date.now() 기반 고유값, date: 'YYYY-MM-DD'
```

앱이 시작되면 `useEffect`에서 저장된 데이터를 불러오고, 저장/불러오기 실패는 `try-catch`로 처리합니다.

**2. 달력 마킹**

전체 기록 배열을 `reduce`로 순회해 `{ 'YYYY-MM-DD': { marked: true } }` 형태의 객체를 만들고,
현재 선택한 날짜에는 `selected` 속성을 덧붙여 달력에 넘깁니다.

**3. 폰트 로딩과 스플래시 처리**

커스텀 폰트가 로드되기 전에 화면이 먼저 그려져 글꼴이 깜빡이지 않도록,
`SplashScreen.preventAutoHideAsync()`로 스플래시를 붙잡아 두고 폰트 로딩이 끝나면 숨깁니다.

<br/>

## 🚀 실행 방법

```bash
# 1. 저장소 클론
git clone https://github.com/k-seohyeon/App_project.git
cd App_project

# 2. 패키지 설치
npm install

# 3. 실행
npx expo start
```

터미널에 나오는 QR 코드를 **Expo Go** 앱으로 스캔하면 휴대폰에서 바로 실행할 수 있습니다.
(Android 에뮬레이터는 `a`, iOS 시뮬레이터는 `i`)
