# korean-narrative-past-tense

한국어 | [English](README.md)

논문 “근대소설 서술 지문의 ‘-었-’ 의무화와 서술 속도”(이시헌, 전윤우)의 저장소이다. 논문은 1906 ~ 1925년 한국 근대소설의 서술 지문에서, 같은 작품 안의 문장끼리 비교해 ‘-었-’이 요약(여러 날 이상에 걸친 일을 말하는 문장)에 더 쓰이고 현장(장면을 비롯한 다른 서술)에 덜 쓰였는지를 살핀다. 2027년 1월 한국어문교육연구회 제258회 학술대회에서 발표하며, 아직 게재되지 않았다.

## 지금 있는 것

| 자리 | 내용 |
|---|---|
| [`data/codebook/`](data/codebook/) | 사전등록한 코드북 파일 그대로 |
| [`data/works.csv`](data/works.csv) | 작품 230편의 판과 본문의 출처. 본문은 싣지 않음 |
| [`docs/03_codebook.md`](docs/03_codebook.md) | 코드북, 판정 모델, 호출 설정의 안내 |
| [`docs/05_statistics.md`](docs/05_statistics.md) | 추정식, 결론을 정하는 규칙, 모의실험 |
| [`results/simulation.csv`](results/simulation.csv) | 모의실험의 상황별 결과 |

논문의 “저장소의 문서 5”는 [`docs/05_statistics.md`](docs/05_statistics.md)를 가리킨다.

## 나중에 더할 것

측정의 규칙, 코드, 본문을 뺀 문장 표, 결과는 투고를 준비하며 더한다. 두 연구자는 2027년 1월 22일까지 일부 문장을 직접 판정해 LLM의 판정을 확인한다(2단계 판정). 이때 LLM의 판정과 ‘-었-’의 유무를 보지 않아야 하므로, 이 자료들은 판정이 끝난 뒤에 올린다. 아래 파일에는 지금 담을 내용만 적어 두었다.

| 자리 | 담을 내용 |
|---|---|
| [`docs/00_paper_map.md`](docs/00_paper_map.md) | 논문의 표, 그림, 수치와 파일의 짝 |
| [`docs/01_corpus.md`](docs/01_corpus.md) | 작품과 판을 고른 기준, OCR |
| [`docs/02_measurement.md`](docs/02_measurement.md) | 정제와 측정의 규칙 |
| [`docs/04_human_readings.md`](docs/04_human_readings.md) | 감사와 2단계 판정 |
| [`docs/06_registration.md`](docs/06_registration.md) | 사전등록과 달라진 점 |
| [`data/`](data/README.md), [`code/`](code/README.md), [`results/`](results/README.md) | 문장 표, 코드, 결과 |

연구 계획은 2026년 12월 20일 OSF에 사전등록했다(https://osf.io/um82v). 등록은 지금 비공개이며, 논문의 게재가 확정되면 공개된다.

## 이용 조건

[CC BY 4.0](LICENSE)을 따른다.

## 인용

[`CITATION.cff`](CITATION.cff)를 따른다.

## 감사의 말

〈동아일보〉와 〈조선일보〉의 소설 본문을 수집하는 데 도움을 주신 한국학중앙연구원 김병준 교수님께 감사드린다.
