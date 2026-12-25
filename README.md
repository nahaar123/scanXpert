# scanXpert

Chest X-ray diagnosis classification on the public Open-I dataset, using the classification task from
[MedViLL](https://github.com/SuperSupermoon/MedViLL), a vision-language research project.

**Input:** an X-ray image and its radiology report. **Output:** finding labels.

## Run it
1. Open `medvill_colab.ipynb` in [Google Colab](https://colab.research.google.com).
2. Choose **Runtime > Change runtime type > GPU**.
3. Run the cells in order. The notebook downloads the code and data itself.

## What the notebook does
- Clones MedViLL at a fixed commit and installs current libraries (no Conda)
- Downloads the preprocessed Open-I images from the link in MedViLL's README
- Rewrites the image paths in the dataset files
- Patches MedViLL's script for current PyTorch and single-GPU use
- Trains for 3 epochs and shows validation AUC and F1

## Results
One run of 3 epochs with `--lr 3e-5 --weight_classes 0`, scored on the validation split:

| Micro AUC | Macro AUC | Micro F1 | Macro F1 |
|---|---|---|---|
| 0.945 | 0.833 | 0.734 | 0.218 |

The script's default settings (learning rate 1e-4, rare-label weighting) gave a macro AUC of 0.54.
The low macro F1 shows that many rarer labels are still missed. A text-only TF-IDF and logistic
regression model on the same split scored higher (macro AUC 0.96), so these results do not show that
the image adds anything.

## Read the results carefully
- The model reads the report as well as the image, and the labels describe what reports say. Scores are
  **not** a measure of diagnosis from the image alone.
- By default it starts from ImageNet ResNet-50 and BERT, not MedViLL's pre-trained weights.
- Rare labels may show no score because the validation set has no examples.
- This is a research exercise and must not be used for medical decisions.

## Why it no longer pre-trains
MedViLL pre-training needs MIMIC-CXR, which requires credentialed access through PhysioNet. The earlier
notebook stopped there with a missing-file error.

## Credits and license
MedViLL and the datasets are third-party and keep their own terms. The files here are under the
[MIT License](LICENSE).
