# 공문 업무분장 담당자 추천 (2026 오프라인)

대구경운초등학교 **2026학년도 스마트 행정 도우미** — 공문 제목·키워드·사진(OCR)으로 업무분장 담당자를 추천해 주는 오프라인 웹 앱 및 Android APK입니다.

## 주요 파일

- `index.html`: 웹 버전 단일 HTML 파일 (GitHub Pages / 브라우저 실행)
- `dist/task-sorting-2026-offline.apk`: 오프라인 Android 설치 파일 (APK, v1.0.0)
- `android/`: Android WebView 래퍼 소스 및 빌드 스크립트 (`android/build.sh`)
  - APK 내부에 Tailwind CSS (`assets/vendor/tailwind.js`)를 내장하여 인터넷 없이도 동일한 디자인으로 동작합니다.
  - 카메라/갤러리 이미지 선택, JSON 파일 불러오기 및 내보내기(SAF), `localStorage` 저장을 지원합니다.

## APK 다시 빌드하기

```bash
cd android
./build.sh
```

빌드된 APK는 `dist/task-sorting-2026-offline.apk`에 생성됩니다.
