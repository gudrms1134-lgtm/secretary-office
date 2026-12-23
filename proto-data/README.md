# 프로토 승부예측 기록 (`proto-data/`)

프로토 봇 **규칙 v1**과 **입력 검증 v1.1**의 152회차(2026-12-23) 기록이다. 전부 로컬 계산·기록이며 베트맨 로그인·구매 자동화는 없다. 개인 계정·인증 정보·금액 같은 개인정보는 담지 않았다.

## 파일

| 파일 | 내용 |
|---|---|
| `ledger.csv` | append-only 기록부. 헤더 1줄 + 데이터 **66행** = v1 모의 32행 + v1.1 모의 32행 + `실구매 / 규칙 미통과` 2행(디트로이트·댈러스). 열: `규칙버전, 회차, 경기, 선택, 유형, 배당, 확인시각, p, EV, 마감직전_p, 결장출처, 미확인항목, 결과, 구분` |
| `books_log.csv` | v1.1 업체별 배당·공정확률·확인시각·출처. 헤더 1줄 + 152회차 **196행**. 같은 회차·경기·업체·확인시각 행은 건너뛰는 append-only |
| `round152_v1_1_bundles.json` | 152회차 v1.1 모의 조합 두 묶음(`피클 v1` · `클로드`). 통과 0개 → `구매 패스`. 각 픽에 `재확인` 여부·사유 포함 |
| `round152_oneline.txt` | 152회차 14경기 한 줄 목록 (베트맨 배당 + 해외 중앙값) |
| `detroit_v1_1_recheck.json` | NBA OKC vs 디트로이트 08:50~08:56 KST 재확인 실측: Oddsportal 홈/원정 16곳, 1X2(무 포함) 12곳, ActionNetwork 6, ESPN, 베트맨 08:51 값 |

## 규칙 v1 요약

- **해외 중앙값**: 기준선(`line`)·연장 포함(`ot`)이 기준과 같은 북이 **3곳 이상**일 때만 사용. 2선택은 `[홈, 원정]`, 3선택은 `[홈, 무, 원정]`. 배당 0·결측 북은 제외하고, 3곳 미만이면 p·EV를 비운다.
- **공정확률**: `p_i = (1/해외_i) / Σ(1/해외)` — 중앙값을 소수 둘째 자리로 반올림한 뒤 p는 반올림하지 않고 계산.
- **EV**: `EV_i = p_i × 베트맨배당_i − 1`.
- **조합**: 확률 = `Πp`, 총배당 = `Π배당`, 기대회수배수 = `확률 × 총배당`.
- **통과 조건(전부 충족)**: EV ≥ +3% (국내 리그 `KBL`·`WKBL`·`남자배구`·`여자배구`는 +5%), 베트맨 배당 1.50~3.00, `WKBL`·`여자배구` 제외, 핵심 선수 출전 확인(`미확인항목`이 비어 있고 `결장출처`가 있음).
- **구매 패스**: 서로 다른 통과 경기가 2개 미만이면 `"구매 패스"`.
- **정배/역배**: 2선택은 배당이 낮은 쪽이 정배, 높은 쪽이 역배. 3선택은 `무`를 뺀 홈·원정 중 최저 배당이 정배, 최고가 역배(동률이면 홈이 정배).
- **모의 조합**: 2·3·5폴은 `WKBL`·`여자배구`·배당 3.00 초과를 제외하고 EV 높은 순(같은 경기는 조합에 1회). 10폴은 경기별 p 최고 선택지 10경기.
- **기록부**: append-only. 마감 직전 p(`마감직전_p`)와 결과(`결과`)는 기존 행을 고치지 않고 같은 키의 보정 행을 끝에 추가하며, 읽을 때 합쳐 쓴다.

## 입력 검증 v1.1 요약

조합 규칙은 v1 그대로 두고 입력 검증만 추가했다(규칙버전 태그 `v1.1`).

1. 해외 중앙값만이 아니라 **업체별 배당·공정확률·확인시각·출처**를 `books_log.csv`에 모두 남긴다.
2. `|베트맨 확인시각 − 해외 확인시각| > 30분` → **재확인**(정확히 30분은 아님, 시각이 없어 비교할 수 없을 때도 재확인).
3. 선택지별 `max(p_book) − min(p_book) > 3%p` → 그 경기 **재확인**(유효 북 2곳 미만도 재확인).
4. **재확인 경기는 통과 탈락**. 사유는 ledger `미확인항목` 칸에 `[재확인] ...` 표식으로 남는다. 모의 기록과 모의 조합 규칙은 유지.

**152회차 v1.1 결과**: 재확인 5경기(선택지 10개 — WKBL KB vs BNK, 남자배구 우리카드 vs 한국전력, EASL 나가사키 vs 푸본, EASL 사우스 고비 vs 알바르크, EASL 홍콩 이스턴 vs 류큐). 디트로이트는 16곳 `p_DET` 편차 0.93%p로 재확인 아님. 통과 0개 → `구매 패스`.

## 원본(raw) URL

- https://raw.githubusercontent.com/gudrms1134-lgtm/secretary-office/main/proto-data/ledger.csv
- https://raw.githubusercontent.com/gudrms1134-lgtm/secretary-office/main/proto-data/books_log.csv
- https://raw.githubusercontent.com/gudrms1134-lgtm/secretary-office/main/proto-data/round152_v1_1_bundles.json
- https://raw.githubusercontent.com/gudrms1134-lgtm/secretary-office/main/proto-data/round152_oneline.txt
- https://raw.githubusercontent.com/gudrms1134-lgtm/secretary-office/main/proto-data/detroit_v1_1_recheck.json
- https://raw.githubusercontent.com/gudrms1134-lgtm/secretary-office/main/proto-data/README.md
