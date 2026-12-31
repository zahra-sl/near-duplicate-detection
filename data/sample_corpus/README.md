# `data/sample_corpus/`

Eleven short documents written for this project, used by the `compare` and
`corpus` commands and by the notebook.

| File | Content |
|---|---|
| `doc_01.txt` | Paragraph on renewable energy |
| `doc_02.txt` | `doc_01.txt` rewritten in different words |
| `doc_03.txt` | Exact copy of `doc_01.txt` |
| `doc_04.txt` | Paragraph on Mars exploration |
| `doc_05.txt` | `doc_04.txt` rewritten in different words |
| `doc_06.txt` | Paragraph on cooking pasta, unrelated to the others |
| `doc_07.txt` | Very short document (five words after stop word removal) |
| `doc_08.txt` | Emoji, accented letters and typographic punctuation |
| `doc_09.txt` | Empty document |
| `doc_10.txt` | Persian text |
| `doc_11.txt` | `doc_01.txt` with small edits |

## Expected result

```bash
python -m plagiarism_engine.cli corpus --data data/sample_corpus \
    --threshold 0.25 --output outputs/candidates.csv
```

| Pair | Exact Jaccard similarity |
|---|---:|
| `doc_01.txt`, `doc_03.txt` | 1.00 |
| `doc_01.txt`, `doc_11.txt` | 0.48 |
| `doc_03.txt`, `doc_11.txt` | 0.48 |

The rewritten documents (`doc_02.txt` and `doc_05.txt`) are not found. They
share almost no three-word sequences with the originals, and both methods only
compare words, not meaning.
