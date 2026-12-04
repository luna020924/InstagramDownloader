# Insta Share Downloader

인스타그램 게시물·릴스·스토리와 X(트위터) 게시물의 사진과 영상을 안드로이드에 저장합니다.

## 설치

Android 8.0 이상에서 쓸 수 있습니다. [최신 릴리즈에서 APK 받기](https://github.com/luna020924/InstagramDownloader/releases/latest)

## 사용

1. 인스타그램이나 X에서 **공유 → Insta Share Downloader**를 누릅니다.
2. 처음 사용할 때 **다른 앱 위에 표시** 권한을 허용합니다.
3. 여러 항목이 나오면 받을 것만 골라 저장합니다.

인스타그램 스토리나 로그인이 필요한 게시물을 받으려면 다운로더에서 **Instagram 로그인**을 먼저 하세요.

사진은 `Pictures/InstaShareDownloader`, 영상은 `Movies/InstaShareDownloader`에 저장됩니다.

## 빌드

JDK 17 이상과 Android SDK 36이 필요합니다.

```sh
./gradlew :app:assembleDebug
```

APK는 `app/build/outputs/apk/debug/`에 생성됩니다. 테스트와 린트는 `./gradlew :app:testDebugUnitTest :app:lintDebug`로 실행합니다.
