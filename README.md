<img src="assets/banner.png" width="100%" alt="Sirius.AI 2023: Medical Triage Data">

# Medical Predictive Service: Data Study

A student team project from the **Sirius.AI programme, November 2023**. The idea: a patient calls a clinic and describes their complaints in their own words, and an AI model suggests which specialist they should see. This repository contains the part of the work that happened before any model: understanding the dataset and turning free-text complaints into features a model can learn from.

## What is in the repository

| File | What it is |
|:--|:--|
| `Parsing.ipynb` | Notebook that cleans the complaints column and builds new features from it |
| `med_prot.csv` | Source data: 12,765 pseudonymised visit records (age, sex, doctor's speciality, complaints, medical history) |
| `output.csv` | Result of the notebook: 9,816 records with 15 new binary features |
| `Project.pdf` | Project presentation, 18 slides, in Russian: market review, data study, model design |

There is no model code here. The network described in `Project.pdf` was trained separately and is not part of this repository.

## How the notebook works

```mermaid
flowchart LR
  A[med_prot.csv<br>12,765 records] --> B[Drop unused columns]
  B --> C[Remove records<br>with no complaints]
  C --> D[Split complaints<br>into phrases]
  D --> E[Lemmatise<br>with pymorphy2]
  E --> F[Count phrase<br>frequency]
  F --> G[Top 15 complaints<br>as binary features]
  G --> H[output.csv<br>9,816 records]
```

1. **Filter.** About a quarter of the records say "no complaints", "routine check-up" or similar. These rows are removed, because they carry no signal for routing a patient.
2. **Normalise.** Complaints are written by different doctors in different styles. The text is lower-cased, split into separate phrases and every word is reduced to its dictionary form with `pymorphy2`, so that "headaches" and "headache" count as the same complaint.
3. **Rank.** All phrases are counted. The most frequent ones are weakness, nasal congestion, headache, fatigue, runny nose, dizziness and sore throat.
4. **Encode.** The 15 most frequent complaints become 15 columns with 0 or 1 for each record.

## Findings from the data study

From `Project.pdf`:

- 12,765 unique records, 80 doctor specialities, complaints present in 10,297 records
- most complaints are shorter than 40 words; the longest has 1,162
- the 30 to 40 age group visits doctors most often, and women about 1.5 times as often as men
- specialities are very unevenly represented, so the team kept the most frequent ones and merged the rest into "other"

The prototype model described in the presentation takes the complaint text and the patient's age and sex as two separate inputs and reached about 80% accuracy in predicting the speciality.

## Team and my role

I was the **team captain**.

- Pavel Konchakov
- Ilya Grigoriev ([z1nex-1](https://github.com/z1nex-1))
- Vlad Goncharov ([GVCHEMPION](https://github.com/GVCHEMPION))

## Stack

Python · pandas · NumPy · pymorphy2 · Jupyter / Google Colab

## How to run

`pymorphy2` does not work on Python 3.11 or newer, so use Python 3.10 or Google Colab.

```bash
git clone https://github.com/ArPicasso/Sirius_AI_2023.git
cd Sirius_AI_2023
pip install pandas numpy gdown pymorphy2 pymorphy2-dicts-ru jupyter
jupyter notebook Parsing.ipynb
```

Run all cells. The notebook reads `med_prot.csv` from the same folder and writes `output.csv`. Lemmatising the whole column takes a few minutes.
