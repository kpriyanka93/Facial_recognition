# DeepFER 3,500-Image Dataset

A balanced, pre-split subset of the FER2013 facial-emotion dataset, built for
the DeepFER (MobileNetV2 fine-tuning) Colab notebook.

## Source

Built from a locally uploaded FER2013 archive (`archive__4_.zip`), which
contained the standard FER2013 layout:

```
train/<emotion>/*.jpg
test/<emotion>/*.jpg
```

All images across the original `train/` and `test/` folders were pooled per
emotion class, shuffled with a fixed random seed (`42`) for reproducibility,
then sampled down to exactly 500 images per class.

## Contents

```
DeepFER_3500_Dataset/
├── train/
│   ├── angry/       (350 images)
│   ├── disgust/     (350 images)
│   ├── fear/        (350 images)
│   ├── happy/        (350 images)
│   ├── neutral/     (350 images)
│   ├── sad/         (350 images)
│   └── surprise/    (350 images)
├── validation/
│   └── <same 7 classes, 75 images each>
└── test/
    └── <same 7 classes, 75 images each>
```

| Class     | Train | Validation | Test | Total |
|-----------|------:|-----------:|-----:|------:|
| angry     | 350   | 75         | 75   | 500   |
| disgust   | 350   | 75         | 75   | 500   |
| fear      | 350   | 75         | 75   | 500   |
| happy     | 350   | 75         | 75   | 500   |
| neutral   | 350   | 75         | 75   | 500   |
| sad       | 350   | 75         | 75   | 500   |
| surprise  | 350   | 75         | 75   | 500   |
| **Total** | **2,450** | **525** | **525** | **3,500** |

Split ratio: 70% train / 15% validation / 15% test, per class.

## Image format

- Original FER2013 grayscale face crops, saved as `.jpg`
- Not resized — the notebook resizes to 224x224 (MobileNetV2 input size)
  at load time via `image_dataset_from_directory`

## How to use with the DeepFER notebook

1. Upload `DeepFER_3500_Dataset.zip` to Google Drive (any folder).
2. In the notebook's **Section 5** cell, set:
   ```python
   ZIP_PATH = "/content/drive/MyDrive/<your-folder>/DeepFER_3500_Dataset.zip"
   ```
3. Run Section 5 — it unzips the archive and flattens it so `train/`,
   `validation/`, and `test/` sit directly under `DATASET_DIR`.
4. Continue running the notebook from Section 6 onward as normal.

The dataset is already split, so you do **not** need to re-run any
splitting/sampling logic — Section 5 only extracts.

## Regenerating with different parameters

To rebuild this dataset with a different `IMAGES_PER_CLASS`, split ratio,
or random seed, re-run the extraction against the original FER2013 archive
(`train/<emotion>/` + `test/<emotion>/` folders) with the same per-class
pooling + shuffle + slice approach described above.

## License / attribution

FER2013 was originally released for the 2013 Kaggle "Challenges in
Representation Learning: Facial Expression Recognition Challenge."
Check the original dataset's license/terms before using this subset outside
of coursework or personal experimentation.
