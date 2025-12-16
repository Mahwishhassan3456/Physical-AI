---
sidebar_position: 3
---

# Chapter 3: Robot Structure and Control

In the previous chapters, we learned about the fundamentals of ROS 2 and how nodes communicate with each other. Now, it's time to bring it all together and see how we can control a robot. This chapter will cover the Unified Robot Description Format (URDF), how to model a humanoid robot, and how to connect a Python AI agent to a ROS 2 controller.

## Understanding URDF (Unified Robot Description Format)

The Unified Robot Description Format (URDF) is an XML format for representing a robot model. It describes the robot's links, joints, and sensors, as well as their kinematic and dynamic properties.

Here is a simple example of a URDF file for a two-link robot arm:

```xml
<robot name="my_robot">
  <link name="link1">
    <visual>
      <geometry>
        <cylinder length="0.5" radius="0.1"/>
      </geometry>
    </visual>
  </link>
  <link name="link2">
    <visual>
      <geometry>
        <cylinder length="0.5" radius="0.1"/>
      </geometry>
    </visual>
  </link>
  <joint name="joint1" type="revolute">
    <parent link="link1"/>
    <child link="link2"/>
    <origin xyz="0 0 0.25"/>
    <axis xyz="0 1 0"/>
  </joint>
</robot>
```

## Modeling Humanoid Joints, Links, and Sensors

A humanoid robot is much more complex than a simple two-link arm, but the same principles apply. You can use URDF to model the robot's entire body, including all of its joints, links, and sensors.

- **Links**: The physical parts of the robot, such as the torso, arms, and legs.
- **Joints**: The connections between links, such as the shoulder, elbow, and knee joints. Joints can be revolute (rotating), prismatic (sliding), or fixed.
- **Sensors**: The sensors on the robot, such as cameras, IMUs, and force-torque sensors.

## Connecting Python AI Agents to ROS 2 Controllers

Once you have a URDF model of your robot, you can use ROS 2 to control it. The general idea is to have a set of ROS 2 nodes that act as controllers for the robot's joints. These controllers expose a ROS 2 interface (e.g., a topic or an action) that allows other nodes to send them commands.

A Python AI agent can then be written as another ROS 2 node that communicates with these controllers. The AI agent can make high-level decisions (e.g., "pick up the red ball") and then translate those decisions into low-level motor commands that are sent to the controllers.

## Translating High-level Decisions into Motor-level Commands

The process of translating high-level decisions into motor-level commands is often complex and involves several steps:

1.  **Perception**: The AI agent uses sensor data to build a model of the world and the objects in it.
2.  **Planning**: The AI agent uses this model to generate a plan to achieve its goal. This plan might be a sequence of high-level actions, such as "move to the ball," "grasp the ball," and "lift the ball."
3.  **Execution**: The AI agent executes the plan by sending commands to the robot's controllers. This might involve using inverse kinematics to calculate the joint angles required to move the robot's hand to a certain position, and then sending those joint angles to the joint controllers.

This is a simplified overview, but it gives you an idea of how a Python AI agent can be used to control a robot using ROS 2. In the following modules, we will dive deeper into each of these steps and build a complete Physical AI system.
