---
title: 'Performance Estimation'
date: 2023-06-22
permalink: /posts/2023/06/blog-post-1/
tags:
  - vision
---

Developing perception systems for autonomous driving has not been a trivial task. Besides of having been one of the central topics in the community, there are just so many scenarios in the streets to consider in order to secure the system's safety. And while sensor devices are getting better and cheaper, a system that robust against noise or corruption needs to be studied further. To locate objects and boundaries (lines, curves, etc.) in street or traffic scenes a typical approach is to build a system that transforms the input into something more practical to analyse. Object detection locates existing objects in a scene and assigns a category to each identified object, while semantic segmentation deals with a pixel-level classification, producing a mask of certain classes.

{% include figure.html src="/images/attack_a.png" alt="Adversarial attacks on a Cityscape street scene: original image and progressively perturbed variants" caption="Adversarial attacks on Cityscape data [1]" %}

During my bachelor study I was working with Andreas Bär in computer vision for autonomous driving. One of the crucial things to care for in AD is how the performance of a vision model, e.g., semantic segmentation, object detection, object tracking, depth estimation, etc., can be tracked or quantised or estimated. Semantic segmentation, for instance, assigns each pixel on a camera a class and generates the user or planner a segmentation mask. A group of pixels can be classified as pedestrian, others as cars and so on.

{% include figure.html src="/images/seg_a.png" alt="Semantic segmentation masks on Cityscape street scenes with per-class color coding" caption="Example of segmentation on Cityscape for scene understanding [3]" %}

{% include figure.html src="/images/seg_b.png" alt="Lesion segmentation on a chest X-ray from the MIMIC-CXR dataset" caption="Example of lesion segmentation on MIMIC-CXR data [4]" %}

Since real life data is most certainly noisy and there are scenarios in which the system could be injected with an adversarial feature (so called adversarial attacks), quantising and estimating the performance of the segmentation model, i.e., how good is the prediction quality in each given time?, would be a good start. In Andreas Bär's work [1], it extends the prediction head of segmentation model with a reconstruction head that reconstructs the input image. It works by training only to reconstruct the image given the representation of the input image that was only trained for segmentation and then to assume a correlation between the segmentation and the reconstruction since both share a representation module or encoder.

{% include figure.html src="/images/pp.png" alt="Diagram of the performance estimation framework: shared encoder feeding a segmentation head and an image reconstruction decoder" caption="The performance estimation framework by Bär et al [1]" %}

So a bad representation should mean a bad segmentation, formulated as a regression problem, and since we can compute the quality of the reconstructed image (e.g., PSNR, SSIM), we could estimate the segmentation performance. So the trained model is calibrated on the validation dataset, i.e., the PSNR and the Mean Intersection over Union (mIoU) to get the regression parameters and apply these parameters on unseen data in online mode. Basically, estimating the mIoU using the PSNR.

{% include figure.html src="/images/progression.png" alt="Two plots: mIoU over attack proportion (left) and PSNR over attack proportion (right) showing correlated degradation" caption="mIoU (left) correlates with PSNR (right) at any given attack proportion [1]" %}

{% include figure.html src="/images/calibration.png" alt="Scatter plots of PSNR versus mIoU on the validation set with fitted linear and non-linear calibration curves" caption="Linear and non-linear PSNR vs mIoU relationships on the validation set, used to fit the regression parameters [1]" %}

What about on object detection? The setup above works because the assumption holds, i.e., high correlation between the two predictions. I extended the framework to object detection model to estimate the Mean Average Precision (mAP) using the PSNR. We observed a low correlation between the two and sure enough the estimation was way off. So we take a step back focus on other things. So, mIoU(PSNR) works given the assumption. Naturally, it makes sense to try to improve on the correlation, because high correlation -> better estimate. Initially, the reconstruction module was initialised randomly. Here we initialised it using the weights of the segmentation head. We can control how much the transfer is so we can see a gradient. Further, we add the segmentation exposure to the reconstruction module by doing feature fusion on different prediction step. Also here we can control how much fusion is done. The work (CVPR Workshop 2023) shows that the estimate gets better the more exposure, either by parameter initialisation or feature fusion or both, the reconstruction module get, which again confirmed our hypothesis and aligned with our assumption.

{% include figure.html src="/images/pp_improved_1.png" alt="Two plots of estimation quality showing the effect of parameter initialisation (purple) and feature fusion (blue)" caption="Parameter initialisation (purple) and information or feature fusion (blue) on top of the estimation framework [2]" %}

Here is a demo of the framework running online:

<figure class="page__figure">
  <iframe width="560" height="315" src="https://www.youtube.com/embed/8wde_ACGk5U" title="Demo of reconstruction-based performance estimation running online" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>
  <figcaption>Live demo: original input (top left), reconstructed image (top right), segmentation output (middle left), and the estimated-performance monitor (middle right)</figcaption>
</figure>

<div class="page__references" markdown="1">
#### References

1. Bär, A., Klingner, M., Löhdefink, J., Hüger, F., Schlicht, P., & Fingscheidt, T. (2022). Performance Prediction for Semantic Segmentation by a Self-Supervised Image Reconstruction Decoder. *CVPR Workshops*, 4398–4407. doi:10.1109/CVPRW56347.2022.00486
2. Bär, A., Kusuma, D., & Fingscheidt, T. (2023). Improvements to Image Reconstruction-Based Performance Prediction for Semantic Segmentation in Highly Automated Driving. *CVPR Workshops (WAD)*, 219–229.
3. Cordts, M., et al. (2016). The Cityscapes Dataset for Semantic Urban Scene Understanding. *CVPR*, 3213–3223.
4. Choi, G., et al. (2025). Instruction-Guided Lesion Segmentation for Chest X-rays with Automatically Generated Large-Scale Dataset. arXiv:2511.15186.
</div> 