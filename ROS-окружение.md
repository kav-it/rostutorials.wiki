ROS для работы нужны переменные окружения. Проверить их наличие можно командой
```{r, engine='shell', count_lines, code_block_name}
(trusty)user@ubuntu:~$ printenv | grep ROS
ROS_ROOT=/opt/ros/jade/share/ros
ROS_PACKAGE_PATH=/opt/ros/jade/share:/opt/ros/jade/stacks
ROS_MASTER_URI=http://localhost:11311
ROSLISP_PACKAGE_DIRECTORIES=
ROS_DISTRO=jade
ROS_ETC_DIR=/opt/ros/jade/etc/ros
```