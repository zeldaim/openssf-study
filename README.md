# openssf-study

OpenSSF 무료 과정을 들으면서 정리하는 노트입니다.

강의 내용을 요약만 하면 금방 잊어버려서, 장마다 개념 하나를 골라 **제 프로젝트에 직접 적용해 보고, 바뀌기 전과 후를 비교**하는 방식으로 쓰고 있습니다. 글은 강의 원문이 아니라 제 말로 정리한 것입니다.

## 정리 방식

각 글은 같은 순서로 씁니다. ([TEMPLATE.md](TEMPLATE.md))

1. 개념 — 제 말로 몇 줄
2. 제 프로젝트의 원래 상태 — 파일과 줄 번호까지
3. 적용 — 무엇을 어떻게 바꿨는지
4. 검증 — 시험이나 도구로 확인한 결과
5. 전후 비교
6. 한계와 다음에 할 것

## 목록

| 과정 | 장 | 주제 | 적용한 곳 | 상태 |
|---|---|---|---|---|
| LFD121 Developing Secure Software | 4장 | [최소 권한](LFD121/ch04-least-privilege.md) | multicloud-dr-petclinic 관리 서버 IAM | 적용, 검증 |
| | 4장 | [공개 설계 (Open Design)](LFD121/ch04-open-design.md) | 내 레포 공개 전환 (설계와 비밀 분리) | 적용, 검증 |
| | 5장 | [외부 소프트웨어를 안전하게 쓰기 (고르기 · 받기 · 갱신)](LFD121/ch05-reusing-external-software.md) | reservoir-rtu-lab (평가표, 운영 이미지 정리, 해시 고정, Dependabot) | 적용, 검증 |
| | 9장 | [다른 프로그램 부르기 (주입 · 경로 · 반환값)](LFD121/ch09-calling-other-programs.md) | reservoir-rtu-lab (MQTT 비밀번호 전달, CI 검사기) | 적용, 검증 |

## 지금까지 바뀐 것

| 주제 | 전 | 후 | 확인 |
|---|---|---|---|
| 최소 권한 | 관리 서버에 `AdministratorAccess` | 평소 역할 / 배포 역할로 분리, 배포 권한은 1시간 임시 키 | terraform test 4/4, 검증 스크립트 ERROR 0, Checkov `CKV_AWS_274` 통과 |
| 다른 프로그램 부르기 | MQTT 비밀번호를 명령줄 인자로 넘김 (`ps` 에 보임), 주입 패턴 감시 없음 | 파일 → `mosquitto_passwd -U`, 결과까지 확인 · AST 검사기를 CI 에 | 검사기 고치기 전 1건 → 후 0건, 실제 Docker 시연 통과, CI 360개 통과 |
| 외부 소프트웨어 | 운영 이미지에 pytest 8.3.4 (CVE-2025-71176), CI 는 검증 없이 최신판 설치, 갱신 체계 없음 | 시험 도구 분리 · 해시 600개 고정 설치 · Dependabot · 의존성 평가표 | 이미지 파이썬 취약점 pip 만, 깨끗한 환경 시험 374개 통과 (건너뜀 0) |

## 출처

- [OpenSSF Training](https://openssf.org/training/courses/) (Linux Foundation 무료 과정)
