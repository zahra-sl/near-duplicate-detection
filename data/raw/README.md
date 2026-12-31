# `data/raw/`

Large third-party datasets go here and are ignored by git. Only this note and
a small demo file, `quora/sample_pairs.csv`, are tracked.

## Datasets

| Dataset | Content | Source |
|---|---|---|
| PAN-PC-11 | Documents with inserted plagiarism cases, partly obfuscated or translated | [Zenodo, DOI 10.5281/zenodo.3250095](https://zenodo.org/records/3250095) |
| Quora Question Pairs | More than 400,000 question pairs labelled duplicate or not | Hugging Face / Kaggle |
| Stack Exchange Duplicates | Posts marked as duplicates | Hugging Face |

The project was evaluated on PAN-PC-11 and on the demo file. The other two
datasets can be used with the same `pairs` command but were not tested.

## Preparing PAN-PC-11

Download both parts of the archive from Zenodo and extract them here:

```
data/raw/pan-plagiarism-corpus-2011/
├── external-detection-corpus/        <- used by this project
│   ├── source-document/part1 ... part23/
│   └── suspicious-document/part1 ... part23/
└── intrinsic-detection-corpus/       <- no source documents, not used
```

Every document has a `.txt` file and an `.xml` file. The XML of a suspicious
document marks where each plagiarized passage is and which source it came from:

```xml
<feature name="plagiarism" this_offset="5" this_length="1000"
         source_reference="source-documentABC.txt"
         source_offset="100" source_length="1000" />
```

`scripts/prepare_pan_pc11_pairs.py` turns these annotations into a CSV file for
the `pairs` command:

```bash
# Optional: list the feature names used in the corpus
python scripts/prepare_pan_pc11_pairs.py \
    --corpus-dir data/raw/pan-plagiarism-corpus-2011/external-detection-corpus \
    --inspect

# Build 2,000 positive and 2,000 negative pairs
python scripts/prepare_pan_pc11_pairs.py \
    --corpus-dir data/raw/pan-plagiarism-corpus-2011/external-detection-corpus \
    --output data/processed/pan_pc11_pairs.csv \
    --limit-positive 2000
```

- **Positive pairs** are the annotated passage and its source passage.
- **Negative pairs** are random excerpts of up to 1,000 characters from two
  different documents.

Always point `--corpus-dir` at `external-detection-corpus`. The intrinsic
corpus uses the same document numbers for other documents.

### Known limitations of the sample

- Positive passages have between 140 and 26,608 characters, but negative
  excerpts stop at 1,000. Length therefore gives away part of the label.
- The first 2,000 cases are taken in the order in which the file system lists
  the files, so another machine may select other cases.
- Negatives exclude only the document pairs that appear among the extracted
  positives, not every pair annotated in the corpus.

## `quora/sample_pairs.csv`

A synthetic file with 60 question pairs in the Quora format (`question1`,
`question2`, `is_duplicate`), written by hand for this project. It is not a
sample of the real Quora dataset.

| `difficulty` | Pairs | Label | Meaning |
|---|---:|---:|---|
| `light_duplicate` | 15 | 1 | Same question with a small wording change |
| `heavy_duplicate` | 15 | 1 | Same question in different words |
| `easy_negative` | 24 | 0 | Unrelated questions |
| `hard_negative` | 6 | 0 | Same sentence pattern, different topic |
