# Ibr-app
This repo contains all files that concern diffraction classification package Ibr-app, both unsupervised and supervised. Initially named “Ibr-app”, the package will be renamed later to suit its purpose better.
## Objective
Suppose you are at a synchrotron facility, be it at the National Synchrotron Light Source in Brookhaven, New York or elsewhere, and you are interested in knowing what the diffraction pattern of material sample you have looks like. 
Suppose that it also takes a couple of days for the synchrotron facility to fully capture the diffraction with its 2D detector. 

Given that certain factors can negatively impact the results you’re looking for (such as the shutter of the x-ray being closed, parameters not tuned correctly etc.) without your knowledge, is there any way one can be notified if something has horribly gone wrong, without having to wait until it finishes days later? This is where Ibr-app comes in.

Ibr-app is a diffraction classification package that utilizes computer-vision algorithms to detect whether the image being captured at the synchrotron facility resembles a diffraction pattern or not. From a database containing over 45 gigabytes of images, the package archives our objective by being trained on such a database with both unsupervised and supervised learning approaches.

By applying this package at synchrotron facilities, you would notified if the experiment is not going accordingly for you to stop the process without having to waste days waiting. 

## Unsupervised learning
The usefulness of applying unsupervised learning on diffraction patterns can be summarized in two points:
- Categorizing diffraction patterns into classes
- Ease in labelling classes

Suppose you have a database containing over 3,000 diffraction files, all of which are unlabeled (i.e., you don’t know which diffraction type it has). Although each diffraction can be individually labelled into the type of diffraction it is by visual inspection, it will be incredibly time consuming. For that reason, by classifying the patterns into categories based on similarity, you would end up with a limited number of classes. 

As a result, to label your entire database, you can easily do so by only labeling those diffraction classes. Moreover, based on these labeled classes, you can easily train models knowing what to look for and what to avoid.

Examples of diffraction patterns should look like:

<p align="center">
<img src="https://github.com/EngrIbrahimAdnan/Ibr-app/assets/123921774/d917d28d-9060-4bd7-ad16-46ea5e90dccd" width="324" height="324">
  <img src="https://github.com/EngrIbrahimAdnan/Ibr-app/assets/123921774/9decf3f3-058a-49af-bc86-fcd91f2c6c74" width="324" height="324">
  <img src="https://github.com/EngrIbrahimAdnan/Ibr-app/assets/123921774/aba92024-383c-435b-8408-46b384c41a89" width="324" height="324">
  <img src="https://github.com/EngrIbrahimAdnan/Ibr-app/assets/123921774/f991cbbe-cde5-423b-b10b-f7e4a696e3aa" width="324" height="324">
  <img src="https://github.com/EngrIbrahimAdnan/Ibr-app/assets/123921774/28fe3d09-960c-4000-90eb-6e29b72b6329" width="324" height="324">
</p>

An example of what we might the unsupervised algorithm to group together are the following two pairs:
<p align="center">
  <img src="https://github.com/EngrIbrahimAdnan/Ibr-app/assets/123921774/b857e98f-d472-4a36-831e-e4c01b0bfd4e" width="324" height="324">
  <img src="https://github.com/EngrIbrahimAdnan/Ibr-app/assets/123921774/3083c4a3-c840-44cb-a3f7-378d0413b6d0" width="324" height="324">
</p>

<p align="center">
  <img src="https://github.com/EngrIbrahimAdnan/Ibr-app/assets/123921774/b857e98f-d472-4a36-831e-e4c01b0bfd4e" width="324" height="324">
  <img src="https://github.com/EngrIbrahimAdnan/Ibr-app/assets/123921774/7375c5b5-a542-4697-9c27-157d45f90946" width="324" height="324">
</p>

An example of what we might the unsupervised algorithm to to avoid grouping together are the following two pairs:

<p align="center">
  <img src="https://github.com/EngrIbrahimAdnan/Ibr-app/assets/123921774/b857e98f-d472-4a36-831e-e4c01b0bfd4e" width="324" height="324">
  <img src="https://github.com/EngrIbrahimAdnan/Ibr-app/assets/123921774/57613016-ca6f-43b3-9063-9c0da1e430bd" width="324" height="324">
</p>

<p align="center">
  <img src="https://github.com/EngrIbrahimAdnan/Ibr-app/assets/123921774/b857e98f-d472-4a36-831e-e4c01b0bfd4e" width="324" height="324">
  <img src="https://github.com/EngrIbrahimAdnan/Ibr-app/assets/123921774/65e9c43c-13f7-4a10-a626-bb807477a6c0" width="324" height="324">
</p>

By clustering the results produced by the unsupervised learning algorithm applied on our unlabeled data, we are able to calculate k-means of each cluster to determine whether each cluster of data points is justified.

## Current issues/Suggestions (not ranked in priority):

- optimize label script to include function block with update functions that are repeatedly called across script
- Look into making releases for our files (i.e., with dates to know recent files from old ones)
- sample arrays across 3019 for plotting purposes
- Consider plotting with heatmaps
-	Implement cnn and consider auto encoder
- run k means
- Andrew's suggestion ~ Difference of gaussian
- Effective technique to optimize brute force script to reduce the computation time (not multithreading related)
- Possible calibration with mean for images

---

<div style="display: flex; border: 2px solid green;">
  <div style="padding: 10px;">
    <p><strong>Ibrahim Al-Ibrahim</strong>     <a href="https://www.linkedin.com/in/iaai/">
      <img src="https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat-square&logo=linkedin" alt="LinkedIn" style="width: 100px;">
    </a></p>
    <p>Data Scientist at Outlier AI</p>
    <p>Graduate Researcher at Columbia University</p>
    <h6>March 17th, 2024</h6>

  </div>
  <div style="padding: 10px;">
    <img src="https://github.com/EngrIbrahimAdnan/xrd-analysis/assets/123921774/beaf6dd6-d0c1-4979-b3f0-d4fd5df7d6f6" alt="Sample Avatar" width="200" style="border-radius: 10%;">

  </div>
</div>