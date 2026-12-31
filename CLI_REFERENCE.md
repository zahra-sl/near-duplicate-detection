# Command reference

Run all commands from the project root after installing the package (see the
README). The commands are written for Linux and macOS. In Windows PowerShell,
put each command on one line and leave out the `\`.

`plagiarism-engine` can be used in place of `python -m plagiarism_engine.cli`,
and `--help` after any command lists its options.

## `compare`: two documents

```bash
python -m plagiarism_engine.cli compare \
    --file-a data/sample_corpus/doc_01.txt \
    --file-b data/sample_corpus/doc_11.txt \
    --output outputs/two_file_compare.json
```

Prints the exact Jaccard similarity, the MinHash estimate, whether LSH would
report the pair, and the SimHash distance and similarity. For this pair the
exact similarity is 0.4835 and the estimate is 0.5312.

| Option | Default | Meaning |
|---|---|---|
| `--file-a`, `--file-b` | required | The two text files |
| `--shingle-size` | 3 | Words per shingle |
| `--num-perm` | 128 | Length of the MinHash signature |
| `--num-bands` | 32 | LSH bands; must divide `--num-perm` |
| `--hash-bits` | 64 | SimHash fingerprint width, from 1 to 64 |
| `--output` | none | Also save the result as JSON |

## `corpus`: similar documents in a folder

```bash
python -m plagiarism_engine.cli corpus \
    --data data/sample_corpus \
    --threshold 0.25 \
    --shingle-size 3 \
    --output outputs/candidates.csv
```

Finds candidate pairs with LSH, checks them with the exact Jaccard similarity
and saves the pairs that reach the threshold. On the sample documents it
reports three pairs. With `--threshold 0.6`, only the exact copy is left
(`outputs/candidates_strict.csv`).

| Option | Default | Meaning |
|---|---|---|
| `--data` | required | Folder with `.txt` files; subfolders are not read |
| `--threshold` | 0.25 | Smallest exact Jaccard similarity to report |
| `--output` | required | CSV file for the result |

`--shingle-size`, `--num-perm` and `--num-bands` work as in `compare`.

## `pairs`: evaluation on labelled pairs

With fixed thresholds:

```bash
python -m plagiarism_engine.cli pairs \
    --pairs data/raw/quora/sample_pairs.csv \
    --text-col-a question1 --text-col-b question2 --label-col is_duplicate \
    --shingle-size 1 --minhash-threshold 0.13 --simhash-threshold 0.46 \
    --output outputs/metrics.csv
```

With the threshold that gives the best F1:

```bash
python -m plagiarism_engine.cli pairs \
    --pairs data/raw/quora/sample_pairs.csv \
    --text-col-a question1 --text-col-b question2 --label-col is_duplicate \
    --shingle-size 1 --sweep \
    --sweep-output outputs/threshold_sweep.csv \
    --output outputs/metrics_swept.csv
```

Both give an F1 of 0.806 for MinHash and 0.714 for SimHash. With `--limit 30`
only the first 30 rows are used (`outputs/metrics_first30.csv`).

| Option | Default | Meaning |
|---|---|---|
| `--pairs` | required | CSV file with the labelled pairs |
| `--text-col-a`, `--text-col-b` | required | Columns with the two texts |
| `--label-col` | required | Column with 1 for duplicate and 0 for not |
| `--limit` | all rows | Use only the first N rows |
| `--shingle-size` | 3 | Words per shingle; used by MinHash only |
| `--minhash-threshold` | 0.5 | Decision threshold for MinHash |
| `--simhash-threshold` | 0.85 | Decision threshold for SimHash |
| `--sweep` | off | Choose the threshold with the best F1 instead |
| `--sweep-output` | none | Save the results for every threshold |
| `--output` | required | CSV file for the metrics |

`--num-perm`, `--num-bands` and `--hash-bits` work as in `compare`.

## PAN-PC-11

The corpus has to be downloaded first; see
[`data/raw/README.md`](data/raw/README.md) for the download and for the command
that creates `data/processed/pan_pc11_pairs.csv`. The three result files in
`outputs/` come from these runs:

```bash
# Single words, best threshold -> F1 0.921 (MinHash) and 0.795 (SimHash)
python -m plagiarism_engine.cli pairs \
    --pairs data/processed/pan_pc11_pairs.csv \
    --text-col-a text_a --text-col-b text_b --label-col label \
    --shingle-size 1 --sweep \
    --sweep-output outputs/pan_pc11_threshold_sweep.csv \
    --output outputs/metrics_pan_pc11.csv

# Three-word shingles, best threshold
python -m plagiarism_engine.cli pairs \
    --pairs data/processed/pan_pc11_pairs.csv \
    --text-col-a text_a --text-col-b text_b --label-col label \
    --shingle-size 3 --sweep \
    --output outputs/metrics_pan_pc11_k3.csv

# Three-word shingles, default thresholds
python -m plagiarism_engine.cli pairs \
    --pairs data/processed/pan_pc11_pairs.csv \
    --text-col-a text_a --text-col-b text_b --label-col label \
    --shingle-size 3 \
    --output outputs/metrics_pan_pc11_k3_fixed.csv
```

Each run takes from about one to several minutes, depending on the computer.
