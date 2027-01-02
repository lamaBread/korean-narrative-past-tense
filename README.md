# korean-narrative-past-tense

[한국어](README.ko.md) | English

This is the companion repository for the paper “Narrative Speed and the Obligatorification of *-ess-* (‘-었-’) in the Narration of Modern Korean Fiction” (근대소설 서술 지문의 ‘-었-’ 의무화와 서술 속도, in Korean) by Siheon Lee and Yunu Jeon. The paper studies the narration of modern Korean fiction from 1906 to 1925. Comparing sentences within the same work, it asks whether the past-tense suffix *-ess-* (‘-었-’) was used more in summaries (sentences about events or states that last several days or more) and less in other narration, such as scenes. It will be presented at the 258th conference of the Society for Korean Language & Literary Research (한국어문교육연구회) in January 2027 and has not been published yet.

## What is here now

| Where | What |
|---|---|
| [`data/codebook/`](data/codebook/) | The codebook files as preregistered |
| [`data/works.csv`](data/works.csv) | Editions and text sources of the 230 works (in Korean; the texts are not included) |
| [`docs/03_codebook.md`](docs/03_codebook.md) | Guide to the codebook, the language models and their call settings |
| [`docs/05_statistics.md`](docs/05_statistics.md) | Estimators, the rules for drawing conclusions, and a simulation that tests them |
| [`results/simulation.csv`](results/simulation.csv) | Simulation results by scenario |

The documents are in Korean. “저장소의 문서 5” (repository document 5) in the paper means [`docs/05_statistics.md`](docs/05_statistics.md).

## What will be added

The measurement rules, the code, a sentence table without the text, and the results will be added after January 22, 2027, as we prepare the paper for submission to a journal. A large language model (LLM) judged which sentences are summaries. Until January 22, the two of us are judging some of the sentences ourselves to check the LLM’s judgments (stage 2). While judging, we must not see the LLM’s judgments or whether a sentence contains *-ess-*, so these materials cannot be public yet. For now the files below only list what they will contain.

| Where | What it will contain |
|---|---|
| [`docs/00_paper_map.md`](docs/00_paper_map.md) | Which file each table, figure and number in the paper comes from |
| [`docs/01_corpus.md`](docs/01_corpus.md) | How works and editions were chosen, OCR |
| [`docs/02_measurement.md`](docs/02_measurement.md) | Cleaning and measurement rules |
| [`docs/04_human_readings.md`](docs/04_human_readings.md) | The audit and the stage 2 judgments |
| [`docs/06_registration.md`](docs/06_registration.md) | Departures from the preregistration |
| [`data/`](data/README.md), [`code/`](code/README.md), [`results/`](results/README.md) | Sentence table, code, results |

The study was preregistered on OSF on December 20, 2026 (https://osf.io/um82v). The registration is private until the paper is accepted for publication.

## Licence

[CC BY 4.0](LICENSE).

## Citation

See [`CITATION.cff`](CITATION.cff).

## Acknowledgements

We thank Byungjun Kim (Academy of Korean Studies) for help in collecting the texts of fiction published in the newspapers *Dong-A Ilbo* and *Chosun Ilbo*.
