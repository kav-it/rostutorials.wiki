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
1. Создание рабочего пространства проекта выполняется командой **catkin_init_workspace**. 
```
(trusty)user@ubuntu:~$ mkdir -p ~/catkin_ws/src
(trusty)user@ubuntu:~$ cd ~/catkin_ws/src
(trusty)user@ubuntu:~/catkin_ws/src$ catkin_init_workspace
Creating symlink "/home/user/catkin_ws/src/CMakeLists.txt" pointing to "/opt/ros/jade/share/catkin/cmake/toplevel.cmake"
```

2. Инициализация рабочего пространства
```
(trusty)user@ubuntu:~/catkin_ws/src$ cd ~/catkin_ws/
(trusty)user@ubuntu:~/catkin_ws$ catkin_make
Base path: /home/user/catkin_ws
Source space: /home/user/catkin_ws/src
Build space: /home/user/catkin_ws/build
Devel space: /home/user/catkin_ws/devel
Install space: /home/user/catkin_ws/install
####
#### Running command: "cmake /home/user/catkin_ws/src -DCATKIN_DEVEL_PREFIX=/home/user/catkin_ws/devel -DCMAKE_INSTALL_PREFIX=/home/user/catkin_ws/install -G Unix Makefiles" in "/home/user/catkin_ws/build"
####
-- The C compiler identification is GNU 4.8.2
-- The CXX compiler identification is GNU 4.8.2
-- Check for working C compiler: /usr/bin/cc
-- Check for working C compiler: /usr/bin/cc -- works
-- Detecting C compiler ABI info
-- Detecting C compiler ABI info - done
-- Check for working CXX compiler: /usr/bin/c++
-- Check for working CXX compiler: /usr/bin/c++ -- works
-- Detecting CXX compiler ABI info
-- Detecting CXX compiler ABI info - done
-- Using CATKIN_DEVEL_PREFIX: /home/user/catkin_ws/devel
-- Using CMAKE_PREFIX_PATH: /opt/ros/jade
-- This workspace overlays: /opt/ros/jade
-- Found PythonInterp: /usr/bin/python (found version "2.7.6") 
-- Using PYTHON_EXECUTABLE: /usr/bin/python
-- Using Debian Python package layout
-- Using empy: /usr/bin/empy
-- Using CATKIN_ENABLE_TESTING: ON
-- Call enable_testing()
-- Using CATKIN_TEST_RESULTS_DIR: /home/user/catkin_ws/build/test_results
-- Looking for include file pthread.h
-- Looking for include file pthread.h - found
-- Looking for pthread_create
-- Looking for pthread_create - not found
-- Looking for pthread_create in pthreads
-- Looking for pthread_create in pthreads - not found
-- Looking for pthread_create in pthread
-- Looking for pthread_create in pthread - found
-- Found Threads: TRUE  
-- Found gtest sources under '/usr/src/gtest': gtests will be built
-- Using Python nosetests: /usr/bin/nosetests-2.7
-- catkin 0.6.16
-- BUILD_SHARED_LIBS is on
-- Configuring done
-- Generating done
-- Build files have been written to: /home/user/catkin_ws/build
####
#### Running command: "make -j4 -l4" in "/home/user/catkin_ws/build"
####
```

3. Добавление в переменные окружения пути рабочего пространства
```
(trusty)user@ubuntu:~/catkin_ws$ echo $ROS_PACKAGE_PATH
/opt/ros/jade/share:/opt/ros/jade/stacks
(trusty)user@ubuntu:~/catkin_ws$ source devel/setup.bash
(trusty)user@ubuntu:~/catkin_ws$ echo $ROS_PACKAGE_PATH
/home/user/catkin_ws/src:/opt/ros/jade/share:/opt/ros/jade/stacks
```


