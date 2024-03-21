<div align="center">
  <img src="https://github.com/EngrIbrahimAdnan/xrd-analysis/assets/123921774/92a9bab8-b69a-427b-8579-09f2c6d5a053" alt="Image 5" width="50%">
</div>

---
## Introduction

X-Ray Diffraction (XRD) is a fundamental technique in crystallography, offering insights into material atomic structures by analyzing the interference patterns generated when X-rays interact with atoms. The following diagram demonstrates how the pattern is collected with a 2D detector:

<div align="center">
  <img src="https://github.com/EngrIbrahimAdnan/xrd-analysis/assets/123921774/fa8a9265-1ec9-4108-8739-dc813944817d" alt="Image 5" width="50%">
</div>

Traditionally, scientists collect XRD data at synchrotron facilities like the one at Brookhaven National Lab. Despite the relatively short duration of experiments, which typically last from seconds to minutes, waiting for experiment completion before checking results is inefficient and resource-intensive.

To address this, the aim is to develop a real-time fault detection system using supervised learning. However, this requires a labeled dataset. Since the XRD database under consideration is mostly unlabeled, this study explores the feasibility of classifying it into distinct clusters using K-nearest neighbors (KNN) featurization technique. In applying it, the database can be effectively labeled by examining a single sample from each cluster.

For an in-depth analysis, refer to [XRD-Model-Training](https://github.com/EngrIbrahimAdnan/xrd-analysis/wiki/XRD-Model-Training)


## Methodology

To efficiently analyze large XRD databases, the methodology is divided into four main components: Navigation, Algorithm, Visualization, and Classification-Tool.

### 1. Navigation:

Unlike smaller datasets that can be uploaded to online platforms for analysis, large databases (>40 GB) necessitate local execution for performance enhancement. Navigation through the dataset involves filtering files based on specific parameters like format and readability. The script sequentially retrieves paths, verifying their suitability by checking for file format (TIF or TIFF), readability, and meaningfulness. The filtered paths are then stored in a dataframe along with default parameters, ensuring accessibility for subsequent analysis. Here is a table summarizing elemental database parameter: 

<div align="center">

| Parameter                 | Description                                                                                                         |
|---------------------------|-------------------------------------------------------------------------------------------------------------|
| Size                      | The XRD database consists of over 3,000 TIF/TIFF signed files, totaling approximately 60 gigabytes.                 |
| File Format               | Signed integer TIF or TIFF format files.                                                                                           |
| Image Size                | All images in the database are of size 2048x2048 pixels.                                                             |
| Image Range               | XRD images can range between minima values of -14,327 to 0 and maxima values of 133 to 30,000.                      |
| Environment               | Scripts are executed in a local environment due to the large size of the database and to enable core access.         |

</div>

The following showcases what XRD patterns look like:

<div align="center">
  <img src="https://github.com/EngrIbrahimAdnan/xrd-analysis/assets/123921774/4d401500-651f-4922-b721-5a1e4cf669e7" alt="Image 5" width="80%">
</div>

However, unlike standard 8-bit grayscale images (i.e., ranging from 0 to 255), XRD images are signed integer images in this case, ranging between minima values of -14,327 to 0 and maxima values of 133 to 30,000 across the database, depending on the 2D-detector used. As this phenomenon has not been covered in literature, it would be careless to shift the range to zero, followed by blind 8-bit image normalization, given the presence of bad pixels. In fact, this is prone to introduce bias towards images without any bad pixels.


Consequently, algorithms may fail in computing images of such magnitude. For that reason, given the resolutions supersede 8-bit, it can be useful to wrap, as opposed to clip, values higher than 255 and below 0 around the 8-bit range. Although this may still introduce bias, at least algorithms can be used to extract meaningful features from as shown here

<div align="center">
  <img src="https://github.com/EngrIbrahimAdnan/xrd-analysis/assets/123921774/9a6edba4-1a78-4776-850e-93d430f0fdc0" alt="Image 5" width="50%">
</div>

The right images are capped at 255  where larger values are brought down to 255 and vice versa for values lower than 0. In contrast, the left images loop around the 8bit range (i.e., 0 to 255). Since capping the images would allude to information loss, the rest of this analysis uses 8bit wrap to contain all values just for the sake of understanding the database.

### 2. Algorithm

As the XRD database lacks sufficient labels and calibration, understanding its data distribution is crucial. Featurization algorithms (e.g., ORB, SURF, SIFT) are applied across the dataframe to identify similar XRD patterns and form classes. Image down-sampling is employed for feature extraction, with the option to specify the down-sampling magnitude. 

Key points and descriptors are extracted from images and stored in the dataframe. Best matches between images are found using K-nearest neighbors (KNN) matcher, with thresholds for good matches normalized across each combination of image pairs. Although other algorithms might be sufficient, this is only done to understand the database. 

This diagram summarizes how it works for the first image m:

<div align="center">
  <img src="https://github.com/EngrIbrahimAdnan/xrd-analysis/assets/123921774/d7dcfca8-d90a-4d5b-88d6-d396bbd23408" alt="Image 5" width="90%">
</div>

It should be noted that the same is done with Image i so that the similarity percentage mean is taken.

Given the computational expense of comparing large databases, the script incorporates thread optimization to enhance performance. An expression generator initiates threads to compute similarities between images concurrently, ensuring deadlock-free execution. Race conditions are addressed to prevent data corruption, with paths inserted for verification. Thread pooling is not feasible due to the nature of thread management in this scenario.

### 3. Visualization

Visualization is crucial for understanding the dataset. Heatmap plots aid in visual inspection, with options for uniform sampling to maintain data integrity. Mouse-click retrieval facilitates image comparison and analysis.

<div align="center">
  <img src="https://github.com/EngrIbrahimAdnan/xrd-analysis/assets/123921774/f23c96bf-5519-4d94-b197-d533e626b7fc" alt="Image 5" width="80%">
</div>

This methodology ensures efficient navigation, accurate classification, optimized thread usage, and insightful visualization of XRD datasets.

### 4. Classification Tool

To address the limitations of existing labeling tools for XRD classification, a custom labeling script is developed. Current tools, both commercial and open-source, lack the necessary functionalities for XRD classification, necessitating the creation of a tailored solution. 

[Dioptas](http://www.clemensprescher.com/programs/dioptas), which is an open-source XRD package, is useful for pattern detection, but not for labeling. While other tools such as ROCK MAKER by formulatrix and DigitalMicrograph by GATAN provide that, they are commercial. 

Current image labeling packages like [LabelImg](https://pypi.org/project/labelImg/) and [opencv’s annotation](https://docs.opencv.org/4.x/dc/d88/tutorial_traincascade.html) tool both lack in delivering the functionalities needed for XRD classification. Aside from the fact LabelImg not supporting TIF/TIFF format, the package deal with individual images as opposed to directories.

The classification tool offers the following features through simple keyboard commands:

- **TIF/TIFF Support**: Enables handling of TIF/TIFF format files.
- **Two-View Navigation**: Facilitates navigation between labeled classes and unlabeled samples.
- **Display Options**: Provides both clipped and 8-bit wrapped display views.
- **Class Management**: Allows merging to and unmerging from selected classes, as well as creating, renaming, and deleting classes.
- **Image Calibration**: Supports image calibration for enhanced accuracy.

These modifications are dataframe-based, ensuring easy loading from file without actual data modification or displacement. The concept is as follows:

<div align="center">
  <img src="https://github.com/EngrIbrahimAdnan/xrd-analysis/assets/123921774/8375ea4f-4517-4199-aade-e9e4999fdd1f" alt="Image 5" width="80%">
</div>

The program looks something like this: 
<div align="center">
  <img src="https://github.com/EngrIbrahimAdnan/xrd-analysis/assets/123921774/bffe1436-590c-447a-903d-2e9339dcdfae" alt="Image 5" width="80%">
</div>

The command prompt also displays the history of commands in addition to other functionalities.

## Results

By running a setup script, 3,018 XRD files are stored in the dataframe. All images are of size of 2048x2048. With the dataframe compiled, the analysis is executed a total of 36 times with various configurations:

- 3 methods
- 4 multithreading variations
- 3 down-sampling variations

The compilation includes time-computation and classification accuracy across the entire database. The distance threshold is specified to be 0.85 for accurate "good matches" for XRD.

Since consulting with scientists is a limited resource, the dataframe is randomly sampled to draw conclusions on whether the algorithm is meaningful. The dataframe is sampled to have an index for each 50.3 indices, resulting in a dataframe of 1200 samples out of 9,108,324 samples. The samples are equally distributed across α, β, and γ dataframes, each with 20 unique indices. This ensures each dataframe contains 20 indices compared against itself, maintaining roughly an equal number of classes in each dataframe for a weighted comparison.
The classes are summarized into the following four: “spotty”, “Rings”, “Diffused”, and “Blank”:

<div align="center">
  <img src="https://github.com/EngrIbrahimAdnan/xrd-analysis/assets/123921774/f0dcd1c1-1407-4b88-a7ec-c4406475097b" alt="Image 1" width="60%">
  <img src="https://github.com/EngrIbrahimAdnan/xrd-analysis/assets/123921774/cf1223cf-8214-489c-9ee0-2112bf52db26" alt="Image 2" width="60%">
  <img src="https://github.com/EngrIbrahimAdnan/xrd-analysis/assets/123921774/8c7c5775-7bba-4999-b64a-12204cf8e24d" alt="Image 3" width="60%">
  <img src="https://github.com/EngrIbrahimAdnan/xrd-analysis/assets/123921774/c19483f8-dc6f-46fa-9bdf-a0eafb2b1ccf" alt="Image 4" width="60%">
</div>


For time computation analysis, the analysis ranged from 1 to 100 threads, with images downsampled in three phases: no downsample, downsampled by 5, and downsampled by 10.

Regarding classification accuracy, all classes the database is classified into are displayed. Each pixel is clicked on manually to display the images compared. The measurement is binary-based, where 1 is given for each true positive or true negative, and 0 is given for each false positive and false negative. 

Upon calibrating the same 60 indices dataframe used, the same process is repeated, resulting in significant changes in classification accuracy.

- Multithreading effectiveness increases as thread count rises, with 50 threads yielding the quickest computation time on a machine with 16GB RAM and Intel Core i7-10750H CPU.
- ORB and SURF methods yielded similar values, while SIFT took the longest due to its computational complexity.
- Down sampling aided in quicker computation time, but its impact was minimal overall, and caution is advised as it affects algorithm accuracy.
- Calibration of datasets significantly improved accuracy across classes, with enhancements ranging from 26.36% to 36.91% for the first three classes.
- Disparities in accuracy are hypothesized to be a result of false detection due to grayscale overlap.

The following are tables of computation time, Algorithm efficiency, and the effects of manual calibration vs without, across all configurations:
<div align="center">
  <img src="https://github.com/EngrIbrahimAdnan/xrd-analysis/assets/123921774/9b6741e3-39c1-4213-ba80-c4a219f8c820" alt="Image 4" width="80%">
  <img src="https://github.com/EngrIbrahimAdnan/xrd-analysis/assets/123921774/8afa4ad1-2745-4f1d-b6d1-6230a540a598" alt="Image 4" width="80%">
  <img src="https://github.com/EngrIbrahimAdnan/xrd-analysis/assets/123921774/6ea6f4a6-3d58-4cb7-8264-137591953d10" alt="Image 4" width="80%">
</div>


## Conclusion

In conclusion, the analysis of XRD data exposes the challenges inherent in processing large datasets efficiently. The extensive computation times, despite employing multithreading techniques, indicate the need for optimization in algorithmic approaches. Additionally, the observed inaccuracies in classification point towards potential limitations in feature extraction and pattern recognition algorithms. 

Furthermore, the discussion surrounding the impact of down-sampling on computation time and accuracy highlights the delicate balance required in preprocessing steps. While downsampling can expedite processing, it may lead to information loss and consequently affect classification performance. Upon investigating the results of it being applied towards the uncalibrated and calibrated versions of the data, the discussion concluded the results post the calibration to be more accurate.

Another limitation is using threading to achieve parallelism. A better choice would be to use processes to achieve core dedication. As for classes, a better choice would be to subdivide certain classes to be more accurate, such as a class for diffused patterns that have white spots on.

These insights underscore the importance of a nuanced understanding of the dataset and algorithmic methodologies. By acknowledging the trade-offs between computation time, accuracy, and resource utilization, researchers can develop more robust analytical frameworks. Moving forward, efforts should focus on refining algorithms and optimizing computational workflows to facilitate more efficient and reliable analysis of XRD data.
