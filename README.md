# Near-Duplicate Text Detection

How can you find copied or lightly rewritten texts without comparing every document with every other one? This project builds two methods from scratch, using only Python, NumPy and pandas, and compares them on the same data:

- **MinHash with LSH** treats a document as a set of short word sequences (shingles) and estimates how much two sets overlap.
- **SimHash with TF-IDF weights** turns a document into a single 64-bit fingerprint and counts the bits that differ.

It was completed by a team of three as a course project for a university Data Mining course.

![F1 on PAN-PC-11 by shingle size and threshold](docs/figures/pan_pc11_f1_comparison.png)

## Results

Each method was tested on labelled pairs, using the threshold that gives it the best F1:

| Dataset | Method | Precision | Recall | F1 |
|---|---|---|---|---|
| PAN-PC-11, 4,000 pairs | MinHash | 0.982 | 0.866 | **0.921** |
| PAN-PC-11, 4,000 pairs | SimHash | 0.801 | 0.790 | 0.795 |
| Short questions, 60 pairs | MinHash | 0.730 | 0.900 | **0.806** |
| Short questions, 60 pairs | SimHash | 0.556 | 1.000 | 0.714 |

- **The threshold matters more than the method.** With the default thresholds and three-word shingles, both methods miss more than 90% of the PAN-PC-11 cases.
- **Single words work better than three-word shingles on both datasets.** On PAN-PC-11, the best F1 of MinHash is 0.782 with three-word shingles and 0.921 with single words. Most of this gap comes from the signature: 128 values cannot measure a very small overlap.
- **SimHash is faster.** It needed about a third of the time per pair, but it raises more false alarms.
- **LSH saves most of the work.** On the 11 sample documents it checks 3 of the 55 possible pairs and still finds every pair above the similarity threshold.

## Installation

Python 3.11 or newer is required.

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt -e .
```

## Usage

The tool has three commands. All options are described in [`CLI_REFERENCE.md`](CLI_REFERENCE.md).

**Compare two documents:**

```bash
python -m plagiarism_engine.cli compare --file-a data/sample_corpus/doc_01.txt --file-b data/sample_corpus/doc_11.txt
```

**Find similar documents in a folder:**

```bash
python -m plagiarism_engine.cli corpus --data data/sample_corpus --threshold 0.25 --output outputs/candidates.csv
```

**Evaluate both methods on labelled pairs:**

```bash
python -m plagiarism_engine.cli pairs --pairs data/raw/quora/sample_pairs.csv --text-col-a question1 --text-col-b question2 --label-col is_duplicate --shingle-size 1 --sweep --output outputs/metrics_swept.csv
```

**Run the tests:**

```bash
pytest
```

The 51 tests cover preprocessing, both methods, the metrics and file handling. They also run on GitHub after every push.

## How it works

1. **Clean the text.** The text is converted to lower case, and punctuation, extra spaces and common English and Persian words are removed. Arabic and Persian forms of the same letter are unified.
2. **MinHash.** The words are grouped into shingles, and 128 hash functions reduce each document to a signature. The share of equal positions in two signatures estimates their Jaccard similarity.
3. **LSH.** Each signature is split into 32 bands. Only documents that share a band are compared exactly.
4. **SimHash.** Each word votes on the 64 bits of the fingerprint with its TF-IDF weight.
5. **Evaluation.** Precision, recall, F1 and time are measured for both methods. With `--sweep`, every distinct score is tried as the threshold.

## Data

| Data | Use | In this repository |
|---|---|---|
| [PAN-PC-11](https://zenodo.org/records/3250095) | 2,000 annotated plagiarism cases and 2,000 unrelated excerpts | No, too large; [`data/raw/README.md`](data/raw/README.md) explains how to build the file |
| Question pairs | 60 synthetic pairs in the format of Quora Question Pairs | Yes |
| Sample documents | 11 short texts, including an empty and a Persian one | Yes |

## Limitations

- Both methods compare words, not meaning. A text that is fully rewritten in other words is usually missed.
- The thresholds were chosen on the same pairs that were used for the evaluation, so the scores are optimistic.
- In the PAN-PC-11 pairs, many plagiarized passages are longer than the unrelated excerpts. A rule that only looks at the length already reaches an F1 of 0.79, so the results on this dataset should be read with care.
- With the default settings, LSH finds a pair with a similarity of 0.5 in about 87% of cases, but a pair with 0.25 in only about 12%. More bands find more of the weaker matches.
- For labelled pairs, the decision uses the MinHash similarity alone. LSH only matters in the folder search.

## Project structure

| Path | Content |
|---|---|
| `src/plagiarism_engine/` | The package: preprocessing, MinHash, LSH, SimHash, evaluation and the command line tool |
| `scripts/prepare_pan_pc11_pairs.py` | Builds the labelled pairs from the PAN-PC-11 corpus |
| `tests/` | Automated tests |
| `notebooks/exploration.ipynb` | Step-by-step walkthrough with figures |
| `data/` | Sample documents, question pairs and notes on the datasets |
| `outputs/` | Saved results of the commands |
| `docs/report.pdf` | Written report |
