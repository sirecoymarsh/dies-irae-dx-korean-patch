# Dies irae 한국어 패치

**Steam 본편(AA)만 플레이하려면 [기본 패치 R2](https://github.com/sirecoymarsh/dies-irae-dx-korean-patch/releases/download/steam-2026.12.28-r2/Dies_irae_Steam_AA_AEF_KR_20261228_R2.zip) 하나만 받으세요.** Acta est Fabula(AEF)도 플레이하려면 아래 ①부터 ③까지 순서대로 진행하세요.

| Steam 설치 순서 | 바로 다운로드 | 사용법 |
| --- | --- | --- |
| ① AEF용 원본 · 18세 이상 | [공식 R-18 ZIP · 1.12 GB](https://s3-ap-northeast-1.amazonaws.com/diesirae/dies_irae_r18_patch.zip) | 압축을 풀지 말고 ②와 함께 사용 |
| ② Acta est Fabula | [AEF 개방 애드온 R2 · 8.2 KB](https://github.com/sirecoymarsh/dies-irae-dx-korean-patch/releases/download/steam-2026.12.28-r2/Dies_irae_Steam_AEF_Unlock_KR_20261228_R2.zip) | [설치 방법](#aef-개방판-설치) |
| ③ Steam 한국어 패치 · AA 및 AEF | [기본 패치 R2 · 946 MB](https://github.com/sirecoymarsh/dies-irae-dx-korean-patch/releases/download/steam-2026.12.28-r2/Dies_irae_Steam_AA_AEF_KR_20261228_R2.zip) | [처음 설치 · 이전판 갱신](https://github.com/sirecoymarsh/dies-irae-dx-korean-patch/releases/tag/steam-2026.12.28-r2) |
| **Steam 추가 콘텐츠** · 판테온 전일담 | [전일담 추출기 R2 · 25.9 MB](https://github.com/sirecoymarsh/dies-irae-dx-korean-patch/releases/download/steam-2026.12.28-r2/Dies_irae_Steam_Pantheon_Extractor_KR_20261228_R2.zip) | [일본판 Switch 자료 필요](https://github.com/sirecoymarsh/dies-irae-dx-korean-patch/releases/tag/steam-2026.12.28-r2) |

> [!WARNING]
> **AEF 설치 순서**　Steam 순정판 → AEF 개방 애드온(공식 R-18 ZIP 필요) → 한국어 기본 패치 R2  
> **순서를 바꾸면 제대로 설치되지 않을 수 있습니다.** 판테온 전일담은 맨 마지막에 추가하세요.

| 다른 판본 | 바로 다운로드 | 설치 안내 |
| --- | --- | --- |
| **Nintendo Switch** · 일본판 v0 | [패치 생성 도구 · 641.8 MB](https://github.com/sirecoymarsh/dies-irae-dx-korean-patch/releases/download/switch-2026.12.28/Dies_irae_Switch_KR_20261228.zip) | [Switch판 설치 방법](https://github.com/sirecoymarsh/dies-irae-dx-korean-patch/releases/tag/switch-2026.12.28) |
| **PC DX 패키지판** · AA 및 AEF | [DX 패치 RC1 · 597.5 MB](https://github.com/sirecoymarsh/dies-irae-dx-korean-patch/releases/download/v1.0.0-rc1/Dies_irae_DX_KR_1.0.0-rc1-ui-final.zip) | [DX판 설치 방법](#dx-패키지판-설치) |

> [!WARNING]
> **2026년 8월판 Amantes amentes(AA) 세이브는 Steam R2와 호환되지 않습니다.** 일부 기록은 열려도 다른 장면으로 이어질 수 있습니다. 기존 세이브는 따로 보관하고 **새 게임 → 새 게임**으로 시작해 빈 슬롯에 저장하세요.

## AEF 개방판 설치

1. 게임을 종료하고 기존 파일과 세이브를 백업하세요. Steam 라이브러리에서 *Dies irae ~Amantes amentes~*를 우클릭하고 **관리 → 로컬 파일 보기**를 여세요.
2. [AEF 개방 애드온 ZIP](https://github.com/sirecoymarsh/dies-irae-dx-korean-patch/releases/download/steam-2026.12.28-r2/Dies_irae_Steam_AEF_Unlock_KR_20261228_R2.zip)을 게임 폴더에 풀어 `malie.exe` 옆에 `AEF_R2` 폴더가 생기게 하세요.
3. [제작사 공식 R-18 ZIP](https://s3-ap-northeast-1.amazonaws.com/diesirae/dies_irae_r18_patch.zip)은 **압축을 풀지 말고** `AEF_R2` 폴더에 넣으세요. 그 안의 `1_R18_한국어_설치.cmd`를 실행한 뒤 `2_R18_설치_검증.cmd`로 확인하세요.
4. 마지막으로 [Steam 기본 패치 R2](https://github.com/sirecoymarsh/dies-irae-dx-korean-patch/releases/download/steam-2026.12.28-r2/Dies_irae_Steam_AA_AEF_KR_20261228_R2.zip)를 `malie.exe` 옆에 덮어쓰세요. Steam에서 **새 게임 → 연극은 끝났다**를 고르거나 `malie_fabula.exe`를 실행하세요.

애드온은 `data4.dat`와 `malie_fabula.exe`만 설치합니다. 공식 R-18 ZIP은 제작사 서버에서 받습니다. [제작사 안내](https://dies-irae-english-localization-project-commences.backerkit.com/hosted_preorders/project_updates?page=4)에 따라 AA에서 루트 하나를 클리어해야 AEF를 시작할 수 있습니다. **8월 전용 애드온은 R2와 함께 쓰지 마세요.**

공식 R-18을 이미 설치했다면 3단계에서 ZIP을 넣지 않고 설치 CMD를 실행하세요. **기존 R2가 확인되면 4단계의 덮어쓰기는 생략하세요.** 판테온까지 설치했다면 기본 패치를 다시 덮어쓸 때 전일담 카드가 사라질 수 있습니다.

## Steam 본편 설치

1. 게임을 종료하세요. Steam 라이브러리의 *Dies irae ~Amantes amentes~*를 우클릭하고 **관리 → 로컬 파일 보기**를 선택합니다. 설치 전 기존 패치 파일과 세이브를 따로 보관하세요.
2. 기본 패치 ZIP의 내용을 모두 덮어쓴 뒤 Steam에서 실행합니다. 언어를 물으면 **English**를 고르세요.
3. **AA 본편**은 **새 게임 → 새 게임**으로 들어갑니다. 처음부터 읽으려면 다음 선택지로 이동할지 묻는 창에서 **아니요**를 누르세요.

**판테온 전일담**은 선택 사항입니다. Steam 기본 패치를 설치한 뒤 본인이 보유한 일본판 Switch의 `romfs/data.src`와 추출기를 사용하세요. 전일담에는 본편의 결말이 나옵니다.

이미 **2026년 12월 28일 공개판**을 쓰고 있다면 [R2 갱신 안내](https://github.com/sirecoymarsh/dies-irae-dx-korean-patch/releases/tag/steam-2026.12.28-r2)에서 기본판과 전일담 설치판에 맞는 파일을 확인하세요. 전일담을 설치한 경우 기본 ZIP 전체를 다시 덮어쓰면 전일담 카드가 사라집니다.

## DX 패키지판 설치

아래 명령은 **PC DX 패키지판 전용**입니다. DX ZIP을 풀고 해당 폴더에서 PowerShell을 여세요. 예시의 경로를 실제 DX 설치 폴더로 바꿔 실행합니다.

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\install_ko.ps1 -GameDir 'D:\Games\Dies irae DX package'
```

<details>
<summary>DX 설치 검증과 제거</summary>

설치를 확인할 때는 다음 명령을 실행합니다.

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\verify_ko.ps1 -GameDir 'D:\Games\Dies irae DX package'
```

제거하고 원래 상태로 복원할 때는 다음 명령을 실행합니다.

```powershell
powershell.exe -ExecutionPolicy Bypass -File .\uninstall_ko.ps1 -GameDir 'D:\Games\Dies irae DX package'
```

DX판은 시나리오, 시스템 문구, 화면, 영상과 글꼴을 한국어화했습니다. AA 실행과 설치·검증·복원 절차를 확인했습니다. AEF의 최종 실행 재검증이 남아 있어 RC1로 표시합니다. 파일 검증 정보는 [SHA256SUMS.txt](release/SHA256SUMS.txt)와 [manifests](manifests/)에서 확인하세요.

</details>

<details>
<summary>이전 버전과 8월판 전용 애드온</summary>

- [2026년 12월 28일 Steam 첫 공개판](https://github.com/sirecoymarsh/dies-irae-dx-korean-patch/releases/tag/steam-2026.12.28)
- [2026년 8월 Steam 한국어 패치 1.0.3](https://github.com/sirecoymarsh/dies-irae-dx-korean-patch/releases/tag/steam-v1.0.3-aa4)
- [8월 Steam 1.0.3 전용 AEF 개방 애드온](https://github.com/sirecoymarsh/dies-irae-dx-korean-patch/releases/tag/steam-unlock-addon-v1.0.0)에는 본인이 별도로 준비한 공식 `dies_irae_r18_patch.zip`이 필요합니다. 이 애드온은 R2 위에 설치하지 마세요.

[전체 릴리스 보기](https://github.com/sirecoymarsh/dies-irae-dx-korean-patch/releases)

</details>
