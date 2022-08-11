# Introduction
In the following, the description and guidelines for the application are presented. In the Unified Modeling Language(UML) just the main methods are listed to keep the diagram readable and clean.

## Unified Modeling Language

This Application runs on two processes. The first processor is used for graphical user interface and image processing. The second process is used for server connection.

![ApplicationUML](https://github.com/SiamMiri/RoboCup-SSLVision/blob/main/Images/ApplicationUML.png)

[UML Guideline](https://www.ibm.com/docs/en/rational-soft-arch/9.5?topic=diagrams-relationships-in-class)

## Instruction
* **1:** Pick an HSV color range by clicking on provided button to make it clear for applications with color ranges required. This Color range file is also available as a `.json` file in `src/Config`. Picking the HSV Color range can be done on the image as well as on video. Depending on the light condition in the room this might take time to set the color. Here is a GUI sample. 

![ColorPicker](https://github.com/SiamMiri/RoboCup-SSLVision/blob/main/Images/ColorPicker.png)

* **2:** To have access to the server the project `server_robot_client` should be added to the same folder that the current application is cloned.

* **3:** After setting the color range the application can start processing both video and imported images. To save the images that have been captured from the camera, the corresponding checkbox should be checked and also the number of the frame that is need to be saved. If the frame data needs to be sent to the server check the available checkbox in this regard.

## Image Processing

In order for the application to work properly, the image size should be kept to the default which is `1080*720`, however, the application might be responsible for other resolutions, e.q higher resolution 4k. The reason was that to find the angle of the robots the minimum length between circles on top of the robots is needed, which makes the application sensitive to image pixel size. All the circles are found by using contours and masking images based on the HSV color range which is defined in the previous step. In the following, some images are provided to show how the application work.

![Screenshot_2022-07-20_at_09.45.52](uploads/1aba7df7dd6c370a6fab2e5bd72e9c2e/Screenshot_2022-07-20_at_09.45.52.png)

![Screenshot_2022-07-20_at_09.46.24](uploads/702836fb7c3de3acc97d0455f2888115/Screenshot_2022-07-20_at_09.46.24.png)

After finding the robot angle it can be rotated. Then by using a predefined list the robot's Id can be found.

## Application Optimization

To increase the application performance, Cython has been used. Cython can help to run the for loop up to 15-20 times faster in our application. Some information on how Cython is developed and integrated with python.

[Cython](https://cython.org/)

The Cython code is available in `src/CythonCode`. To make Cython function the python file `make_cython.py` needs to be run. In this code, we build `cython_me.pyx` and by running `make_cython.py` it exports a `cython_me.c` file which is the bridge code to `C` functions/variable. If there is a need for building more Cython functions the same method can be used. All the information about the Cython variable is available on the provided link.

## Further reading

[Presentation](https://inf-git.fh-rosenheim.de/ing/labore/rechneranwendungen/robosoccer/software/server_robot_vision/-/blob/main/Presentation.pdf)