# Actinic Keratosis Segmentation in Clinical Photographs

Comparing convolutional and hybrid CNN-Transformer networks for segmenting actinic keratosis, a pre-cancerous skin lesion, first on lesion crops and then on full-resolution clinical photographs.

Diploma thesis, Department of Computer Science & Engineering, University of Ioannina (2026).

**Main finding:** the model with the best score on crops is not the most dependable on full photographs. nnU-Net ranks first on crops and in the densest scan, but its Dice falls from 0.634 to 0.42 when the scan becomes sparse. TransUNet stays between 0.59 and 0.632.

## Results

Dice and IoU on lesion crops, and Dice on full photographs at three sliding-window strides (512 × 512 window):

| Model | Params | Crop Dice | Crop IoU | Full scan, stride 256 | Full scan, stride 128 | Full scan, stride 64 |
|---|---:|---:|---:|---:|---:|---:|
| nnU-Net | 31.2 M | **0.7066** | **0.5463** | 0.42 | **0.62** | **0.634** |
| TransUNet | 105.3 M | 0.6767 | 0.5114 | **0.59** | 0.61 | 0.632 |
| UCTransNet | 65.5 M | 0.6657 | 0.4989 | 0.47 | 0.51 | 0.523 |
| HmsU-Net | 14.1 M | 0.6621 | 0.4949 | 0.50 | 0.61 | 0.626 |

- **Sparse scanning favors global context.** At stride 256 the windows overlap by only 50%, so lesions are often cut at window edges. TransUNet handles this best.
- **Dense scanning closes the gap.** At stride 64 (87.5% overlap), nnU-Net, TransUNet and HmsU-Net are within 0.01 Dice of each other, at a much higher inference cost.
- **HmsU-Net is the efficient option.** It comes within 0.01 Dice of the best model at stride 64 with 14.1 M parameters.

The thesis also covers encoder-only and decoder-only TransUNet, and eight UCTransNet ablations.

## Full-scan inference

Full photographs (4096 × 6016 pixels) do not fit in GPU memory, so each one is scanned with overlapping windows and stitched back together:

```mermaid
flowchart LR
    A[Full photograph] --> B[Reflect padding]
    B --> C[Sliding window<br/>512 x 512]
    C --> D[Model + TTA<br/>original, H-flip, V-flip]
    D --> E[Gaussian-weighted<br/>blending]
    E --> F[Threshold]
    F --> G[Lesion mask]
```

Gaussian weights (σ = window size / 4) give window centers more influence than edges, which suppresses seams between neighboring windows.

## Training setup

| | nnU-Net | HmsU-Net | TransUNet | UCTransNet |
|---|---|---|---|---|
| Batch size | 4 | 4 | 2 | 2 |
| Optimizer | AdamW | AdamW | AdamW | AdamW |
| Initial learning rate | 1e-3 | 1e-4 | 1e-4 | 1e-3 |
| Scheduler | ReduceLROnPlateau | Cosine annealing | Cosine annealing | Cosine annealing + restarts |
| Loss | 0.5 Dice + 0.5 CE | 0.7 Dice + 0.3 BCE | 0.5 Dice + 0.5 CE | 0.5 Dice + 0.5 BCE |

All models were trained for up to 100 epochs in PyTorch on an RTX 3060 Ti, with early stopping (30 epochs) and the best checkpoint chosen by validation Dice.

## Data

The dataset contains 569 annotated clinical photographs from 115 patients of the University General Hospital of Ioannina, from which 16,891 patches were extracted. Use of the archival material was approved by the hospital's Human Investigation Committee (IRB).

**The photographs are patient data and are not distributed with this repository.** No images, masks or patient metadata are included.

## Repository status

This repository currently documents the study: its method, training setup and results. The source code is not included yet.

## Limitations

- All data come from a single hospital, so performance on other cameras, clinics and skin types is untested.
- Lesion borders are inherently ambiguous, and the reference masks reflect the consensus of two physicians.
- This is academic research. The models are not medical devices and must not be used for diagnosis.

## Citation

```bibtex
@mastersthesis{dimitriadis2026actinic,
  author = {Dimitriadis, Georgios},
  title  = {Optimization of Deep Learning Models for Dermatological Image Analysis},
  school = {University of Ioannina, Department of Computer Science and Engineering},
  type   = {Diploma thesis},
  year   = {2026}
}
```

## Acknowledgements

Supervised by Prof. Aristidis Likas, with guidance from Prof. Panagiota Spyridonos and support from Panagiotis Derekas.

This work builds on [nnU-Net](https://www.nature.com/articles/s41592-020-01008-z), [TransUNet](https://arxiv.org/abs/2102.04306), [UCTransNet](https://arxiv.org/abs/2109.04335) and [HmsU-Net](https://doi.org/10.1016/j.compbiomed.2024.108013), and on earlier work on [actinic keratosis segmentation in clinical photography](https://doi.org/10.3390/cancers15194861) by Derekas et al.
