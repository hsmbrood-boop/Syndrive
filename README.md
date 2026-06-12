# SynDrive — 원드라이브 → 폰 단방향 동기화 앱

광고 없는 개인용 **OneDrive → Android 폴더 단방향 동기화** 앱. OneSync(Autosync) 무료판의 광고/느린 동기화를 대체하려고 직접 만든 네이티브 안드로이드 앱입니다.

## 특징

- **Microsoft Graph delta API**로 변경된 파일만 다운로드 (전체 재다운로드 안 함)
- **디바이스 코드 로그인** — MSAL 라이브러리 없이, 리디렉션 URI 없이 OAuth 2.0 디바이스 코드 흐름 직접 구현. 브라우저에 코드만 입력하면 끝
- **6개 파일 동시 다운로드** + SAF 디렉터리 목록 캐시로 빠른 처리
- **고속 모드**: 1~10분 간격은 상시 실행 포그라운드 서비스로 동작 (안드로이드 WorkManager의 15분 최소 제한 우회). 15분 이상은 WorkManager 주기 작업
- 원드라이브에서 삭제된 파일을 폰에서도 지울지 선택 가능
- 첫 동기화 때 이미 같은 크기로 존재하는 파일은 건너뜀 (다른 도구로 받아둔 파일 재다운로드 방지)
- 동기화 결과(내려받음/건너뜀/삭제/실패 개수)를 화면 하단에 표시

## 구조

```
[주기 실행 (FastSyncService 또는 WorkManager)]
  → [토큰 silent 갱신 (refresh token)]
  → [Graph /delta 호출 (deltaLink 재사용)]
  → [변경 파일만 6개 병렬 다운로드 → SAF 폴더에 기록]
  → [deltaLink + 파일 id→경로 매핑 저장 (삭제 동기화용)]
```

| 파일 | 역할 |
|---|---|
| `AuthManager.kt` | OAuth 디바이스 코드 인증 + 토큰 갱신 |
| `SyncEngine.kt` | delta 동기화 핵심 로직 (병렬 다운로드, SAF 캐시) |
| `FastSyncService.kt` | 고속 모드 상시 실행 서비스 (1~10분) |
| `SyncWorker.kt` | WorkManager 주기 작업 (15분 이상) |
| `Prefs.kt` | 설정/토큰/deltaLink 저장 |
| `MainActivity.kt` | 설정 UI + 수동 동기화 |

## 빌드

Android Studio의 JBR(Java 21)과 Gradle로 빌드합니다.

```powershell
$env:JAVA_HOME = "C:\Program Files\Android\Android Studio\jbr"
.\gradlew.bat assembleDebug
```

결과물: `app/build/outputs/apk/debug/app-debug.apk`

> `local.properties`(Android SDK 경로)는 머신별 설정이라 저장소에 포함되지 않습니다.
> 빌드 전 `local.properties`에 `sdk.dir=...`를 본인 환경에 맞게 만들어 주세요.

## 직접 쓰려면 — Azure 앱 등록 (최초 1회)

이 앱은 `AuthManager.kt`의 `DEFAULT_CLIENT_ID`에 박힌 클라이언트 ID로 동작합니다.
**다른 사람이 쓰려면 본인 Azure 앱을 등록하고 그 클라이언트 ID로 바꾸는 것을 권장합니다.**

1. https://portal.azure.com → (계정에 디렉터리가 없으면 무료 가입으로 디렉터리 생성)
2. **앱 등록 → 새 등록**
   - 이름: 아무거나 (예: `SynDrive`)
   - 지원되는 계정 유형: **개인 Microsoft 계정만**
   - 리디렉션 URI: **비워둠** (디바이스 코드 방식이라 불필요)
3. **인증 → 설정 → "퍼블릭 클라이언트 흐름 허용"을 "예"로** ← 디바이스 코드에 필수
4. **개요**의 **애플리케이션(클라이언트) ID**를 복사해 `AuthManager.kt`의 `DEFAULT_CLIENT_ID`에 넣고 재빌드

> 여기 쓰인 클라이언트 ID는 비밀키가 아닌 퍼블릭 클라이언트 식별자입니다. 각 사용자는 자기 Microsoft 계정으로 로그인하며, 앱은 본인 OneDrive에만 접근합니다.

## 폰에서 설정

1. APK 설치 후 앱 실행 → **Microsoft 로그인** → 뜨는 코드를 브라우저(microsoft.com/devicelogin)에 입력하고 OneDrive 계정으로 로그인
2. 원드라이브 폴더 경로 입력 (예: `Documents/Sync`, 원드라이브 루트 기준)
3. **폰 폴더 선택** → 받을 폴더 지정
4. **배터리 최적화 제외 요청** 버튼 → 허용 (삼성 기기는 "절전 앱" 목록에서도 제외)
5. 동기화 주기 선택 → **지금 동기화**로 첫 동기화

이후 설정한 주기로 자동 동기화됩니다. 고속 모드(1~10분)는 상주 알림이 하나 뜨며, 재부팅 후에는 앱을 한 번 열어줘야 다시 시작됩니다. 15분 이상 간격은 재부팅에도 자동 유지됩니다.
