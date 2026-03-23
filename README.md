# Pixel-Shift JDSR

Official repository for our work on pixel-shift-controlled multi-frame joint demosaicing and super-resolution (JDSR) for industrial imaging.

## Status

This repository is currently under preparation.  
Code, pretrained models, and evaluation scripts will be released upon acceptance of the paper.

## Overview

This repository hosts our work on pixel-shift-controlled multi-frame joint demosaicing and super-resolution (JDSR) for industrial imaging. Unlike conventional single-image and multi-frame methods that are often limited by insufficient sampling or inaccurate alignment, our method introduces a controllable sub-pixel shift acquisition mechanism to convert inter-frame alignment from a difficult posterior estimation problem into an explicit physical prior.

Based on this acquisition strategy, we develop an end-to-end multi-frame network in the RAW domain to jointly perform demosaicing and super-resolution. In addition, a frequency-structure refinement block is incorporated to enhance high-frequency details while suppressing color artifacts and structural distortions. Experiments on public benchmarks and real-world industrial datasets show that the proposed method consistently outperforms existing cascade and joint reconstruction pipelines.

This hardware-software co-design framework provides a controllable and robust solution for improving imaging quality in industrial inspection applications.

## Planned Contents

- Training code
- Inference code
- Pretrained models
- Evaluation scripts
- Usage instructions

## Notes

Datasets are not included in this repository at this stage.  
More details will be provided in the final release.

## Keywords

Joint demosaicing and super-resolution, pixel-shift-controlled acquisition, multi-frame reconstruction, hardware-software co-design
