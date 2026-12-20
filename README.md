# 왁제이맥스 모드 업데이트

**단위인정 0.5.9에 아카데미 배치고사 0.3.1이 포함됩니다.** 기존 모드 실행기와 단위인정 18단 맵이 있다면 게임을 완전히 종료하고 다시 실행하세요. 실행기 폴더의 `last-check.txt`에 `Dan 0.5.9`가 표시됩니다. 별도 Placement 항목이 없어도 됩니다. 기존 배치고사 시험판은 지우지 않아도 됩니다.

## 새 모드까지 자동 설치하려면

| 현재 설치 상태 | 한 번 받을 파일 |
|---|---|
| 기존 올모드나 자동 업데이트 실행기 사용 중 | [실행기 갱신 ZIP](https://raw.githubusercontent.com/hyeonhoi034/wjmax-new-songs/mod-updates-v1/WJMAX-ModStart-Setup.zip) · [GitHub 다운로드 페이지](https://github.com/hyeonhoi034/wjmax-new-songs/blob/mod-updates-v1/WJMAX-ModStart-Setup.zip) |
| 기본 모드나 BepInEx가 없음 | [Windows 64비트 통합 설치 ZIP](https://raw.githubusercontent.com/hyeonhoi034/wjmax-new-songs/mod-updates-v1/WJMAX-AllMods-Online.zip) |

1. 게임을 종료하고 압축을 모두 풉니다. 실행기 갱신은 `WJMAX-ModStart-Setup.exe`, 통합 설치는 `WJMAX-AllMods-Setup.exe`를 엽니다.
2. `WJMAX.exe`가 있는 폴더를 확인하고 **설치 / 복구**를 누릅니다. 기존 실행기와 시작 확장은 확인된 버전만 백업 후 교체합니다.
3. 자동 업데이트 바로가기 또는 `WJMAX.exe`로 시작합니다. 새 실행기는 게임을 열 때 배포자가 서명한 모드 DLL을 새로 설치하거나 업데이트합니다. 새 모드를 추가할 때마다 실행기를 다시 받을 필요가 없습니다.

통합 설치에는 게임 본체가 필요합니다. BepInEx가 없으면 설치기가 [공식 BepInEx 5.4.23.6 x64](https://github.com/BepInEx/BepInEx/releases/tag/v5.4.23.6)를 내려받습니다. 자동 업데이트에는 .NET Framework 4.8 이상을 사용합니다. 호환되는 환경에서는 게임의 원본 업데이트 창이 뜹니다.

기본 모드는 단위인정·배치고사, 멀티 PvP, 커스텀 곡·7KEY, 빠른 실행입니다. **공개 ZIP과 자동 업데이트에는 음원, 채보, osu! 스킨이 없습니다.** 단위인정용 18단 맵이 없다면 따로 받은 맵 포함 ZIP을 모두 풀고 설치 프로그램 옆에 `Maps_v040` 폴더가 있는지 확인하세요.

## 배치고사

아카데미에서 배치고사를 선택하고 F2로 온라인 PvP에 로그인합니다. 저장된 세션이 유효하면 자동 연결됩니다. F5로 응시 안내를 열고 화면의 문구를 입력한 다음 Enter로 시작합니다. Tab으로 최근 응시 기록을 봅니다.

응시를 확정하면 서버에 계정별 응시 번호, 도달·완료 곡 수, 곡별 성적, 재도전 횟수와 티어가 저장됩니다. 시험 중 재도전은 같은 응시로 집계됩니다.

## 확인과 복원

- `WJMAX-ModStart/Check-Updates.cmd`는 설치하지 않고 상태만 확인합니다. 결과는 같은 폴더의 `last-check.txt`에 남습니다. 업데이트가 보류되면 설치 경로, 중복 DLL과 수정된 버전을 확인하세요. 네트워크 연결에 실패해도 게임 시작은 계속됩니다.
- 게임을 종료하고 `Restore.cmd`를 실행하면 이전 모드로 복원합니다. 처음 설치한 모드는 DLL을 백업 폴더로 옮깁니다. 해당 버전은 다시 설치하지 않습니다. 백업은 게임 폴더의 `.wjmax-updates`에 보관됩니다.
- 실행기 폴더에 빈 `disabled.txt`를 만들면 자동 확인을 멈춥니다. 다시 사용하려면 이 파일을 지우세요.

| 파일 | SHA-256 |
|---|---|
| 공개 통합 ZIP | `3374C221194BFC8FC1C57BF4DC4E4908EFEA22D6294F1D68B0904CBBBA9F1D67` |
| 실행기 설치 EXE | `28B8BCFA2420B8F45FF0E9DAA708357552CEC0AB9DA4C20F990B4AFB0B4266BD` |