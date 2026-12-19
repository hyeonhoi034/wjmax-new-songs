# 왁제이맥스 모드 자동 업데이트

[공유용 ZIP 받기](https://raw.githubusercontent.com/hyeonhoi034/wjmax-new-songs/mod-updates-v1/WJMAX-ModStart-Setup.zip) · [Windows 설치 프로그램 받기](https://raw.githubusercontent.com/hyeonhoi034/wjmax-new-songs/mod-updates-v1/WJMAX-ModStart-Setup.exe) · [수동 설치용 ZIP](https://raw.githubusercontent.com/hyeonhoi034/wjmax-new-songs/mod-updates-v1/WJMAX-ModStart.zip) · [배포 목록](https://raw.githubusercontent.com/hyeonhoi034/wjmax-new-songs/mod-updates-v1/channel.json)

Windows 64비트에서 기존 왁제이맥스와 BepInEx 5 설치본을 사용합니다. 단위인정, 멀티 PvP, 커스텀 곡·7KEY, 빠른 실행 중 이미 설치된 모드만 업데이트합니다. osu! 스킨 모드, 게임 본체, 곡, 단위 맵, 설정과 기록은 배포 대상에서 제외합니다.

## 실행기 설치

1. 게임을 종료하고 `WJMAX-ModStart-Setup.exe`를 실행합니다. 공유용 `WJMAX-ModStart-Setup.zip`을 받았다면 먼저 압축을 풉니다. 직접 다운로드가 안 되면 [GitHub 파일 페이지](https://github.com/hyeonhoi034/wjmax-new-songs/blob/mod-updates-v1/WJMAX-ModStart-Setup.zip)에서 **Download raw file**을 누릅니다.
2. 설치 프로그램에서 게임 폴더를 확인합니다. 위치가 비어 있으면 **찾아보기**에서 `WJMAX.exe`를 선택합니다.
3. **설치 / 복구**를 누릅니다. 설치가 끝나면 바탕화면의 **왁제이맥스 (자동 업데이트)** 를 엽니다.

이미 같은 실행기가 설치되어 있으면 빠진 파일만 추가합니다. 다른 설정이나 파일이 있으면 덮어쓰지 않고 중지합니다. 실행기 설치에는 인터넷 연결이 필요하지 않습니다. 자동 업데이트 확인 시에는 인터넷을 사용합니다.

설치 프로그램 SHA-256  
`E85C55E09DE6A985B7F3779FEECD06D8C0CF236AE209663CB079ABDC2C2A8073`

## ZIP으로 수동 설치

1. 게임을 종료하고 압축을 별도 폴더에 풉니다. 게임 폴더는 `WJMAX.exe`가 있는 곳입니다.
2. `WJMAX-ModStart` 폴더를 게임 폴더에 복사합니다. 직접 실행 시에도 업데이트하려면 `BepInEx/patchers/WJMAXModStart.dll` 한 개를 게임의 같은 위치에 추가합니다. 기존 파일이 있다면 먼저 버전을 확인하세요.
3. `WJMAX-ModStart/Check-Updates.cmd`로 설치 상태를 확인합니다. `WJMAX-ModStart/WJMAX-ModStart.exe`를 실행하면 업데이트를 확인한 뒤 게임이 열립니다. 시작 확장이 설치돼 있으면 `WJMAX.exe`를 직접 열 때도 모드를 읽기 전에 한 번 확인합니다.

새 버전이 있으면 서명과 파일 해시, 게임과 모드 호환성을 검사합니다. 설치본이 수정됐거나 버전이 다르거나 중복 설치되면 교체를 보류합니다. 서버 연결이 실패하면 현재 파일로 게임 시작을 계속합니다. 최근 확인 결과는 실행기 폴더의 `last-check.txt`에서 볼 수 있습니다.

## 복원과 중지

게임을 종료한 뒤 `Restore.cmd`를 실행하면 이 실행기로 교체한 모드의 이전 버전을 선택해 복원할 수 있습니다. 복원한 경우 방금 되돌린 배포본은 자동으로 다시 설치하지 않습니다. 게임 폴더의 `.wjmax-updates`에 백업과 복원 정보가 저장됩니다.

실행기 폴더에 빈 `disabled.txt`를 만들면 자동 확인이 중지됩니다. 파일을 지우면 다시 동작합니다. 실행기를 제거하려면 게임 종료 후 추가했던 `WJMAXModStart.dll`과 `WJMAX-ModStart` 폴더만 제거합니다. 다른 모드와 기존 BepInEx 폴더는 유지하세요.
