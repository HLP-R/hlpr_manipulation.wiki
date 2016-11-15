## Description
HLP-R Manipulation Actions is a ROS package that provides action server, service, and topic implementations of commonly used MoveIt! functionality, as well as more complex reusable manipulation actions (such as pick and place).  The package includes three nodes: a wrapper for basic MoveIt! calls ([hlpr_moveit_wrapper](#hlpr_moveit_wrapper)), complex manipulation actions (#common_actions), and simple movement primitives ([primitive_actions](#primitive_actions)).  Detailed breakdowns of what's included in each node, how to run each component of the package, and examples are included below.

HLP-R Manipulation Actions mainly uses [rail_manipulation_msgs](https://github.com/GT-RAIL/rail_manipulation_msgs) for communication and assumes you are using the [MoveIt! config for HLP-R](https://github.com/HLP-R/hlpr_manipulation/tree/master/hlpr_wpi_jaco_moveit_config).

## Menu
 * [ROS Nodes](#ros-nodes)
  * [hlpr_moveit_wrapper](#hlpr_moveit_wrapper)
  * [common_actions](#common_actions)
  * [primitive_actions](#primitive_actions)
 * [Launch Instructions](#launch-instructions)
 * [Examples](#examples)

## ROS Nodes

### hlpr_moveit_wrapper
This node wraps common MoveIt! calls.  It comprises of the basic functionality that [common_actions](#common_actions) and [primitive_actions](#primitive_actions) build on, but it can also be used standalone for basic motion planning.  Relevant action servers, topics, and services are as follows:
 * **Action Servers**
  * `hlpr_moveit_wrapper/move_to_pose`([rail_manipulation_msgs/MoveToPose](https://github.com/GT-RAIL/rail_manipulation_msgs/blob/develop/action/MoveToPose.action))  
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; plan and move to a task-space pose (end-effector pose)
  * `hlpr_moveit_wrapper/move_to_joint_pose`([rail_manipulation_msgs/MoveToJointPose](https://github.com/GT-RAIL/rail_manipulation_msgs/blob/develop/action/MoveToJointPose.action))  
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; plan and move to a joint pose
 * **Published Topics**
  * `hlpr_moveit_wrapper/computed_trajectory`([moveit_msgs/DisplayTrajectory](http://docs.ros.org/api/moveit_msgs/html/msg/DisplayTrajectory.html))  
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; trajectory visualization (for debugging)
  * `hlpr_moveit_wrapper/grasping_state`([rail_manipulation_msgs/GraspingState](https://github.com/GT-RAIL/rail_manipulation_msgs/blob/develop/msg/GraspingState.msg))  
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; whether the gripper is holding something, and if so, what it is
 * **Services**
  * `hlpr_moveit_wrapper/cartesian_path`([rail_manipulation_msgs/CartesianPath](https://github.com/GT-RAIL/rail_manipulation_msgs/blob/develop/srv/CartesianPath.srv))  
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; plan and move for a task-space linear trajectory (warning: this often fails over long distances, and will fail near singularities)
  * `hlpr_moveit_wrapper/call_ik`([rail_manipulation_msgs/CallIK](https://github.com/GT-RAIL/rail_manipulation_msgs/blob/develop/srv/CallIK.srv))  
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; inverse kinematics; get a joint pose for an end-effector pose
  * `hlpr_moveit_wrapper/attach_closest_object`([std_srvs/Empty](http://docs.ros.org/api/std_srvs/html/srv/Empty.html))  
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; attach the closest collision object to the end-effector (e.g. after the robot grasps something)
  * `hlpr_moveit_wrapper/detach_objects`([std_srvs/Empty](http://docs.ros.org/api/std_srvs/html/srv/Empty.html))  
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; detach all collision objects from the end-effector
  * `hlpr_moveit_wrapper/prepare_grasp`([rail_manipulation_msgs/PrepareGrasp](https://github.com/GT-RAIL/rail_manipulation_msgs/blob/develop/srv/PrepareGrasp.srv))  
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; disable collisions on the gripper so it can contact objects
  * `hlpr_moveit_wrapper/reactivate_grasp_collision`([std_srvs/Empty](http://docs.ros.org/api/std_srvs/html/srv/Empty.html))  
 &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; enable collisions on gripper (used after `hlpr_moveit_wrapper/prepare_grasp`)

### common_actions

### primitive_actions

## Launch Instructions
in progress...

## Examples
in progress...