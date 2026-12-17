# Data audit and split design

The COCO annotation file contained 1,154 image records and 707 unique filenames. Those 707 names matched the training directory. Several records can refer to the same file; nearby observations can also look almost identical even when filenames differ.

## Exploratory time groups

Sort by capture timestamp. Start a new group when the gap between consecutive images exceeds the selected threshold. This is a chain of nearby observations, not a fixed-width calendar window.

| Maximum gap | Groups | Largest group |
| --- | ---: | ---: |
| 6 hours | 679 | 2 images |
| 12 hours | 653 | 3 images |
| 24 hours | 571 | 5 images |

| Candidate ratio | Train | Validation | Shared groups |
| --- | ---: | ---: | ---: |
| 80/20 | 559 | 148 | 0 |
| 85/15 | 600 | 107 | 0 |
| 90/10 | 640 | 67 | 0 |

All three candidates used the **24-hour grouping rule** and included each of the 707 unique training filenames exactly once. The Kaggle competition test images were not included in these exploratory manifests.

## Final team evaluation

The final split used observation days as groups, rather than the exploratory 24-hour gap rule. The notebook checked for overlap in observation days, filenames, and exact image-pixel hashes. Exact hashes do not detect merely similar frames.

The individual model selected on validation reached **0.6994 Dice** there at threshold **0.55**. On the separate internal test split, its pooled foreground metrics were **0.7066 Dice** and **0.5464 IoU**.
