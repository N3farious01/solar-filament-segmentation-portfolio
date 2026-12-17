# Solar Filament Segmentation

**Samsung Innovation Campus AI Course · In partnership with Misk · JARVIS (Group 9)**

We built a segmentation model that identifies thin solar filaments in full-disk H-alpha images. This portfolio showcases my work on data quality and split design, alongside the team's results.

![Two held-out examples showing the original solar image, ground-truth mask, predicted mask, and prediction overlay](assets/held-out-predictions.png)

**Team result:** 70.66% Dice · 54.64% IoU · 105 internal held-out images

The displayed examples are from the team presentation. Their per-image scores are distinct from the overall result above. Image source: MAGFiLO v1.0 (GONG H-alpha observations), [Solar Filament Segmentation Challenge 2026](https://www.kaggle.com/competitions/filament-segmentation-2026), ESAIR Lab and collaborators, CC BY-NC 4.0. The figure adds the team's model outputs and overlays to the source images.

## My contribution

- Audited 1,154 COCO image records against 707 unique training filenames.
- Flagged nearly identical frames taken seconds apart under different filenames, a potential source of overlap between training and evaluation.
- Compared 6-, 12-, and 24-hour grouping rules and checked three candidate train/validation splits built from the 24-hour groups.

[See the data audit and split checks](docs/data-audit.md).

## Team model

A Residual U-Net trained from scratch at 512 × 512. The final split grouped images by observation day: **489 training**, **113 validation**, and **105 internal test**. Checkpoint selection and the **0.55** threshold were based on validation; the results above are not Kaggle leaderboard scores.

[View the team's Streamlit app code and model repository](https://github.com/RubaaAlghamdi/solar-filament-segmentation).

## Course credential

<a href="https://www.credential.net/df9c77a8-ba97-4ba8-99f0-b2a739fd75c0"><img src="assets/sic-badge.png" width="148" alt="Samsung Innovation Campus AI Course Graduate badge — Saudi Arabia, 2026"></a>

**Abdulaziz Alsalmah** · Samsung Innovation Campus Artificial Intelligence Course  
Course completion: **December 5, 2026**

[View completion certificate](assets/sic-certificate.jpg) · [Verify digital badge on Accredible](https://www.credential.net/df9c77a8-ba97-4ba8-99f0-b2a739fd75c0)
