DeepNNCar offers several safety features that work in parallel to the inference pipeline.

***Lane Detection Algorithm***
Lane detection is a key feature of many advanced driving assistance systems. In general, the goal is to accurately detect white markings on a dark road.

The lane detection algorithm discussed for DeepNNCar is used to label an image with four possible decisions. The classifier decides if DeepNNCar should go straight, turn left, turn right, or stop if no track is found for a significant number of successive computations.

The lane detection performs the following operations sequentially on the 200x66 gray scaled image. Thus, each pixel can be represented by a value 0-255. The reason the image is gray-scaled is to improve the execution time of the following operations, Gaussian blur/white mask, Canny edge detection, Separation of regions of interest, and Hough lines transform. (an extensive explanation can be found at https://towardsdatascience.com/tutorial-build-a-lane-detector-679fd8953132)

<p align="center">
   <img src="https://github.com/scope-lab-vu/deep-nn-car/blob/master/images/LaneDetectionExample.PNG" align="center" width="500" height="300">
</p>


***2D path tracking***
For DeepNNCar, we present a low cost robust geometric path tracking algorithm in which a fog computer can reconstruct the path that DeepNNCar has taken in real time. Using this information, the fog computer can provide additional safety information if it has knowledge of the global environment, a scenario common in industrial uses of autonomous robots.

In order to update the position vector of DeepNNCar, the speed of the car must be calculated, which is accomplished using the IR Optocoupler speed sensor. After each revolution of the tire, the slot sensor is occluded which generates an interrupt. (code for this can be found at plot.py)

<p align="center">
   <img src="https://github.com/scope-lab-vu/deep-nn-car/blob/master/images/ClientFeedback.PNG" align="center" width="500" height="300">
</p>
