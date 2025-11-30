## Robotics Kinematics and Transformations

A collection of Python scripts for robotic transformations and kinematics calculations.

### Contents

This repository contains two Jupyter notebooks:

1. **euler_to_quaternion.ipynb** - Conversion between Euler angles and quaternions
2. **kinematics.ipynb** - Forward kinematics for a 4-link robot arm

### Euler to Quaternion Conversion

Converts between Euler angle representations (roll, pitch, yaw) and quaternions for 3D rotations.

#### Key Functions

- `normalize_angle(angle_deg)` - Normalizes angles to [-180, 180] degrees
- `normalize_quaternion(w, x, y, z)` - Normalizes quaternion to unit magnitude
- `euler_to_quaternion(roll, pitch, yaw, degrees=True)` - Converts Euler angles to quaternion
- `quaternion_to_euler(w, x, y, z, degrees=True)` - Converts quaternion to Euler angles

#### Edge Cases Handled

- Angle normalization to standard ranges
- Gimbal lock detection and handling (when pitch is ±90 degrees)
- Numerical stability in rotation matrix to quaternion conversion using trace-based branching

#### Usage

```python
# Convert Euler to quaternion
w, x, y, z = euler_to_quaternion(roll=45, pitch=30, yaw=60, degrees=True)

# Convert quaternion to Euler
roll, pitch, yaw = quaternion_to_euler(w, x, y, z, degrees=True)
```

### Forward Kinematics

Calculates the 3D position and orientation of a 4-link robot arm's end-effector given joint angles.

#### Robot Description

- 4 revolute joints (like door hinges)
- Each joint axis is perpendicular to the previous joint
- Default link length L = 1m for all links
- Joint sequence: Z-axis, Y-axis, Z-axis, Y-axis rotations

#### Key Functions

- `rot_x(theta)`, `rot_y(theta)`, `rot_z(theta)` - 4x4 rotation matrices
- `trans(x, y, z)` - 4x4 translation matrix
- `forward_kinematics(theta1, theta2, theta3, theta4, L)` - Computes end-effector transform

#### Usage

```python
# Calculate end-effector position
T_global = forward_kinematics(theta1, theta2, theta3, theta4, L=1.0)

# Extract position
x, y, z = T_global[0:3, 3]
```

The function returns a 4x4 homogeneous transformation matrix where the last column contains the end-effector position.