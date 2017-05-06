# These are improvements waiting to be developed!
This project was conceived from the beginning to serve as basis for further development of functions and improvements, buit one of top of the other. In this page are listed some of the possible next works, no special ordering used.

## Create an Intelligent Traffic Control Yocto layer
Currently, the project code has to be manually copied to the Intel Edison board with a previously installed and configured Yocto image. Creating a Yocto image will allow to create Yocto images will the application already installed and also to have version control capabilities.

## Identify Regions of Interest (ROI)
Defining which sections in the visual field belong to defined activity areas (for example, pedestrian sidewalks vs. car roads) will allow to improve resource management and time reductions. One of the possible solutions may use line detection for roads identifying.

## Object/shape Recognition
The implementation of an object or shape recognition algorithm will allow to differentiate detected objects and ignore some or focus on others. For example, cars vs. pedestrians, small animals vs. humans, etc.

## Automatic hardware detection
Automatically detecting the hardware used will allow to include GPIO configuration for several platforms, using the same base code. For example, current code can be used as it is either on MinnowBoard Max, Intel Edison and on Intel Galileo boards, if GPIOs are properly configured for each board.

## Multiple Node Synchronization
Establishing communication with other Intelligent traffic Control devices will allow to synchronize light changes along a road and transmit information, even for remote devices.