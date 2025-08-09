# Controlling turtlesim using ROS2 on Ubuntu inside VirtualBox

---

## Overview

This project demonstrates how to install ROS2 (Humble) on Ubuntu 22.04 running inside VirtualBox, then launch the popular `turtlesim` package and control the turtle using ROS2 commands and Python programming.


<img width="1247" height="721" alt="Screenshot 2025-08-03 064825" src="https://github.com/user-attachments/assets/17984961-664f-46e6-97de-caf6b666cd89" />


---



## Requirements

- Ubuntu 22.04 ISO image  
- VirtualBox installed  
- Internet connection for installing ROS2  

---

## Steps

### 1. Install Ubuntu inside VirtualBox

- Create a new virtual machine with at least 4 GB RAM and 2 CPU cores.  
- Mount the Ubuntu 22.04 ISO image.  
- Install Ubuntu normally.

### 2. Install ROS2 Humble

Open a terminal and run the following commands:

```bash
sudo apt update && sudo apt upgrade -y
sudo apt install curl gnupg lsb-release -y
sudo mkdir -p /etc/apt/keyrings
curl -sSL https://raw.githubusercontent.com/ros/rosdistro/master/ros.key | sudo tee /etc/apt/keyrings/ros-archive-keyring.gpg > /dev/null
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/ros-archive-keyring.gpg] http://packages.ros.org/ros2/ubuntu $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/ros2.list > /dev/null
sudo apt update
sudo apt install ros-humble-desktop -y
echo "source /opt/ros/humble/setup.bash" >> ~/.bashrc
source ~/.bashrc
sudo apt install python3-colcon-common-extensions -y
```

### 3. Run turtlesim

```bash
ros2 run turtlesim turtlesim_node
```

In another terminal window:

```bash
ros2 run turtlesim turtle_teleop_key
```

Use arrow keys to control the turtle.

### 4. Send manual control commands

```bash
ros2 topic pub /turtle1/cmd_vel geometry_msgs/msg/Twist "{linear: {x: 1.0}, angular: {z: 1.0}}"
```

### 5. Create an automated control package

- Create workspace and package:

```bash
mkdir -p ~/ros2_ws/src
cd ~/ros2_ws/src
ros2 pkg create --build-type ament_python turtle_controller --dependencies rclpy geometry_msgs
```

- Write `turtle_controller.py`:

```python
import rclpy
from rclpy.node import Node
from geometry_msgs.msg import Twist

class TurtleController(Node):
    def __init__(self):
        super().__init__('turtle_controller')
        self.publisher_ = self.create_publisher(Twist, '/turtle1/cmd_vel', 10)
        self.timer = self.create_timer(1.0, self.move_callback)

    def move_callback(self):
        msg = Twist()
        msg.linear.x = 2.0
        msg.angular.z = 1.0
        self.publisher_.publish(msg)
        self.get_logger().info(f"Moving turtle: linear={msg.linear.x}, angular={msg.angular.z}")

def main(args=None):
    rclpy.init(args=args)
    node = TurtleController()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

- Update `setup.py`:

```python
entry_points={
    'console_scripts': [
        'turtle_controller = turtle_controller.turtle_controller:main',
    ],
},
```

- Build and run the package:

```bash
cd ~/ros2_ws
colcon build
source install/setup.bash
ros2 run turtle_controller turtle_controller
```

---

## 6. Project structure

```
ros2_ws/
├── src/
│   └── turtle_controller/
│       ├── turtle_controller/
│       │   └── turtle_controller.py
│       ├── setup.py
│       └── package.xml
```

---

## 7. Notes

- Remember to source the setup file after each build.  
- You can extend the code to add smarter turtle controls later.

---

