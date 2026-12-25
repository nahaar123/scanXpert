# scanXpert

A Google Colab notebook that sets up [MedViLL](https://github.com/SuperSupermoon/MedViLL), a
vision-language model for chest X-ray images and reports, and starts its training script.

## Contents
| File | Purpose |
|---|---|
| `medvill_colab.ipynb` | Clones MedViLL, installs dependencies, unpacks data archives and runs `main.py` |

## Running it
1. Open the notebook in [Google Colab](https://colab.research.google.com) and choose a GPU runtime.
2. Get the data archives it expects (`openi.tar.gz`, `data_RAD.tar.gz`) and place them in `/content/MedViLL`.
3. Run the cells in order.

## Current status
The last saved run **did not finish**. `main.py` stopped with `FileNotFoundError` because MedViLL's
configuration points to a MIMIC-CXR training file
(`.../mimic-cxr-jpg/v1/dataset_frontal_train.csv`) that is not present in Colab. To continue, obtain the
dataset (MIMIC-CXR requires credentialed access through PhysioNet) and point the configuration at your copy.

Note that `!source activate medvill` does not carry over between notebook cells, so later cells use the
default Colab Python rather than the Conda environment.

## Credits and license
MedViLL is a third-party project and is not included in this repository; its own terms apply to it and to
the datasets. The files in this repository are under the [MIT License](LICENSE).
