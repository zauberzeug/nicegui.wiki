# Introduction

In this example, we'll create an application that uses ROS2 to subscribe to two image topics and NiceGUI to display the images in a graphical user interface. We'll also include a "Switch image" button to toggle between the two images.

The source code of this example can be found here: [ROS2 image display](https://github.com/JensOgorek/image_displaying_example)

# Prerequisites

Before getting started, make sure you have the following installed:

- ROS2: [ROS2 Humble Installation Guide](https://docs.ros.org/en/humble/Installation.html)
- Python 3.8 or higher
- NiceGUI: Install NiceGUI using `pip install nicegui`

# Code Explanation

The example consists of two nodes. The sender node is a modified version of the ROS2 publishers example. For this example, we will focus on the nicegui_image_receiver.

## Importing Libraries

```python
import rclpy
from rclpy.node import Node
from sensor_msgs.msg import Image
from cv_bridge import CvBridge
import cv2

from nicegui import app, globals, run, ui
import threading
from pathlib import Path
from rclpy.executors import ExternalShutdownException
import base64
```
We import the necessary libraries, including ROS2, OpenCV for image processing, NiceGUI for the user interface, and other required modules.

## Creating a Class 
```Python
class ImageReceiverNode(Node):
    def __init__(self) -> None:
        super().__init__('image_receiver_node')
        # Create two subscriptions for the two images
        self.subscription1 = self.create_subscription(Image, 'sender/im1', self.image_callback1, 10)
        self.subscription2 = self.create_subscription(Image, 'sender/im2', self.image_callback2, 10)
        # Adding CV bridge for image processing
        self.cv_bridge = CvBridge()
        # Control variable to switch between the two images
        self.show_img1 = True
```
We create a ROS2 node called ImageReceiverNode that subscribes to two image topics, 'sender/im1' and 'sender/im2', and includes a control variable to switch between them.

## NiceGUI elements
```Python
        # Add NiceGUI elements
        with globals.index_client:
            # Create a row with a width of 40%
            with ui.row().style('width: 40%;'):
                # Create an empty interactive_image element
                self.sub_image = ui.interactive_image()
                # Create a button to switch between the images, it calls the switch_image function
                ui.button("Switch image", on_click=lambda: self.switch_image())
```
We use NiceGUI to create a graphical user interface. The interface includes an empty image display (interactive_image) and a "Switch image" button that calls the switch_image function.

