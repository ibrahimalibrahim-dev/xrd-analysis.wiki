## Introduction

X-Ray Diffraction (XRD) is a fundamental technique in crystallography, offering insights into material atomic structures by analyzing the interference patterns generated when X-rays interact with atoms [1]. Traditionally, scientists collect XRD data at synchrotron facilities like the one at Brookhaven National Lab.

Despite the relatively short duration of experiments, which typically last from seconds to minutes, waiting for experiment completion before checking results is inefficient and resource-intensive.

To address this, the aim is to develop a real-time fault detection system using supervised learning. However, this requires a labeled dataset. Since the XRD database under consideration is unlabeled, this study explores the feasibility of classifying it into distinct clusters using K-nearest neighbors (KNN) featurization. By applying unsupervised classification, the database can be effectively labeled by examining a single sample from each cluster.

## Methodology

To efficiently analyze large XRD databases, the methodology is divided into four main components: Navigation, Classification, Visualization, and Classification-Tool.

### Navigation:

Unlike smaller datasets that can be uploaded to online platforms for analysis, large databases (>60 GB) necessitate local execution for performance enhancement. Navigation through the dataset involves filtering files based on specific parameters like format and readability. The script sequentially retrieves paths, verifying their suitability by checking for file format (TIF or TIFF), readability, and meaningfulness. The filtered paths are then stored in a dataframe along with default parameters, ensuring accessibility for subsequent analysis. Here is a table summarizing elemental database parameter: 

| Parameter                 | Description                                                                                                         |
|---------------------------|---------------------------------------------------------------------------------------------------------------------|
| Size                      | The XRD database consists of over 3,000 TIF/TIFF signed files, totaling approximately 60 gigabytes.                 |
| File Format               | TIF or TIFF format files.                                                                                           |
| Image Size                | All images in the database are of size 2048x2048 pixels.                                                             |
| Image Range               | XRD images can range between minima values of -14,327 to 0 and maxima values of 133 to 30,000.                      |
| Environment               | Scripts are executed in a local environment due to the large size of the database and to enable core access.         |


### Classification

As the XRD database lacks labels and calibration, understanding its data distribution is crucial. Featurization algorithms (e.g., ORB, SURF, SIFT) are applied across the dataframe to identify similar XRD patterns and form classes. Image down-sampling is employed for feature extraction, with the option to specify the down-sampling magnitude. Key points and descriptors are extracted from images and stored in the dataframe. Notably, XRD images often have a wider intensity range than standard grayscale images, necessitating careful handling to avoid bias. Best matches between images are found using K-nearest neighbors (KNN) matcher, with thresholds for good matches normalized across images.



### Thread Optimization

Given the computational expense of comparing large databases, the script incorporates thread optimization to enhance performance. An expression generator initiates threads to compute similarities between images concurrently, ensuring deadlock-free execution. Race conditions are addressed to prevent data corruption, with paths inserted for verification. Thread pooling is not feasible due to the nature of thread management in this scenario.

### Visualization

Visualization is crucial for understanding the dataset. Heatmap plots aid in visual inspection, with options for uniform sampling to maintain data integrity. Mouse-click retrieval facilitates image comparison and analysis.

This methodology ensures efficient navigation, accurate classification, optimized thread usage, and insightful visualization of XRD datasets.

## Classification Tool

To address the limitations of existing labeling tools for XRD classification, a custom labeling script is developed. Current tools, both commercial and open-source, lack the necessary functionalities for XRD classification, necessitating the creation of a tailored solution.

The classification tool offers the following features through simple keyboard commands:

- **TIF/TIFF Support**: Enables handling of TIF/TIFF format files.
- **Two-View Navigation**: Facilitates navigation between labeled classes and unlabeled samples.
- **Display Options**: Provides both clipped and 8-bit wrapped display views.
- **Class Management**: Allows merging to and unmerging from selected classes, as well as creating, renaming, and deleting classes.
- **Image Calibration**: Supports image calibration for enhanced accuracy.

These modifications are dataframe-based, ensuring easy loading from file without actual data modification or displacement.

## Results

Upon running a dataframe containing XRD files, all sized 2048x2048, is compiled. Subsequently, the classification script is executed multiple times, incorporating different methods, multithreading variations, and down-sampling variations.

Tables present the time-computation and classification accuracy across the entire database, respectively. A distance threshold is utilized for optimal feature extraction.

Given limited resources for consulting with scientists, a random sample of the dataframe is drawn to assess algorithm effectiveness.

For time computation analysis, operations are conducted with thread variations ranging from 1 to 100 and three down-sampling phases.

Classification accuracy analysis involves manual pixel-clicking to display compared images, followed by binary-based measurement. Upon calibrating the dataframe, classification accuracy significantly improves.

## Discussion

The effectiveness of multithreading in reducing computation time, albeit with increasing resource demands, is highlighted. Executing the algorithms on a machine with ample resources yielded the quickest computation time while maintaining reasonable CPU consumption. However, beyond this threshold, the environment becomes unresponsive. SIFT, known for its computational complexity, exhibited the longest computation time, reflecting findings in literature. Downsampling, while aiding in quicker computation, had minimal impact overall, with caution required to prevent loss of valuable features.

The trade-off between downsampling and accuracy is illustrated, with downsampling striking a balance between mitigating bad pixels without significant loss of features. However, overall accuracies remained deficient, primarily due to false negatives. Calibrating the datasets significantly improved algorithm performance, as evidenced in the results.

### Computational Expenses and Inefficiencies

Executing the pipeline on a dataset proved computationally expensive and inefficient. Multithreading, while effective, required extensive computational resources and often led to unresponsiveness beyond a certain threshold. Moreover, processing large images containing bad pixels and complex patterns added to the computational burden. Manual pixel-clicking for classification also contributed to inefficiency, requiring substantial time and effort.

## Conclusion

This study investigates the feasibility of classifying an XRD database into distinct clusters. Despite achieving promising results post-calibration, the algorithm's impracticality due to computational expenses and inefficiencies poses significant challenges. Future research may explore alternative approaches and optimization strategies to address these limitations and improve classification accuracy. Additionally, subdivision of certain classes to enhance accuracy warrants further investigation.

---

<div style="display: flex; border: 2px solid green;">
  <div style="padding: 10px;">
    <h3><strong>Ibrahim Al-Ibrahim</strong>     <a href="https://www.linkedin.com/in/iaai/">
      <img src="https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat-square&logo=linkedin" alt="LinkedIn" style="width: 100px;">
    </a></h3>
    <p>Data Scientist at Outlier AI</p>
    <p>Graduate Researcher at Columbia University</p>
    <h6>March 17th, 2024</h6>

  </div>
  <div style="padding: 10px;">
    <img src="https://github.com/EngrIbrahimAdnan/xrd-analysis/assets/123921774/beaf6dd6-d0c1-4979-b3f0-d4fd5df7d6f6" alt="Sample Avatar" width="200" style="border-radius: 10%;">

  </div>
</div>