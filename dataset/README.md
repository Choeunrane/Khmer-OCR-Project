# Dataset: Khmer Handwritten Text Lines

This folder documents the data used for **line-level Khmer handwritten text recognition (OCR)**: given an image of one handwritten text line, predict its transcription.

Two datasets are used:

| Dataset | Role | Content | Lines |
|---|---|---|---|
| **`khmer_hw_ocr_v1.0_gold`** (class dataset) | Main dataset: fine-tuning, validation, final test | Handwritten **text lines** cropped from annotated pages | 2,017 |
| **`khmer_ocr_full`** (extra data) | Optional pre-training only | Handwritten **words / short phrases** and printed text, merged from three public sources | 11,491 |

---

## 1. Gold dataset: `khmer_hw_ocr_v1.0_gold`

Built by the class: every student photographed 15 pages of their own handwriting, each page was annotated independently by two students in Label Studio following an annotation guideline, and the instructors reviewed the lines where the two annotations disagreed. Text-line images were then cropped from the pages and released with a fixed train / validation / test split.

### Folder layout

```
khmer_hw_ocr_v1.0_gold/
├── stats.json            dataset summary statistics released with the data
├── train/   metadata.csv + line images (.png)
├── val/     metadata.csv + line images (.png)
└── test/    metadata.csv + line images (.png)
```

Images and `metadata.csv` are in the same folder, so an image path is `<split>/<file_name>`.

### Columns of `metadata.csv`

| Column | Description |
|---|---|
| `file_name` | Image file, `{page_id}_{line number}.png` (e.g. `P-22VWA7_01.png`) |
| `text` | Final transcription of the line (Unicode) |
| `script` | Script tag: `khmer`, `latin`, `mixed` (Khmer + Latin) or `other` |
| `legibility` | `clear` or `partly unclear` |
| `page_id` | Source page (e.g. `P-22VWA7`) |
| `writer_id` | Writer (e.g. `W046`) |

### Splits

| Split | Lines | Writers | khmer | mixed | latin | other |
|---|---|---|---|---|---|---|
| train | 1,606 | 36 | 1,565 | 34 | 4 | 3 |
| val | 194 | 6 | 193 | 0 | 0 | 1 |
| test | 217 | n/a | 215 | 2 | 0 | 0 |

- No writer appears in both train and val (checked).
- The test set must be used **only for final evaluation**: do not train or tune on it.
- The test set has **no Latin-only lines** and only 2 mixed lines, so results for those scripts cannot be measured reliably.

### Statistics (train split)

| Property | Value |
|---|---|
| Legibility | clear 1,374 (85.6%), partly unclear 232 (14.4%) |
| Script | khmer 97.4%, mixed 2.1%, latin 0.25%, other 0.19% |
| Label length (NFC characters) | mean 32.8, std 17.3, min 3, median 34, max 97 |
| Image height (px) | min 39, median 87, max 298 |
| Image width (px) | min 70, median 623, max 1,713 |
| Aspect ratio (W/H) | min 0.79, median 6.49, max 17.01 |
| Width after resizing to height 128 | mean 824, median 831, max 2,177 |
| Empty labels | 0 in train and val |
| Unique characters (NFC) | 156 in train; every val character also occurs in train |

Example rows:

| file_name | text | script | legibility | writer_id |
|---|---|---|---|---|
| P-22VWA7_01.png | សកម្មភាពពាណិជ្ជកម្មយ៉ាងមមាញឹក | khmer | partly unclear | W046 |
| P-2XR9AX_08.png | គ្នានេះដែរ បើក្រឡេកទៅមើលស្នាដៃរឿងទុំ | khmer | clear | W047 |

### Known issues

- **Label noise:** the labels still contain some errors, and 14% of training lines are tagged `partly unclear`. This limits the lowest error rate any model can reach.
- **Small and unbalanced:** 36 training writers, and almost all lines are pure Khmer.
- **Subscripts that look identical** (ដ vs ត) may be used inconsistently in the labels. The extra dataset below is normalised to the ត form, the gold labels are not changed.
- **Long lines:** the longest label has 97 characters. A CTC model needs at least as many output steps as the label length plus repeated adjacent characters (97 for that line).

### Text normalisation used in this project

All labels are normalised to Unicode **NFC** before encoding and before scoring (predictions and references alike). The character vocabulary is built from the **training labels only**: 156 characters + `<BLANK>` (index 0) + `<UNK>` (index 1) = 158 classes (`vocab.json`).

---

## 2. Extra data: `khmer_ocr_full` (pre-training only)

Additional handwritten and printed Khmer text for transfer learning, rebuilt from three public datasets. It consists mostly of **short crops** (single words or phrases), so it differs from the long line images of the gold dataset.

### Folder layout

```
khmer_ocr_full/
├── train.csv   validation.csv   test.csv      columns: file_name, text, source, raw_text
└── images/
    ├── train/  validation/  test/             .png (RGB)
```

- `file_name`: image path relative to `khmer_ocr_full/`
- `text`: cleaned label (use this one)
- `source`: `laysopanha`, `soyvitou` or `printed`
- `raw_text`: original label before cleaning

CSV files are UTF-8 with BOM (Excel shows Khmer correctly). Images were re-saved as RGB PNG and are not resized.

### Sources and sizes

| Source | Content | train | validation | test | total |
|---|---|---|---|---|---|
| `laysopanha` | Handwritten words/phrases from school homework and exams ([LaySopanha/Khmer-Handwritten-Dataset](https://github.com/LaySopanha/Khmer-Handwritten-Dataset)) | 3,101 | 411 | 403 | 3,915 |
| `soyvitou` | Handwritten words/short phrases ([SoyVitou/khmer-handwritten-dataset-4.2k](https://huggingface.co/datasets/SoyVitou/khmer-handwritten-dataset-4.2k)) | 4,202 | 0 | 0 | 4,202 |
| `printed` | Printed Khmer text, Hanuman font, train only ([Kimang18/khmer-hanuman-small-images](https://huggingface.co/datasets/Kimang18/khmer-hanuman-small-images)) | 3,374 | 0 | 0 | 3,374 |
| **Total** | | **10,677** | **411** | **403** | **11,491** |

Notes on how it was built:

- **LaySopanha** has no official split. The page id is the file name up to the last `_`. Pages are shuffled with seed 42 and assigned to test until it holds about 10% of the crops, then to validation for the next 10%. Pages larger than 10% of the data stay in train. The same page never appears in two splits.
- **SoyVitou** was loaded as one split of 4,202 lines, so its upstream train/validation/test split is **not** preserved: all lines are in `train`.
- **Printed** lines are a random sample (seed 42) of the source's train split and appear in `train` only.
- Labels that are empty or longer than 80 characters after cleaning are dropped.
- When the training notebook loads the data it drops rows with a missing or empty label, so 11,490 of the 11,491 lines were used.
- 0.37% of the characters in the extra labels are not in the gold-train vocabulary and are mapped to `<UNK>`.

### Label cleaning (`text` column)

1. Unicode NFC normalisation
2. Subscript ដ (`្ដ`) replaced by subscript ត (`្ត`), because they look identical and the sources use both for the same words
3. Curly quotes and guillemets replaced by `"` and `'`; en/em dashes by `-`; `…` by `...`
4. Zero-width characters removed
5. Repeated whitespace collapsed

### Important: the extra validation/test splits are not held-out

In the reported experiments, pre-training used **all three** CSVs (train, validation and test) of this extra dataset. These splits were therefore seen during training and must not be used as evaluation data. Evaluation was done only on the gold validation and test sets. To evaluate on the word datasets, pre-train on `train.csv` only and rebuild SoyVitou with its original split.

---

## 3. How the data is used in this project

| Purpose | Data |
|---|---|
| Pre-training (stage 1) | `khmer_ocr_full`, all splits (11,490 lines) |
| Fine-tuning (stage 2) | Gold `train` (1,606 lines) + 400 randomly replayed lines from the extra data |
| Checkpoint selection | Gold `val` (194 lines) |
| Final evaluation | Gold `test` (217 lines), scored once |

Preprocessing of every image: convert to grayscale, resize to height 128 keeping the aspect ratio (Lanczos), scale pixels to [-1, 1]. Training batches are padded on the right with white (1.0).

## 4. Loading the data

```python
import pandas as pd

GOLD = "khmer_hw_ocr_v1.0_gold"
train = pd.read_csv(f"{GOLD}/train/metadata.csv", encoding="utf-8")
print(len(train), train["script"].value_counts().to_dict())
img_path = f"{GOLD}/train/{train.loc[0, 'file_name']}"

EXTRA = "khmer_ocr_full"
extra = pd.read_csv(f"{EXTRA}/train.csv", encoding="utf-8-sig")
print(extra["source"].value_counts().to_dict())
img_path = f"{EXTRA}/{extra.loc[0, 'file_name']}"
```

## 5. Sources and licenses

- **Gold dataset:** created by the class and released by the course instructors. Follow the course rules for sharing it.
- **Extra data:** derived from the three public datasets linked above. Check each source's license and terms before redistributing the images or labels. This README does not grant any rights to the data.

