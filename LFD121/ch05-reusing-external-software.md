# LFD121 5장 — 외부 소프트웨어를 안전하게 쓰기 (Reusing External Software)

2026-12-01 · 적용한 곳: [reservoir-rtu-lab](https://github.com/zeldaim/reservoir-rtu-lab) (개발 문서 3.51)

내 코드보다 AI 생성 코드가 훨씬 많다. 그래서 무엇을 고르고, 어떻게 받고, 얼마나 빨리 갱신하느냐가 내 보안의 대부분을 정한다. 의존성 하나하나가 지원 문제이자 공급망 공격의 통로다.

## 개념

- **고르기 (OpenSSF Concise Guide for Evaluating OSS):**
  - 정말 필요한가
  - 진짜 그 프로젝트인가 (이름 흉내 = typosquatting)
  - 최근 12개월 안에 활동·릴리스가 있고 관리자가 둘 이상인가
  - 보안 습관: OpenSSF Best Practices 배지, Scorecard, 브랜치 보호, CI 시험, 취약점 신고 절차
  - 안전하게 쓰기 쉬운가 (안전한 기본값)
  - 라이선스가 있는가
  - 격리된 곳에서 먼저 써 봤는가
  - 유행만 보고 고르지 않는다
- **받기:**
  - 이름을 정확히 쓴다 (`-`/`_`, `1`/`l`, `0`/`O`)
  - 공식 출처, https만 쓴다
  - 며칠 기다렸다가 설치하는 것도 방법이다
  - `curl | sh`는 피한다
  - 서명을 확인한다 (sigstore)
  - 실행 중에 외부에서 받아 오는 것에 기대지 않는다
  - **의존성 혼동(dependency confusion, CWE-427)** 대비: 저장소를 하나로 하거나 출처를 지정하고, 버전 고정 + 해시 검증을 한다
- **갱신하기:**
  - 패키지 관리자·잠금 파일로 정확한 버전을 알고 빨리 올릴 수 있게 한다
  - 문서화된 인터페이스만 쓰고 낡은 인터페이스는 바꾼다
  - 로컬 포크를 만들지 않고 고친 것은 업스트림에 보낸다
  - 너무 뒤처지지 않게 하고, 알려진 취약점을 감시한다 (SCA)
- 재사용이 무서워서 전부 직접 쓰는 것은 답이 아니다 (퀴즈 3.3: False). **위험 관리**다.

## 장에 나온 사례

| 사례 | 무엇 | 내 프로젝트에 대입 |
|---|---|---|
| WordPress 2021 (PatchStack) | 취약점의 0.58%만 코어에서 나오고, 나머지는 플러그인·테마. 치명적 취약점이 있는 플러그인의 29%는 패치가 없었다 | 내 서버도 코어(fastapi)보다 하위 의존성·베이스 이미지 쪽 취약점이 대부분 (OS 패키지 High 82건) |
| `jeIlyfish` / `python3-dateutil` (PyPI, 2019) | 이름을 흉내 낸 패키지가 SSH·GPG 키를 훔쳤다 | 직접 의존성 11개의 출처 저장소를 deps.dev로 확인 → 모두 공식 조직 |
| Equifax (Apache Struts, 2017) | 3월 6일에 수정이 나왔는데 7월 29일에야 패치했다. 그 사이 5월 13일부터 유출, 1억 4,550만 명 피해 | 갱신 체계가 없었다 → Dependabot 주 1회 + 매주 취약점 재스캔 (CI) |

## 원래 상태

| 프로젝트 | 위치 | 문제 |
|---|---|---|
| reservoir-rtu-lab | `server/requirements.txt` | **시험 도구 `pytest 8.3.4`가 운영 서버 이미지에 들어 있었다.** 그 버전에 CVE-2025-71176이 있다 (임시 디렉터리 처리, 9.0.3에서 수정) |
| reservoir-rtu-lab | `requirements-dev.txt` → CI | numpy·scikit-learn·cryptography·paho-mqtt가 버전도 해시도 없었다. CI가 실행할 때마다 그때의 최신판을 검증 없이 받았다 |
| reservoir-rtu-lab | 레포 전체 | 자동 갱신 도구가 없다. uvicorn·pydantic·pymodbus가 1년 넘게 뒤처져 있다 |
| reservoir-rtu-lab | `firmware/rtu/libraries.txt` | Arduino 라이브러리 버전 고정이 없다. Adafruit 두 개는 Scorecard 2.9·3.3 |

## 적용

1. **평가표** (`supply-chain/dep_eval.py`):
   - 직접 의존성마다 출처 저장소, 라이선스, 쓰는 버전과 최신 버전, 알려진 취약점(OSV, 별칭으로 묶어서 셈), Scorecard를 표로 만든다.
   - 다시 볼 기준: 라이선스 없음, 1년 넘은 버전, 취약점 있음, Scorecard 5 미만, Maintained 5 미만.
2. **운영 이미지에서 시험 도구 빼기:**
   - 런타임 의존성(`requirements.txt`)과 시험 의존성(`requirements-test.txt`)을 나눴다.
   - 이미지에서 `tests/`도 뺐다.
   - 시험용 pytest는 9.2.0으로 올렸다.
3. **해시로 고정해서 받기:**
   - `requirements-dev.lock`을 만들었다 (하위 의존성까지 40개, 해시 600개).
   - CI와 같은 Linux·Python 3.12 환경에서 `pip-compile --generate-hashes`로 생성했다.
   - CI는 `pip install --require-hashes`로만 설치한다.
4. **갱신:** Dependabot이 GitHub Actions, pip, Docker 베이스 이미지를 주 1회 묶어서 PR을 연다. 그 PR도 CI를 통과해야 합친다.

## 검증

| 방법 | 결과 |
|---|---|
| 새 이미지 SBOM → grype | 파이썬 취약점 패키지 `pip, pytest` → `pip`만 남음. 배포 게이트 통과 |
| 새 이미지에 pytest·httpx가 있는가 | 없음 (`find_spec` False). 서버 healthz와 장치 전송(200) 정상 |
| 깨끗한 컨테이너에서 해시 고정 설치 → 시험 전체 `--strict` | **374개 통과, 건너뜀 0** |
| 평가표 | 출처 저장소 11/11 공식 조직. 뒤처진 것 3개(uvicorn, pydantic, pymodbus) |

## 이번에 내가 낸 사고 (같이 적는다)

깨끗한 컨테이너에서 잠금 파일로 시험을 돌리다가 발견했다. 바로 전 커밋(HAI 평가)에서 넣은 시험 파일이 import 경로를 잘못 써서, **CI가 plant 시험 42개를 SKIP으로 빼고도 "성공"을 표시하고 있었다.**

시험 실행기가 "레포 안 모듈을 못 찾음"과 "외부 패키지 미설치"를 구분하지 않은 것이 원인이다. 이제 레포 안 모듈을 못 찾으면 실패로 처리하고, CI에서는 SKIP도 실패로 본다.

이번 장의 "정확한 버전을 알고, 같은 조건에서 다시 돌릴 수 있어야 한다"가 남의 코드만이 아니라 내 시험에도 해당한다는 걸 보여 준 사례다.

## 전후 비교

| 항목 | 전 | 후 |
|---|---|---|
| 운영 이미지의 시험 도구 | pytest 8.3.4 (CVE 1건) + httpx + 시험 코드 | 없음 |
| CI 의존성 설치 | 버전·해시 없이 최신판 | 해시 600개로 고정, 하나라도 다르면 실패 |
| 갱신 | 사람이 생각날 때 | Dependabot 주 1회 + 매주 취약점 재스캔 |
| 의존성 평가 근거 | 없음 | 평가표 (`docs/data/dep_eval.md`) |
| 시험 누락 감지 | SKIP을 성공으로 봄 | 레포 안 import 실패는 FAIL, CI는 SKIP도 FAIL |

## 한계와 다음

- 평가표의 "최신"은 deps.dev 기준이다. httpx처럼 개발판(1.0.0.dev6)을 최신으로 보여 줄 때가 있다.
- Scorecard가 없는 프로젝트(fastapi, pymodbus 등)는 판단 근거가 비어 있다.
- 코드를 직접 읽어 악성 여부를 본 것은 아니다.
- Arduino 라이브러리 버전 고정은 Wokwi에서 확인할 수 없어서 하지 않았다.
- uvicorn·pydantic·pymodbus 업그레이드는 Dependabot PR로 미뤘다 (과제 기능 동결 전이라).
- 다음: 6장 이후. 구현 쪽(입력 검증 등)을 같은 프로젝트에 대입한다.
