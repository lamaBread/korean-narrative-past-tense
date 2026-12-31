# korean-narrative-past-tense

[한국어](README.ko.md) | English

This is the companion repository for the paper “근대소설 서술 지문의 ‘-었-’ 의무화와 서술 속도” by Siheon Lee and Yunu Jeon (in Korean). The paper asks whether sentences that summarize several days or more took the past-tense suffix ‘-었-’ (*-ess-*) more often than other narrative sentences in the same work, using Korean fiction printed between 1906 and 1925. It will be presented at the 258th conference of 한국어문교육연구회 in January 2027 and has not been published yet.

## What is here now

| Where | What |
|---|---|
| [`data/codebook/`](data/codebook/) | The codebook files as registered, unchanged |
| [`data/works.csv`](data/works.csv) | Editions and text sources of the 230 works (in Korean; the texts are not included) |
| [`docs/03_codebook.md`](docs/03_codebook.md) | Guide to the codebook, the model and the call settings |
| [`docs/05_statistics.md`](docs/05_statistics.md) | Estimators, the rules for each conclusion, and the simulation |
| [`results/simulation.csv`](results/simulation.csv) | Simulation results by scenario |

The documents are in Korean. “저장소 문서 3” (repository document 3) in the paper means `docs/03_…`.

## What will be added

The measurement rules, the code, a sentence table without the text, and the results will be added after the stage 2 ratings end on January 22, 2027, as we prepare the paper for submission. The two authors are the raters, and publishing these earlier would break their blinding. For now the files below only list what they will contain.

| Where | What it will contain |
|---|---|
| [`docs/00_paper_map.md`](docs/00_paper_map.md) | Which file each table, figure and number comes from |
| [`docs/01_corpus.md`](docs/01_corpus.md) | How works and editions were chosen, OCR |
| [`docs/02_measurement.md`](docs/02_measurement.md) | Cleaning and measurement rules |
| [`docs/04_human_readings.md`](docs/04_human_readings.md) | The audit and the stage 2 ratings |
| [`docs/06_registration.md`](docs/06_registration.md) | Departures from the preregistration |
| [`data/`](data/README.md), [`code/`](code/README.md), [`results/`](results/README.md) | Sentence table, code, results |

The study was preregistered on OSF on December 20, 2026 (https://osf.io/um82v). The registration is private until the paper is accepted.

## Licence

Data and documents: CC BY 4.0 ([`LICENSE-DATA`](LICENSE-DATA)). Code, when added: Apache License 2.0 ([`LICENSE`](LICENSE)).

## Citation

See [`CITATION.cff`](CITATION.cff).
