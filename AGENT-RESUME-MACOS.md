# 에이전트 인계 · macOS

이 문서 전체를 새 에이전트에게 붙여넣고, 맨 아래 **이번에 할 일**을 채운다.

## 맡길 작업

캡스톤의 **드론 비전 추적기** 작업을 이어받아줘. Python GUI에서 카메라나 저장 영상을 입력으로 써서 지정한 드론 한 대를 검출하고 추적한다. 통합 작업에는 Arduino와 PCA9685로 카메라 거치대의 좌우·상하 두 축을 움직이는 기능이 있다. 내가 이번에 요청한 범위 안에서 실제 복원본과 현재 GitHub 상태를 확인하고 이어서 작업해줘.

## 사용할 백업

- **내 Google Drive에서 받은 압축파일이 있다면** `capstone-2026-12-10.tar.zst`를 사용한다. 약 25.1GB인 단일 파일이며 압축 해제에 복원 키가 필요 없다.
- **GitHub 릴리스에서 복원한다면** `capstone-20261210.tar.zst.age.part-aaa`부터 `part-aap`까지 16개와 `SHA256SUMS.txt`를 받는다. 기존 `recovery-key.age`의 로컬 경로와 공식 `age v1.4.0`이 필요하다. 릴리스의 전체 폴더 백업은 이 분할 파일들이다. 복원 키는 로컬 파일로만 다룬다. [암호화 백업 릴리스](https://github.com/ljwoo8942/capstone-backup-20261210/releases/tag/snapshot-2026-12-10) · [age 공식 배포본](https://github.com/FiloSottile/age/releases/tag/v1.4.0)
- 복원 후 사용할 경로는 비어 있는 새 디렉터리로 잡는다. 아래 스트리밍 방식은 약 25.1GB의 다운로드 사본과 약 27.9GB의 복원 데이터가 각각 들어갈 공간이 필요하다. 같은 드라이브를 사용한다면 약 60GB 이상의 여유 공간을 확인한다. 사본에 맞는 블록 하나를 실행한다.

## macOS에서 복원

터미널에 `zstd`가 있는지 확인한다. macOS 기본 `/usr/bin/tar`로 파일·링크와 macOS용 메타데이터를 복원한다. 아래 예시의 다운로드와 키 위치는 실제 경로로 맞춘다.

**Drive의 단일 압축파일을 받은 경우**

```bash
(
  set -euo pipefail
  export LC_ALL=C
  capstone_archive="$HOME/Downloads/capstone-2026-12-10.tar.zst"
  capstone_dest="$HOME/capstone-restore-20261210"
  printf '%s  %s\n' 'bc2f354ee1a90cc9113802bdc44d16d035f37e5ef40b596be0b8693492a95e83' "$capstone_archive" | shasum -a 256 -c -
  mkdir -m 700 "$capstone_dest"
  zstd -dc "$capstone_archive" |
    /usr/bin/tar -xpf - --acls --xattrs --fflags --mac-metadata -C "$capstone_dest"
)
```

**GitHub의 암호화 조각을 받은 경우**

기존 맥의 복원 키트는 `~/Documents/캡스톤_백업_복원_20261210`에 저장했다. 다른 맥에서 작업하면 기존 키 파일을 보관한 경로와 해당 맥 아키텍처용 `age v1.4.0` 실행 경로를 지정한다.

```bash
(
  set -euo pipefail
  export LC_ALL=C
  capstone_parts="$HOME/Downloads/capstone-parts"
  capstone_kit="$HOME/Documents/캡스톤_백업_복원_20261210"
  capstone_age="$capstone_kit/age"
  capstone_key="$capstone_kit/recovery-key.age"
  capstone_dest="$HOME/capstone-restore-20261210"
  cd "$capstone_parts"
  printf '%s  %s\n' 'f5674bc0275f3b83f10de7cbb6ca6c1ca60bc9693e14610b62e288077e9cfb75' 'SHA256SUMS.txt' | shasum -a 256 -c -
  shasum -a 256 -c SHA256SUMS.txt
  test -x "$capstone_age"
  test -r "$capstone_key"
  mkdir -m 700 "$capstone_dest"
  cat capstone-20261210.tar.zst.age.part-aa[a-p] |
    "$capstone_age" -d -i "$capstone_key" |
    zstd -dc |
    /usr/bin/tar -xpf - --acls --xattrs --fflags --mac-metadata -C "$capstone_dest"
)
```

Mac에서 백업 파일을 다시 받아 풀고 원본과 대조한 결과 파일과 폴더 차이는 0건이었다. 일반 권한으로 복원하면 그룹이나 macOS에서 다시 부여하는 보안 속성이 달라질 수 있다. 원래 소유자·그룹까지 맞춰야 하면 아카이브에 기록된 값과 복원 사용자 권한을 확인한다.

## macOS에서 프로그램 실행

새 경로에서 `drone-vision-tracker`를 열고 해당 작업본의 **Python 3.11과 Tk** 환경을 준비한다. 기존 `.venv`에는 이전 맥 경로가 남을 수 있어 새 환경에서 직접 실행한다. 아래는 저장소의 ARM64용 잠금 파일을 사용하는 예시다. [macOS GUI 설치 안내](https://github.com/ckrhehfl/drone-vision-tracker/blob/main/docs/camera-gui.md)

```bash
python3.11 -m venv .venv-macos
.venv-macos/bin/python -m pip install -r requirements-macos.lock.txt
.venv-macos/bin/python -m pip check
.venv-macos/bin/python -m tools.camera_gui
```

Finder에서 `드론 카메라 실행.command`를 열면 저장소 루트의 `.venv/bin/python`을 사용한다. 그 방식으로 실행할 때는 해당 경로의 환경을 확인한다. 테스트는 준비한 환경에서 `.venv-macos/bin/python -m tools.ci`로 실행한다.

Apple Silicon과 macOS 15 이상에서는 선택한 모델에 맞는 Core ML 변환본이 준비돼 있으면 자동 검출에서 우선 사용한다. `models/local/coreml`의 변환본과 원본 가중치 해시를 대조하고, 자동 선택된 Core ML의 시작 실패가 MPS나 앱에서 선택한 장치로 전환되는지도 확인한다. 모델을 바꿨다면 같은 가상환경에서 `requirements-coreml-macos.txt`를 설치하고 해당 모델을 `python -m tools.coreml_detector --model <가중치 경로>`로 변환하는 절차를 따른다. USB 카메라는 카메라 권한·장치 목록·실제 영상 수신 순서로 확인한다. [Core ML 및 카메라 안내](https://github.com/ckrhehfl/drone-vision-tracker/blob/main/docs/camera-gui.md#core-ml-자동-검출)

## 복원한 코드에서 먼저 볼 것

1. 복원한 캡스톤 폴더 안의 `drone-vision-tracker`를 확인한다. 같은 이름의 시험용 작업 폴더가 여러 개 있을 수 있다. 작업할 저장소 루트에서 아래 상태를 기록해 복원 작업과 팀 저장소를 구분한다.

   ```text
   git rev-parse --show-toplevel
   git status --short --branch
   git log -1 --oneline
   git remote
   git worktree list --porcelain
   ```

2. 백업에는 로컬 변경과 Git 메타데이터, 모델, 데이터와 시험 기록이 들어 있다. 이동한 작업 트리의 `.git` 포인터나 심볼릭 링크가 예전 맥 경로를 가리키면, 원본 복원본을 보존하고 작업용 사본에서 링크가 가리켜야 할 위치를 확인한다. 원격 내용을 가져오기 전에 현재 작업 트리와 커밋을 기록한다. [팀 저장소](https://github.com/ckrhehfl/drone-vision-tracker)
3. 실행 환경과 활성 모델은 이 복원본에서 확인한다. `models/local`의 가중치, GUI의 선택 모델과 파일 해시, 데이터셋 경로와 평가 영상이 서로 맞는지 본다. 학습을 이어가는 경우 원본 라벨과 모델을 보존하고, 독립 평가 영상은 계속 평가용으로 사용한다. [프로젝트 GUI 안내](https://github.com/ckrhehfl/drone-vision-tracker/blob/main/docs/camera-gui.md)

## 어디부터 이어갈지 판단할 근거

- **2026-12-11에 확인한 팀 저장소**의 `main`은 `290656b0`이고 PR #40은 병합됐다. 준비된 Core ML을 macOS 자동 검출에서 먼저 선택하는 변경이다. [병합된 PR #40](https://github.com/ckrhehfl/drone-vision-tracker/pull/40)
- **전체 통합 PR #39**는 `codex/final-1-integration`의 `98f281de`에서 열린 초안이다. 이 PR에 자동 검출·재획득, 수동 지정 추적, 카메라의 자동 모터 추종, 키보드 수동 모터 조작, 녹화와 측정 기록, 4K 크롭과 카메라 입력 모드가 들어 있다. 원격 `final_1`은 `ec8be754`에 있는 별도 브랜치다. 작업을 재개할 때 세 브랜치와 복원한 로컬 작업본을 다시 대조한다. [통합 PR #39](https://github.com/ckrhehfl/drone-vision-tracker/pull/39) · [final_1 브랜치](https://github.com/ckrhehfl/drone-vision-tracker/tree/final_1)
- **PR #39에서 확인할 남은 항목**은 하드웨어를 활성화한 펌웨어의 설치값 검증과 동일 커밋의 실물 시험이다. 영상 종료·입력 장애 때의 정지, 통신 단절·재연결 후 잠금, 장착 상태에서 두 축 방향·운용 범위·간섭을 현재 상태와 대조한다. [통합 PR의 검증 기록](https://github.com/ckrhehfl/drone-vision-tracker/pull/39#issuecomment-7395708691)
- **마지막 로컬 이슈 기록**에 추종 중 `모터 응답 시간 초과(HOLD)`로 잠긴 경우가 있다. 이 이슈를 이어갈 때는 실행 중인 소스, 실제 보드에 올라간 펌웨어, 포트와 마지막 명령, 오류 직전 영상·측정 기록을 먼저 대조한다. 통합 코드에서는 `tools/vision_motors.py`와 `firmware/vision_follow/vision_follow.ino`를 먼저 본다. [카메라 모터 시운전 안내](https://github.com/ckrhehfl/drone-vision-tracker/blob/98f281dee7ea91e6693d6d0a699000211baa5df1/docs/vision-motors.md)

## 확인 순서

1. 해당 작업본의 지침과 의존성을 확인한다. 저장 영상과 모의 장치로 GUI 시작·종료, 자동 검출의 대상 소실·재획득, 수동 지정 유지·해제 중 요청과 관련된 경로를 먼저 확인한다. 검출 개선이라면 화면 하단·모서리, 상하 반전, 프로젝터 조작부 오검출을 같은 영상에서 비교한다.
2. 프로젝트의 `python -m tools.ci`를 해당 가상환경에서 실행한다. 모델 경로, 영상 입력, 카메라 수신, 모의 포트, 실제 움직임은 각각 확인한 조건과 커밋을 기록한다.
3. 실물 점검이 요청됐으면 외부 모터 전원 분리 상태에서 보드·드라이버·구동 잠금부터 확인한다. 구동과 펌웨어 업로드는 현재 사용자가 요청한 범위에서 진행한다. 변경 결과와 남은 확인 항목은 한국어로 정리한다.

## 이번에 할 일

> 여기에 이번 세션에서 원하는 작업을 한 문장으로 적는다.
