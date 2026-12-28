# **Developed based on Python API**
&ensp;&ensp;Elephant provides Python API to remotely control the robot. We use TCP protocol to communicate between the client and the robot, so before using our API, you need to follow the documentation and operate the following.

**Attention: To control the three finger and force control gripper versions, you need to use the 630 v1.2.25.07.30 system and the v1.2.8 end firmware to use the v1.2 force control and v1.1 three finger versions properly. Machines manufactured after September 15, 2025 can support the functions of controlling three fingers and force control**
## **1 Environment setup**
### 1.1 Install Python


* **Python official download address: https://www.python.org/downloads/**
* **It is recommended to install version 3.7 and above**
* **Click the `Downloads` option to start downloading Python, click `Add Python 3.10 to PATH`, click `Install Now` to start installing Python**

<img src="../../resources/7-ApplicationBasePython/pythondownload1.jpg" style="zoom: 33%;" />

<img src="../../resources/7-ApplicationBasePython/pythondownload2.jpg" style="zoom: 50%;" />

<img src="../../resources/7-ApplicationBasePython/pythondownload3.jpg" style="zoom: 50%;" />



* **The prompt "Setup was successful" appears, indicating that the installation is complete**

<img src="../../resources/7-ApplicationBasePython/pythondownload4.jpg" style="zoom: 50%;" />




### 1.2 pymycobot installation
* pymycobot installation. Open a console terminal (shortcut key Win+R, enter cmd to enter the terminal), enter the following command and press the Enter key on the keyboard to install:

```python
pip install pymycobot --upgrade
```

<img src="../../resources/7-ApplicationBasePython/pymycobot安装.jpg" style="zoom: 67%;" />


## 2 **Enable TCP server function**


### **2.1 Log in to RoboFlow operating system**

&ensp;&ensp;After the robot is powered on, use VNC Viewer to enter the Raspberry Pi and log in to the RoboFlow operating system.
<div align=center><img src="../../resources/2-serialproduct/myCobot Pro 600/Chinese/p0.png"></div>

### **2.2 Start the robot**
&ensp;&ensp;Enter the configuration center and click the Start Robot button
<div align=center><img src="../../resources/2-serialproduct/myCobot Pro 600/Chinese/p1.png"></div>
<br>
<div align=center><img src="../../resources/2-serialproduct/myCobot Pro 600/Chinese/p2.png"></div>
<br>
<div align=center><img src="../../resources/2-serialproduct/myCobot Pro 600/Chinese/p3.png"></div>

### **2.3 Check whether the TCP server is open**
&ensp;&ensp;Return to the main menu, click Write Program, and then click the blank program. After entering the program editing interface, click the Configuration button, click the Network/Serial Port option, and check whether the TCP server is turned on. Normally, **TCP server is the default If it is turned on**, if it is not turned on, it needs to be turned on manually.

<div align=center><img src="../../resources/2-serialproduct/myCobot Pro 600/Chinese/p4.png"></div>
<br>
<div align=center><img src="../../resources/2-serialproduct/myCobot Pro 600/Chinese/p5.png"></div>
<br>
<div align=center><img src="../../resources/2-serialproduct/myCobot Pro 600/Chinese/p6.png"></div>
<br>
<div align=center><img src="../../resources/2-serialproduct/myCobot Pro 600/Chinese/p7.png"></div>

## 3 **Python API interface description**
### 3.1 ElephantRobot class instantiation
```
"Import ElephantRobot class from pymycobot library"
from pymycobot import ElephantRobot

"Connect to robot server"
elephant_client = ElephantRobot("192.168.137.182", 5001)

"Start TCP communication"
elephant_client.start_client()
```
**Using the Python API, you must first instance the ElephantRobot class before calling the functional functions of mycobot pro630**
- **Required parameters**:
&ensp;&ensp; **Parameter 1**: Actual IP address of the robot
&ensp;&ensp; **Parameter 2**: Robot port (**API function port is fixed at 5001**)
### 3.2 Function introduction
**def start_client()**:
- **Function**: Open TCP connection (**If you want to use Python API to control the robot, you must call this API**)
- **Parameters**: None
  
**def stop_client()**:
- **Function**: Close TCP connection
- **Parameters**: None

**def get_ip()**:
- **Function**: Get the IP address and port of the currently connected robot
- **Parameters**: None

**def set_ip(host, port)**:
- **Function**: Set the robot IP address and port
- **Parameters**: Robot IP address (string type), port

**def send_command(command)**:
- **Function**: Send instructions to the server
- **Parameter**: instruction (string type)

**def string_to_coords(data)**:
- **Function**: Convert string type data to list type data
- **Parameter**: String type data

**def string_to_double(data)**:
- **Function**: Convert string type data to double precision floating point data
- **Parameter**: String type data

**def string_to_int(data)**:
- **Function**: Convert string type data to integer type data
- **Parameter**: String type data
  
**def invalid_coords()**:
- **Function**: Return an invalid Cartesian coordinate to the server
- **Parameters**: None

**def get_angles()**:
- **Function**: Request the current joint angle information from the server
- **Parameters**: None

**def get_angle(joint)**:
- **Function**: Get the angle of the specified joint
- **Parameters**: Specify the joint [0 represents j1, 1 represents j2, 2 represents j3, 3 represents j4, 4 represents j5, 5 represents j6]

**def get_coords()**:
- **Function**: Request the current Cartesian pose information from the server
- **Parameters**: None

**def get_coord(axis)**:
- **Function**: Get the coordinate value of the specified axis
- **Parameters**: Cartesian position of the robot [0 represents x, 1 represents y, 2 represents z, 3 represents rx, 4 represents ry, 5 represents rz]

**def get_tool_coords()**:
- **Function**: Get the current coordinates in the tool coordinate system
- **Parameters**: None

**def set_tool_reference(tool_reference)**:
- **Function**: Set the tool coordinate system
- **Parameters**: Tool coordinate system (list type)

**def write_tool_coords(tool_coords, speed)**:
- **Function**: Send coordinates in the tool coordinate system to move the robot arm to the specified point
- **Parameters**: Pose in the tool coordinate system (list type), robot arm movement speed: [0-6000]
  
**def get_speed()**:
- **Function**: Request the robot movement rate from the server
- **Parameters**: None

**def _power_on()**:
- **Function**: Power on the robot
- **Parameters**: None

**def _power_off()**:
- **Function**: Power off the robot
- **Parameters**: None

**def is_power_on()**:
- **Function**: Check whether the robot is powered on
- **Parameters**: None

**def check_running()**:
- **FEATURE**: Check if the bot is running
- **Parameters**: None

**def state_check()**:
- **Function**: Get robot status
- **Parameters**: None

**def get_robot_state()**:
- **Function**: Get the current robot status
- **Parameters**: None

**def is_collision_detected()**:
- **Function**: Check whether a collision is detected
- **Parameters**: None

**def recover_robot()**:
- **Function**: Recover after a collision or other error is detected
- **Parameters**: None

**def read_next_error(data)**:
- **FEATURE**: Robot error detection
- **Parameters**: None

**def clear_all_errors()**:
- **Function**: Clear all robot error information
- **Parameters**: None
  
**def write_coords(coords,speed)**:
- **Function**: Send the overall coordinates and attitude to move the robot arm head from the original point to the designated point
- **Parameters**: Robot Cartesian pose (list type), robot arm movement speed: [0-6000]

**def write_coord(axis, value, speed)**:
- **Function**: Send a single coordinate value to the robot arm for movement
- **Parameters**: Cartesian position of the robot [0 represents x, 1 represents y, 2 represents z, 3 represents rx, 4 represents ry, 5 represents rz], the coordinate value to be reached, the speed of the robot arm movement: [ 0-6000]

**def write_angles(angles,speed)**:
- **Function**: Send all angles to all joints of the robotic arm
- **Parameters**: joint angle (list type), speed of robot arm movement: [0-5999]
  
**def write_angle(joint, value, speed)**:
- **Function**: Send the specified single joint motion to the specified angle
- **Parameters**: Specify the joint [0 represents j1, 1 represents j2, 2 represents j3, 3 represents j4, 4 represents j5, 5 represents j6], joint angle, and the speed of the robot arm movement: [0-5999]

**def set_speed(percentage)**:
- **FEATURE**: Set speed
- **Parameter**: target speed

**def send_feed_override(override)**:
- **Function**: Set the feed rate override
- **Parameters**: Feed rate override [0-100]

**def set_upside_down(up_down)**:
- **Function**: Set the robot upside-down mode
- **Parameters**: True to enable, False to disable

**def set_carte_torque_limit(axis_str, value)**:
- **Function**: Set the torque limit of the robot
- **Parameters**: x/y/z/rx /ry/rz, torque
  
**def set_payload(payload)**:
- **FEATURE**: Set the robot's payload
- **Parameter**: Range 0.0 ~ 2.0

**def get_payload()**:
- **Function**: Get the robot payload
- **Parameters**: None

**def start_robot()**:
- **Function**: Turn on the robot enable
- **Parameters**: None

**def _state_off()**:
- **Function**: Disable Enable
- **Parameters**: None

**def enable_manual_brake_control(enable=True)**:
- **Function**: Enable or disable manual brake control
- **Parameters**: `enable` (optional): True to enable, False to disable, default is True

**def release_joint_brake(joint, release=True)**:
- **Function**: Release or lock the brake of the specified joint
- **Parameters**: Specify the joint [0 represents j1, 1 represents j2, 2 represents j3, 3 represents j4, 4 represents j5, 5 represents j6], True to release, False to lock

**def task_stop()**:
- **Function**: Task Pause
- **Parameters**: None

**def jog_angle(joint_str, direction, speed)**:
- **Function**: Control the robot to continuously move at a specified angle
- **Parameter**: The joint of the robot arm [J1/J2/J3/J4/J5/J6], mainly controls the direction of movement of the robot arm [-1=negative direction, 0=stop, 1=positive direction], robot speed of movement

**def jog_coord(axis_str, direction, speed)**:
- **Function**: Control the robot to continuously move in the specified coordinate axis direction
- **Parameter**: Cartesian direction [x/y/z/rx/ry/rz], mainly controls the direction of movement of the robot arm [-1=negative direction, 0=stop, 1=positive direction], robot speed of movement

**def set_free_move_mode(on=True)**:
- **Function**: Enable or disable free move mode
- **Parameters**: `on` (optional): True to enable, False to disable, default is True
  
**def get_digital_in(pin_number)**:
- **Function**: Get input pin signal
- **Parameter**:Pin number [0 ~ 5 corresponds to the base electrical interface OUT 1 ~ 6; 16 ~ 17 corresponds to the end of the robot electrical interface OUT 1 ~ 2]

**def get_digital_out(pin_number)**:
- **Function**: Get output pin signal
- **Parameter**: Pin number [0 ~ 5 corresponds to the base electrical interface OUT 1 ~ 6; 16 ~ 17 corresponds to the end of the robot electrical interface OUT 1 ~ 2]

**def set_digital_out(pin_number, pin_signal)**:
- **Function**: Set output pin signal
- **Parameters**: Pin number [0 ~ 5 corresponds to the base electrical interface OUT 1 ~ 6; 16 ~ 17 corresponds to the end of the robot electrical interface OUT 1 ~ 2], pin status [0=low level, 1=high level]

**def get_analog_in(pin_number)**:
- **Function**: Get the analog input pin value
- **Parameters**: Pin number [0-63]

**def get_analog_out(pin_number)**:
- **Function**: Get the analog output pin value
- **Parameters**: Pin number [0-63]

**def set_analog_out(pin_number, pin_value)**:
- **Function**: Set the analog output pin value
- **Parameters**: Pin number [0-63], pin value
  
**def get_acceleration()**:
- **Function**: Get the acceleration of the robot
- **Parameters**: None

**def set_acceleration(acceleration)**:
- **Function**: Set the acceleration of the robot
- **Parameter**: Acceleration

**def command_wait_done()**:
- **Function**: Wait until the last motion command is completed (**This API function must be added after all motion API functions**)
- **Parameters**: None

**def is_in_position(coords, jog_mode)**:
- **Function**: Check whether the robot has reached the specified position
- **Parameters**: Coordinates or angles (list type), motion mode [0 represents angles, 1 represents coordinates]

**def wait(seconds)**:
- **Function**: Waiting time (in seconds)
- **Parameters**: None
  
**def assign_variable(var_name, var_value)**:
- **Function**: Assign values to defined variables
- **Parameters**: variable name (string type), target value

**def get_variable(var_name)**:
- **Function**: Get the value of a variable
- **Parameter**: variable name (string type)

**def program_open(file_path)**:
- **Function**: Open a program file on the robot
- **Parameters**: Program file path (string type)

**def program_run(start_line)**:
- **Function**: Run the program from the specified line
- **Parameters**: Start line number, the first line is 0

**def read_text_file(remote_filename)**:
- **Function**: Read the content of a text file on the robot
- **Parameters**: File path on the robot (string type)

**def upload_file(local_filename, remote_filename)**:
- **Function**: Upload a file to the robot
- **Parameters**: Local file path (string type), file path on the robot (string type)

**def jog_relative(joint_id, angle, speed, mode)**:
- **Function**: relative movement from the current position to a certain coordinate axis direction, or relative movement from the current joint angle to a certain joint angle
- **Parameter**: relative movement direction or angle ['J1'——'J6', 'X', 'Y', 'Z', 'RX', 'RY', 'RZ'], relative movement distance or angle, movement speed, movement mode [0 or 1]

**def init_ele_gripper()**:
- **Function**: Initialize the electric gripper
- **Parameters**: None

**def set_ele_gripper_open()**:
- **Function**: Fully open the electric gripper
- **Parameters**: None

**def set_ele_gripper_close()**:
- **Function**: Fully close the electric gripper
- **Parameters**: None

**def set_gripper_enabled(enabled)**:
- **Function**: Set adaptive gripper enable
- **Parameters**: 0 or 1 [0 represents disable, 1 represents enable]

**def set_gripper_mode(mode)**:
- **Function**: set the adaptive gripper control mode
- **Parameter**: 0 or 1, 0 represents transparent mode, 1 represents IO control mode

**def set_gripper_calibrate()**:
- **Function**: calibrate the adaptive gripper servo potential value
- **Parameter**: None

**def set_gripper_state(state, speed)**:
- **Function**: set the adaptive gripper to be fully open or closed
- **Parameter**: 0 or 1 [0 for fully open, 1 for fully closed], speed [1-100]

**def set_gripper_value(value, speed)**:
- **Function**: Set the adaptive gripper opening stroke
- **Parameter**: Stroke [0-100], speed [1-100]

**def get_joint_current(joint)**:
- **Function**: Get the current of each joint
- **Parameter**: Joint [0-5]

**def get_joint_loss_pkg(joint_number)**:
- **Function**: Get the packet loss count of the specified joint
- **Parameters**: Specify the joint [0 represents j1, 1 represents j2, 2 represents j3, 3 represents j4, 4 represents j5, 5 represents j6]

**def set_servos_calibration()**:
- **Function**: Calibrate the current pose as the robot zero position
- **Parameters**: None

**def force_get_firmware(ID)**:
- **Function**: Obtain the firmware version of the force control gripper
- **Parameter**: Claw ID [1-254]

**def force_get_modified(ID)**:
- **Function**: Obtain the updated firmware version of the force control gripper
- **Parameter**: Claw ID [1-254]

**def force_set_id(ID, value)**:
- **Function**: Set the ID of the force control gripper
- **Parameter**: Claw ID [1-254], modify value [1-254]

**def force_get_id(ID)**:
- **Function**: Obtain the ID of the force control gripper
- **Parameter**: Claw ID [1-254]

**def force_set_enabled(ID, value)**:
- **Function**: Set force control gripper enable
- **Parameter**: Claw ID [1-254], enable value [0 or 1, 0 represents disable, 1 represents enable]

**def force_set_angle(ID, value)**:
- **Function**: Set the motion angle of the force control gripper
- **Parameter**: Claw ID [1-254], angle [0-100]

**def force_get_angle(ID)**:
- **Function**: Obtain the motion angle of the force control gripper
- **Parameter**: Claw ID [1-254]

**def force_get_angle(ID)**:
- **Function**: Obtain the motion angle of the force control gripper
- **Parameter**: Claw ID [1-254]

**def force_get_gripper(ID)**:
- **Function**: Obtain the motion status of the force control gripper
- **Parameter**: Claw ID [1-254]

**def force_set_torque(ID，value)**:
- **Function**: Set the torque of the force control gripper
- **Parameter**: Claw ID [1-254], torque [0-100]

**def force_get_torque(ID)**:
- **Function**: Obtain torque of force control gripper
- **Parameter**: Claw ID [1-254]

**def force_set_open(ID，value)**:
- **Function**: Set the opening angle of the force control gripper IO
- **Parameter**: Claw ID [1-254], angle [0-100]

**def force_set_close(ID，value)**:
- **Function**: Set the closing angle of the force control gripper IO
- **Parameter**: Claw ID [1-254], angle [0-100]

**def force_set_speed(ID，value)**:
- **Function**: Set the movement speed of the force control gripper
- **Parameters**: Claw ID [1-254], Speed [0-100]

**def force_get_speed(ID)**:
- **Function**: Set the movement speed of the force control gripper
- **Parameter**: Claw ID [1-254]

**def force_get_open(ID)**:
- **Functio**: Obtain the opening angle of the force control gripper IO
- **Paramete**: Claw ID [1-254]

**def force_get_close(ID)**:
- **Function**: Obtain the closing angle of the force control gripper IO
- **Parameter**: Claw ID [1-254]

**def force_set_absangle(ID，value)**:
- **Function**: Set the absolute angle of the force control gripper
- **Parameter**: Claw ID [1-254], angle [0-100]

**def force_set_absangle(ID，value)**:
- **Function**: Set the absolute angle of the force control gripper
- **Parameter**: Claw ID [1-254], angle [0-100]

**def force_pause(ID)**:
- **Function**: Pause force control gripper movement
- **Parameters**: Claw ID [1-254]

**def force_resume(ID)**:
- **Function**: Resume force control gripper movement
- **Parameters**: Claw ID [1-254]

**def force_stop(ID)**:
- **Function**: Stop force control gripper movement
- **Parameters**: Claw ID [1-254]

**def froce_get_queuecount(ID)**:
- **Function**: Get the command queue count of the force control gripper
- **Parameters**: Claw ID [1-254]

**def hand_get_modified(ID)**:
- **Function**: Get updated versions of the three finger dexterous hand
- **Parameter**: Claw ID [1-254]

**def hand_set_id(ID，value)**:
- **Function**: Set three finger dexterous hand ID
- **Parameter**: Claw ID [1-254], modify value [1-254]

**def hand_get_id(ID)**:
- **Function**: Read the ID of a three finger dexterous hand
- **Parameter**: Claw ID [1-254]

**def hand_set_enabled(ID，value)**:
- **Function**: Set three commands to enable
- **Parameter**: Claw ID [1-254], enable [0 or 1, 0 not enabled, 1 enabled]

**def hand_set_joint_angle(ID，jiont，value)**:
- **Function**: Set single joint movement of three finger dexterous hand
- **Parameters**: 
  - Claw ID [1-254]
  - Joint [1-6]
  - value [0-100]

**def hand_get_joint_angle(ID，jiont，value)**:
- **Function**: Read the joint angle of a three finger dexterous hand
- **Parameters**: Claw ID [1-254], Joint [1-6]

**def hand_set_joint_calibrate(ID，jiont)**:
- **Function**: Set three finger dexterous hand joint calibration
- **Parameters**: Claw ID [1-254], Joint [1-6]

**def hand_get_state(ID)**:
- **Function**: Obtain the movement status of the three finger dexterous hand
- **Parameter**: Claw ID [1-254]

**def hand_set_torque(ID，jiont，value)**:
- **Function**: Set three finger dexterous hand torque
- **Parameters**: Claw ID [1-254], Joint [1-6], Torque [0-100]

**def hand_get_torque(ID，jiont)**:
- **Functio**: Obtain three finger dexterous hand torque
- **Parameter**: Claw ID [1-254], Joint [1-6]

**def hand_set_speed(ID，jiont，value)**:
- **Function**: Set the speed of the three finger dexterous hand
- **Parameters**: Claw ID [1-254], Joint [1-6], Speed [0-100]

**def hand_get_speed(ID，jiont)**:
- **Function**: Obtain the speed of a three finger dexterous hand
- **Parameters**: Claw ID [1-254], Joint [1-6]

**def hand_set_fullangles(ID，angles, speed)**:
- **Function**: Set the full joint movement of the three finger dexterous hand
- **Parameters**: Claw ID [1-254], angle [{0,0,0,0,0,0}, range 0-100], velocity [0-100]

**def hand_get_fullangles(ID)**:
- **Function**: Obtain the total joint angle of a three finger dexterous hand
- **Parameter**: Claw ID [1-254]

**def get_five_fingers_angles(ID)**:
- **Function**: Get all joint angles of the five-finger dexterous hand
- **Parameters**: Claw ID [0-255]

**def set_five_fingers_angles(ID, angles)**:
- **Function**: Set all joint angles of the five-finger dexterous hand
- **Parameters**:
  - Claw ID [0-255]
  - Angle:
      - Joint 1: range 2.26~36.76°
      - Joint 2: range 100.22~178.37°
      - Joint 3: range 97.81~176.06°
      - Joint 4: range 101.38~176.54°
      - Joint 5: range 98.84~174.86°
      - Joint 6: range 0~90°

**def hand_set_catch(ID，pose, value, num=0)**:
- **Function**: Set three finger dexterous hand gesture movements
- **Parameters**: Claw ID [1-254], mode [0-4], threshold [0-5, threshold [0-20]] when mode is 4, idle flag [When the num parameter is added to the function, the joint of the gesture motion will move along with other joints, and only the joint of the corresponding mode will move without the num parameter]

**def hand_get_model(ID)**:
- **Function**: Obtain three finger dexterity type
- **Parameter**: Claw ID [1-254]

**def get_end_firmware()**:
- **Function**: Obtain the firmware version of the 630 terminal ATOM
- **Parameter**: None

**def get_end_modify()**:
- **Function**: Obtain the updated firmware version of the 630 terminal ATOM
- **Parameter**: None

**def get_end_bt_status()**:
- **Function**: Retrieve the button status of the 630 terminal ATOM firmware
- **Parameter**: None

**def set_end_color(red, green, blue)**:
- **Function**: Set the end ATOM light color
- **Parameters**: Red [0-255], green [0-255], blue [0-255]

---
[← Previous page](../6-SDKDevelopment.md) | [Next page →](./python_demo.md)
