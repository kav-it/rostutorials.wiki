Оригинал: http://wiki.ros.org/ROS/Tutorials/InstallingandConfiguringROSEnvironment

## Переменные окружения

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
Данные переменные окружения устанавливаются из .bashrc, модифицированный при установке ROS
```
(trusty)user@ubuntu:~$ cat ~/.bashrc | tail
.....
if [ -f /opt/ros/jade/setup.bash ]; then
  source /opt/ros/jade/setup.bash
fi
```

## Рабочее пространство ROS
Создание рабочего пространства проекта выполняется командой **catkin_init_workspace**. 
```
(trusty)user@ubuntu:~$ mkdir -p ~/catkin_ws/src
(trusty)user@ubuntu:~$ cd ~/catkin_ws/src
(trusty)user@ubuntu:~/catkin_ws/src$ catkin_init_workspace
Creating symlink "/home/user/catkin_ws/src/CMakeLists.txt" pointing to "/opt/ros/jade/share/catkin/cmake/toplevel.cmake"
```
