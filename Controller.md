## Overview
 Pada kasus mobile robot, teknik modeling yang digunakan adalah Dinamics Modeling. Teknik kontrol yang biasa digunakan pada dinamics modeling adalah model-based control techniques, yang dibagi menjadi lateral dan longitudinal. 

### Lateral
 Fungsi utama dari kontrol lateral adalah untuk menghasilkan sudut kemudi yang tepat, sehingga memungkinkan objek kendali mengikuti lintasan (trajectory) yang diinginkan dan meminimalisir kesalahan arah pergerakan (heading error). Pada autonomous vehicle, kontrol lateral akan mengendalikan steering. 
### Longitudinal
 Kontrol longitudinal memiliki fungsi mengatur kecepatan dari objek kendali dengan menggunakan aksi percepatan atau perlambatan.

## Design Controller
Diterapkan 2 tipe kontroller yang tersedia di Robot Operating System (ROS)

### diff_drive_controller -> throttle -> Kontrol longitudinal
[diff_drive_controller](https://wiki.ros.org/diff_drive_controller?distro=noetic)

`      <transmission name="front_left_steer_trans">
        <type>transmission_interface/SimpleTransmission</type>
        <actuator name="left_steer">
          <mechanicalReduction>1</mechanicalReduction>
        </actuator>
          <joint name="front_left_steer_joint">

          <!--this is a  mechanism for ros_control, it can be position, velocity, effort or something
              to communicate with hardware. See: https://wiki.ros.org/ros_control-->
            <hardwareInterface>hardware_interface/PositionJointInterface</hardwareInterface>
          </joint>
      </transmission>
      
      <transmission name="front_right_steer_trans">
        <type>transmission_interface/SimpleTransmission</type>
        <actuator name="right_steer">
          <mechanicalReduction>1</mechanicalReduction>
        </actuator>
          <joint name="front_right_steer_joint">
            <hardwareInterface>hardware_interface/PositionJointInterface</hardwareInterface>
          </joint>
      </transmission>`

`steer_controller:
        type: "position_controllers/JointTrajectoryController"
        joints:
            - front_right_steer_joint
            - front_left_steer_joint`

### joint_trajectory_controller -> steering -> Kontrol lateral
[joint_trajectory_controller](http://wiki.ros.org/joint_trajectory_controller)
