# Where are the building boundaries?

[Kamal Mohamed](https://orcid.org/0009-0001-2673-0250) · Computer vision · PyTorch

[Segmentation notebook](building-footprints.ipynb) · [Validation comparison](candidate_selection_validation.csv) · [Per-tile results](final_per_tile.csv) · [Pooled results](final_pooled.csv)

Six U-Net experiments compare encoders, attention, loss functions and local contrast enhancement (CLAHE). Training and validation used 120 and 24 distinct source tiles respectively. The CLAHE configuration led validation at 0.7357 IoU. Validation determined the 0.80 decision threshold.

| Evaluation on Vienna tiles 9–16 | Result |
| --- | ---: |
| Pooled building IoU | 0.7214 |
| F1 / Dice | 0.8382 |
| Precision | 0.8180 |
| Recall | 0.8594 |
| Boundary IoU at 3 pixels | 0.1468 |

[Overlapping patches with Hann weighting](stitching_comparison.csv) improved IoU from 0.7114 to 0.7214. Individual tiles ranged from 0.6444 to 0.7489. The gap between area and boundary scores matters for applications that require precise building outlines.

**Limits.** The final split has no shared source tiles. Vienna imagery had been used during earlier development. These scores characterize eight tiles, not generalization to a completely new city. One run per configuration leaves uncertainty around small differences. Repeat across seeds and new cities before drawing stronger conclusions.


The saved tile statistics reproduce the pooled IoU and F1. The raw masks were not re-evaluated.

## Run locally

Use a fresh Python 3.11 environment and install dependencies with `python -m pip install -r requirements.txt`. Install matching [PyTorch and torchvision](https://pytorch.org/get-started/locally/) builds. A CUDA GPU is recommended. Review the setup cells, which can install packages.

**Imagery** uses Maggiori et al., [Inria Aerial Image Labeling](https://project.inria.fr/aerialimagelabeling/). Obtain the labeled training split from Inria under its terms. Place matching TIFF files under `data_inria/train/images/` and `data_inria/train/gt/`. Allow space for extracted images, patches and checkpoints. Pretrained encoders require weights on disk or network access.

Start `jupyter lab` in this directory and run the notebook in order. Set `P2_RUN_MODE=smoke` before launching for a pipeline check. The default is `full`. Tables summarize the original experiments. The cleaned notebook omits stored outputs and was syntax-checked without retraining.
