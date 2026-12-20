# 왁제이맥스 모드와 단위인정 18단 전체 설치

**[전체 다운로드 · Windows 64비트 통합 설치 ZIP](https://raw.githubusercontent.com/hyeonhoi034/wjmax-new-songs/mod-updates-v1/WJMAX-AllMods-Online.zip)** · [GitHub 파일 페이지](https://github.com/hyeonhoi034/wjmax-new-songs/blob/mod-updates-v1/WJMAX-AllMods-Online.zip)

전체 설치 한 번으로 단위인정 18단 맵, 배치고사, 멀티 PvP, 커스텀 곡·7KEY, 빠른 실행, 자동 업데이트 실행기를 설치합니다. 채보와 목록은 설치기에 들어 있습니다. 설치 중에 없는 음원만 받으며 처음 18단을 모두 받으면 약 217 MB를 내려받습니다. 게임을 켤 때마다 맵을 내려받지 않습니다.

1. 왁제이맥스를 종료하고 ZIP을 모두 풉니다. `WJMAX-AllMods-Setup.exe`를 실행하세요.
2. 원본 `WJMAX.exe`가 있는 폴더를 지정합니다. **단위인정 18단 맵 설치**를 체크한 채로 **설치 / 복구**를 누릅니다.
3. **단위인정 18단 맵 확인 완료**가 표시되면 자동 업데이트 바로가기나 `WJMAX.exe`를 열고 아카데미에서 단을 선택합니다.

게임 본체와 인터넷 연결이 필요합니다. 설치기는 [BepInEx 5.4.23.6 x64](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6)가 없으면 공식 ZIP을 받습니다. .NET Framework 4.8 이상을 사용합니다. osu! 스킨은 설치하지 않습니다.

이미 같은 맵이 있다면 유지합니다. 맵의 음원이나 채보가 다르면 설치를 중단하고 해당 파일을 표시합니다. 직접 만든 파일과 기록은 보관하세요. 개인 전달용 전체 ZIP에 `Maps_v040` 폴더가 있다면 해당 파일을 먼저 사용합니다.

## 배치고사

단위인정 0.5.10에는 배치고사 0.3.2가 포함됩니다. 18단 맵과 자동 업데이트 실행기가 이미 있다면 게임을 완전히 종료한 뒤 다시 열면 됩니다. `WJMAX-ModStart/last-check.txt`에서 `Dan 0.5.10`을 확인하세요. 구형 배치고사 DLL은 지우지 않아도 됩니다.

아카데미 → 배치고사에서 F2로 온라인 PvP에 로그인하고 F5로 응시합니다. Enter로 곡을 시작합니다. Tab으로 최근 시험을 봅니다. 시도 번호, 진행 상황과 결과는 계정별로 기록됩니다.

**한 번 응시할 때 12곡 전체에서 다시하기 3회**를 쓸 수 있습니다. 연주 중 F5, 결과창 재시도, 게임 오버 후 재도전이 모두 같은 횟수를 사용합니다. 남은 기회가 없으면 다시하기가 잠기고 게임 오버 시 응시가 끝납니다. 새로 응시하면 3회로 돌아옵니다.

## 자동 업데이트와 복원

[실행기만 갱신하는 ZIP](https://raw.githubusercontent.com/hyeonhoi034/wjmax-new-songs/mod-updates-v1/WJMAX-ModStart-Setup.zip)은 모드 DLL 자동 설치용입니다. **맵 설치나 복구는 위의 전체 다운로드를 사용하세요.** 실행기는 배포자가 서명한 목록에서 새 모드와 업데이트를 확인합니다. 인터넷 연결이 실패해도 게임 시작은 계속됩니다.

- `Check-Updates.cmd`는 확인만 합니다. 실행기 폴더 안 `last-check.txt`에 최근 결과가 남습니다.
- 게임을 종료한 뒤 `Restore.cmd`를 실행하면 업데이트한 DLL을 이전 버전으로 복원합니다. 처음 설치한 모드 DLL은 백업 폴더로 옮기고 해당 버전의 재설치를 보류합니다.
- 실행기 폴더에 빈 `disabled.txt`를 만들면 자동 확인이 중지됩니다. 해제하려면 해당 파일을 삭제합니다.

| 다운로드 | SHA-256 |
|---|---|
| 전체 설치 ZIP | `B84356CE16B89DEA5AFCEB6B7796444C59855CC89C0D7BBE36C140EFB99EAA2B` |
| 실행기 설치 EXE | `33AC0D76BCFCF44B90F657CC0E6BE33E4C9D3F6E81F52BBD865DF22C6F2CA212` |