## Design Controller 
 Pada kasus mobile robot, teknik modeling yang digunakan adalah Dinamics Modeling. Teknik kontrol yang biasa digunakan pada dinamics modeling adalah model-based control techniques, yang dibagi menjadi lateral dan longitudinal. 

## Lateral
 Fungsi utama dari kontrol lateral adalah untuk menghasilkan sudut kemudi yang tepat, sehingga memungkinkan objek kendali mengikuti lintasan (trajectory) yang diinginkan dan meminimalisir kesalahan arah pergerakan (heading error). Pada autonomous vehicle, kontrol lateral akan mengendalikan steering. 
## Longitudinal
 Kontrol longitudinal memiliki fungsi mengatur kecepatan dari objek kendali dengan menggunakan aksi percepatan atau perlambatan.
[joint_trajectory_controller](http://wiki.ros.org/joint_trajectory_controller)