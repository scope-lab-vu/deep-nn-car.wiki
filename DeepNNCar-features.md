DeepNNCar offers several safety features that work in parallel to the inference pipeline.

# Lane Detection Algorithm
Lane detection is a key feature of many advanced driving assistance systems. In general, the goal is to accurately detect white markings on a dark road.

The lane detection algorithm discussed for DeepNNCar is used to label an image with four possible decisions. The classifier decides if DeepNNCar should go straight, turn left, turn right, or stop if no track is found for a significant number of successive computations.

The lane detection performs the following operations sequentially on the 200x66 gray scaled image. Thus, each pixel can be represented by a value 0-255. The reason the image is gray-scaled is to improve the execution time of the following operations, Gaussian blur/white mask, Canny edge detection, Separation of regions of interest, and Hough lines transform. (an extensive explanation can be found at https://towardsdatascience.com/tutorial-build-a-lane-detector-679fd8953132)

<p align="center">
   <img src="https://github.com/scope-lab-vu/deep-nn-car/blob/master/images/LaneDetectionExample.PNG" align="center" width="500" height="300">
</p>

# 2D path tracking
For DeepNNCar, we present a low cost robust geometric path tracking algorithm in which a fog computer can reconstruct the path that DeepNNCar has taken in real time. Using this information, the fog computer can provide additional safety information if it has knowledge of the global environment, a scenario common in industrial uses of autonomous robots.

In order to update the position vector of DeepNNCar, the speed of the car must be calculated, which is accomplished using the IR Optocoupler speed sensor. After each revolution of the tire, the slot sensor is occluded which generates an interrupt. (code for this can be found at [plotTool.py](https://github.com/scope-lab-vu/deep-nn-car/blob/master/DataCollection/Client/plotTool.py))

<p align="center">
   <img src="https://github.com/scope-lab-vu/deep-nn-car/blob/master/images/ClientFeedback.PNG" align="center" width="400" height="300">
</p>

# Image Quality Analysis

In a world of uncertainty, a variety of situations can be imagined where the performance of an e2e learning system might fail. For a CNN evaluating real-time images outdoors, that can include the occlusion of the camera due to the accumulation of condensation or dust, poor lighting conditions, or shakiness when capturing images. In such a situation, we would desire that the system responds in a way to eliminate the possibility of failure and to then retrain the CNN with the image that resulted in the failure. For DeepNNCar we present a simple computer vision approach to detect whether or not an image may result in malfunction of the CNN predictor by quantifying the blurriness of an image and then offer a solution to accommodate for the error. The different steps involved are:

***1) Grayscale/gaussian blur***

Like the lane detection algorithm the captured 200x66 image is grayscaled to improve the execution time of the following transformations and a Gaussian filter is used to reduce the noise of the image. If the lane detection algorithm is also running in parallel, the execution time can be optimized by performing this transformation once before feeding the image to the two separate algorithms.

***2) Variance of the laplacian***

 Using the variance of the laplacian, the quality of an image can be quantified. To compute the laplacian, the laplacian kernel is convolved across the image. This filter essentially computes the 2nd derivative of the pixel intensities and is a faster computation that Sobel operator often used in edge detection. The variance of the result is then calculated. A high variance indicates an in-focus image where a low variance indicates an out-of-focus image. Intuitively, a  high variance means there were some edges and some non-edges, which would be indicative of an in-focus image while a low variance likely indicates only non-edges which would be indicative of an out-of-focus image.

<p align="center">
   <img src="https://github.com/scope-lab-vu/deep-nn-car/blob/master/images/blurexample.PNG" align="center" width="500" height="200">
</p>

The figure shows the inverse relationship between the variance of the Laplacian and the accuracy of the CNN predictor is shown. The original image (left) had an error of 0.19 degrees, the image blurred with a 5x5 Gaussian filter (middle) had an error of 3.13 degrees, and the image blurred with a 7x7 filter (right) had an error of 5.54 degrees.

***Thresholding and decision-making***

In order to gain useful information from this technique, we systematically blurred sample images to find a threshold to determine if an image was in focus or not. If an image's variance of laplacian falls below this threshold and the lane detection classifier and CNN disagree, then the steering value is not updated and the speed of DeepNNCar is reduced due to an uncertainty of the predictor's decision.

<p align="center">
   <img src="https://github.com/scope-lab-vu/deep-nn-car/blob/master/images/BlurAnalysis.jpg" align="center" width="500" height="300">
</p>

A validation data set was used to analyze the relationship between steering predictor error and the variance of the laplacian. The plot shows all images whose error values exceeded 1.5 degrees and the corresponding variance of laplacian value. A variance of laplacian threshold of 155 was found to contain 90 percent of the erroneous predictions that exceeded an error of 1.5 degrees.







