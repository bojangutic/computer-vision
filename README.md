# Computer Vision — exercises

Exercise handbook and notebooks for the Computer Vision course, 4th year of Software Engineering,
Singidunum University, 2026/27. Author: Bojan Gutić.

- **[Computer Vision Handbook.pdf](Computer%20Vision%20Handbook.pdf)** — the handbook: 12 sessions, review questions
  and four appendices (Python and NumPy basics, cheat sheet, glossary, troubleshooting).
- **[notebooks/](notebooks)** — one Colab notebook per session. The guided code is already written; the cells
  for the *Try it* boxes and the exercises are empty, for you to fill in.

## How to start a session

1. Click **Open in Colab** for the session below.
2. *File → Save a copy in Drive*, so your work is saved.
3. From Session 6 on, choose *Runtime → Change runtime type → T4 GPU*.
4. Run the cells from the top, following the handbook.

## Sessions

**Part I — Classical computer vision**

| # | Session | Colab | Notebook |
|---|---|---|---|
| 1 | Images as arrays | [Open in Colab](https://colab.research.google.com/github/bojangutic/computer-vision/blob/main/notebooks/s01-images-as-arrays.ipynb) | [s01-images-as-arrays.ipynb](notebooks/s01-images-as-arrays.ipynb) |
| 2 | Geometry, channels and masks | [Open in Colab](https://colab.research.google.com/github/bojangutic/computer-vision/blob/main/notebooks/s02-geometry-and-masks.ipynb) | [s02-geometry-and-masks.ipynb](notebooks/s02-geometry-and-masks.ipynb) |
| 3 | Thresholding and morphology | [Open in Colab](https://colab.research.google.com/github/bojangutic/computer-vision/blob/main/notebooks/s03-thresholding-and-morphology.ipynb) | [s03-thresholding-and-morphology.ipynb](notebooks/s03-thresholding-and-morphology.ipynb) |
| 4 | Filtering and edges | [Open in Colab](https://colab.research.google.com/github/bojangutic/computer-vision/blob/main/notebooks/s04-filtering-and-edges.ipynb) | [s04-filtering-and-edges.ipynb](notebooks/s04-filtering-and-edges.ipynb) |
| 5 | Contours and a document scanner | [Open in Colab](https://colab.research.google.com/github/bojangutic/computer-vision/blob/main/notebooks/s05-contours-and-scanner.ipynb) | [s05-contours-and-scanner.ipynb](notebooks/s05-contours-and-scanner.ipynb) |

**Part II — Deep learning with TensorFlow**

| # | Session | Colab | Notebook |
|---|---|---|---|
| 6 | TensorFlow and neural networks | [Open in Colab](https://colab.research.google.com/github/bojangutic/computer-vision/blob/main/notebooks/s06-tensorflow-and-mlp.ipynb) | [s06-tensorflow-and-mlp.ipynb](notebooks/s06-tensorflow-and-mlp.ipynb) |
| 7 | Convolutional networks | [Open in Colab](https://colab.research.google.com/github/bojangutic/computer-vision/blob/main/notebooks/s07-cnns.ipynb) | [s07-cnns.ipynb](notebooks/s07-cnns.ipynb) |
| 8 | Data pipelines and augmentation | [Open in Colab](https://colab.research.google.com/github/bojangutic/computer-vision/blob/main/notebooks/s08-data-pipelines.ipynb) | [s08-data-pipelines.ipynb](notebooks/s08-data-pipelines.ipynb) |
| 9 | Transfer learning | [Open in Colab](https://colab.research.google.com/github/bojangutic/computer-vision/blob/main/notebooks/s09-transfer-learning.ipynb) | [s09-transfer-learning.ipynb](notebooks/s09-transfer-learning.ipynb) |
| 10 | Imbalanced and multi-label data | [Open in Colab](https://colab.research.google.com/github/bojangutic/computer-vision/blob/main/notebooks/s10-imbalance-and-multilabel.ipynb) | [s10-imbalance-and-multilabel.ipynb](notebooks/s10-imbalance-and-multilabel.ipynb) |
| 11 | Object detection | [Open in Colab](https://colab.research.google.com/github/bojangutic/computer-vision/blob/main/notebooks/s11-object-detection.ipynb) | [s11-object-detection.ipynb](notebooks/s11-object-detection.ipynb) |
| 12 | Segmentation and the final project | [Open in Colab](https://colab.research.google.com/github/bojangutic/computer-vision/blob/main/notebooks/s12-segmentation-and-project.ipynb) | [s12-segmentation-and-project.ipynb](notebooks/s12-segmentation-and-project.ipynb) |

## Working on your own computer

In class we use Colab, but the notebooks also run locally without changes. You need Python 3.11 or 3.12 and about
2 GB of disk space. Download this repository (*Code → Download ZIP*, or `git clone`), open a terminal in its folder, then:

Windows (PowerShell):

```powershell
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter lab
```

macOS and Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

Open the session's notebook from the `notebooks` folder (or use VS Code with the Python and Jupyter extensions and
pick the `.venv` kernel). The first run needs internet: images, the flower photos (about 220 MB) and pretrained
weights are downloaded once. Everything runs on a CPU; training in Sessions 7–10 just takes a few minutes. TensorFlow
uses an NVIDIA GPU only on Linux or WSL2, with `pip install "tensorflow[and-cuda]"`. See the introduction of the
handbook for details.

Photos from the TensorFlow flowers dataset are licensed under CC BY 2.0; the credits for every photo shown are at
the end of the handbook.
