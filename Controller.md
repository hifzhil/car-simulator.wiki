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

![](https://github.com/hifzhil/car-simulator/blob/main/Documentation/Image/Throttle.png)

How to do :
* Buat transmission sebagai hardware interface

https://github.com/hifzhil/car-simulator/blob/main/Documentation/Image/throttle_trans.png

* Deskripsikan parameter kontroller 

https://github.com/hifzhil/car-simulator/blob/main/Documentation/Image/throttle_controller.png

### joint_trajectory_controller -> steering -> Kontrol lateral
[joint_trajectory_controller](http://wiki.ros.org/joint_trajectory_controller)

![](https://github.com/hifzhil/car-simulator/blob/main/Documentation/Image/steering.png)

How to do :
* Buat transmission sebagai hardware interface :

![](https://github.com/hifzhil/car-simulator/blob/main/Documentation/Image/steer_trans.png)

* Deskripsikan parameter kontroller :

![](https://github.com/hifzhil/car-simulator/blob/main/Documentation/Image/steer_controller.png)
