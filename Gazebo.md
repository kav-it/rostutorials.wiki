#### [Установка в Ubuntu](http://gazebosim.org/tutorials?tut=install_ubuntu&cat=install)
Совместимость версий Gazebo и ROS [своебразна](http://gazebosim.org/#status). Для Jade версии ROS нужна 5-я версия Gazebo.
Важно: Инструкция на сайте Gazebo устанавливает последнюю 7-ю версию, которая не совместима с Jade, поэтому не нужно пользоваться той инструкцией.

1 Установка 5-й версии (с сервера packages.ros.org)
>  sudo apt-get install gazebo5

Проверка успешной установки (запуск Gazebo)
> gazebo

2 Установка интеграции с ROS (Jade)
> sudo apt-get install ros-jade-gazebo-ros-pkgs 

Проверка успешной установки (запуск Gazebo из ROS)
Запуск ROS (если он еще не был запущен)
> roscore &  

Запуск Gazebo
> rosrun gazebo_ros gazebo