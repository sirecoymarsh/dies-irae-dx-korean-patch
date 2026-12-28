# Dies irae 한국어 패치

## Steam 처음 설치하기

**본편(Amantes amentes, AA)만 플레이한다면 [기본 한글패치 R2](https://github.com/sirecoymarsh/dies-irae-dx-korean-patch/releases/download/steam-2026.12.28-r2/Dies_irae_Steam_AA_AEF_KR_20261228_R2.zip) 하나만** 게임 폴더에 풀어 덮어쓰세요. 8월 한글패치는 필요 없습니다.

**Acta est Fabula(AEF)도 플레이할 때**는 아래 순서대로 진행하세요. 게임을 종료한 뒤 Steam 라이브러리에서 게임을 우클릭하고 **관리 → 로컬 파일 보기**를 누르면 `malie.exe`가 있는 게임 폴더가 열립니다.

> [!WARNING]
> **Steam 원본 → 개방 패치 적용 → R2 기본 한글패치 → 판테온 전일담(선택)**  
> **순서를 바꾸면 제대로 설치되지 않을 수 있습니다.** 8월 개방 애드온은 설치하지 마세요.

| 순서 | 바로 다운로드 | 할 일 |
| --- | --- | --- |
| ① 원본 받기 | [공식 개방 패치 · 1.12 GB](https://s3-ap-northeast-1.amazonaws.com/diesirae/dies_irae_r18_patch.zip) | 18세 이상용입니다. **이 ZIP은 풀지 마세요.** |
| ② 개방 패치 적용 | [AEF 한국어 호환 도구 R2 · 8.3 KB](https://github.com/sirecoymarsh/dies-irae-dx-korean-patch/releases/download/steam-2026.12.28-r2/Dies_irae_Steam_AEF_Unlock_KR_20261228_R2.zip) | 도구를 게임 폴더에 풀고 `AEF_R2` 안에 ①의 ZIP을 넣으세요. `1_개방_패치_설치.cmd`를 실행한 뒤 `2_개방_패치_검증.cmd`로 확인하세요. |
| ③ 한글패치 설치 | [기본 한글패치 R2 · 946 MB](https://github.com/sirecoymarsh/dies-irae-dx-korean-patch/releases/download/steam-2026.12.28-r2/Dies_irae_Steam_AA_AEF_KR_20261228_R2.zip) | ZIP 안의 파일과 `data` 폴더를 `malie.exe` 옆에 덮어쓰세요. 시작 언어는 **English**를 고르세요. |
| ④ 선택 사항 | [판테온 전일담 추출기 R2 · 25.9 MB](https://github.com/sirecoymarsh/dies-irae-dx-korean-patch/releases/download/steam-2026.12.28-r2/Dies_irae_Steam_Pantheon_Extractor_KR_20261228_R2.zip) | ③을 마친 뒤 본인이 보유한 일본판 Switch 자료로 전일담을 추가하세요. |

**실행**　AA는 **새 게임 → 새 게임**을 고르세요. [제작사 안내](https://dies-irae-english-localization-project-commences.backerkit.com/hosted_preorders/project_updates?page=4)에 따라 AA에서 루트 하나를 클리어하면 **새 게임 → 연극은 끝났다** 또는 `malie_fabula.exe`로 AEF를 시작할 수 있습니다.

[Steam 설치·업데이트와 판테온 추출 방법](https://github.com/sirecoymarsh/dies-irae-dx-korean-patch/releases/tag/steam-2026.12.28-r2)

| 다른 판본 | 바로 다운로드 | 설치 안내 |
| --- | --- | --- |
| **Nintendo Switch** · 일본판 v0 | [패치 생성 도구 · 641.8 MB](https://github.com/sirecoymarsh/dies-irae-dx-korean-patch/releases/download/switch-2026.12.28/Dies_irae_Switch_KR_20261228.zip) | [Switch판 설치 방법](https://github.com/sirecoymarsh/dies-irae-dx-korean-patch/releases/tag/switch-2026.12.28) |
| **PC DX 패키지판** · AA 및 AEF | [DX 패치 RC1 · 597.5 MB](https://github.com/sirecoymarsh/dies-irae-dx-korean-patch/releases/download/v1.0.0-rc1/Dies_irae_DX_KR_1.0.0-rc1-ui-final.zip) | [DX판 설치 방법](#dx-패키지판-설치) |

> [!WARNING]
> **2026년 8월판 Amantes amentes(AA) 세이브는 Steam R2와 호환되지 않습니다.** 기존 세이브를 따로 보관하고 새 게임을 시작해 빈 슬롯에 저장하세요.

<details>
<summary>개방 패치 설치 위치와 기존 설치자 안내</summary>

도구를 풀고 ①의 ZIP을 넣은 직후에는 다음과 같이 보입니다.

```text
Dies irae ~Amantes amentes~/
├─ malie.exe
└─ AEF_R2/
   ├─ dies_irae_r18_patch.zip
   ├─ 1_개방_패치_설치.cmd
   ├─ 2_개방_패치_검증.cmd
   └─ 도구에 포함된 나머지 파일
```

- ①은 제작사 서버에서 받는 원본입니다. 도구가 `data4.dat`와 `malie_fabula.exe`만 설치합니다. 공식 개방 패치를 이미 풀어 두었다면 원본 두 파일이 게임 폴더에 있는 상태에서 설치 CMD를 실행하세요.
- R2를 이미 설치했다면 도구가 R2를 확인한 경우 ③을 생략하세요. 판테온을 설치한 뒤 기본 패치를 다시 덮어쓰면 전일담 카드가 사라질 수 있습니다.
- 8월용 개방 애드온 1.0.0은 8월 한국어판 1.0.3 전용입니다. 위의 R2 호환 도구는 Steam 원본에서 바로 사용할 수 있습니다.

</details>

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
- [8월 Steam 1.0.3 전용 AEF 개방 애드온](https://github.com/sirecoymarsh/dies-irae-dx-korean-patch/releases/tag/steam-unlock-addon-v1.0.0)에는 본인이 별도로 준비한 공식 개방 패치 ZIP이 필요합니다. 이 애드온은 R2 위에 설치하지 마세요.

[전체 릴리스 보기](https://github.com/sirecoymarsh/dies-irae-dx-korean-patch/releases)

</details>
