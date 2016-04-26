#### [Установка в Ubuntu](http://gazebosim.org/tutorials?tut=install_ubuntu&cat=install)
Совместимость версий Gazebo и ROS [своебразна](http://gazebosim.org/#status). Для Jade версии ROS нужна 5-я версия Gazebo.
Важно: Инструкция на сайте Gazebo устанавливает последнюю 7-ю версию, которая не совместима с Jade, поэтому не нужно пользоваться той инструкцией.

##### Установка Gazebo 5-й версии
>  sudo apt-get install gazebo5

Проверка успешной установки (запуск Gazebo)
> gazebo

##### Установка интеграции с ROS (Jade)
> sudo apt-get install ros-jade-gazebo-ros-pkgs 

Проверка успешной установки (запуск Gazebo из ROS)
Запуск ROS (если он еще не был запущен)
> roscore &  

Запуск Gazebo
> rosrun gazebo_ros gazebo

#### Запуск через ROS
Для запуска создадим launch-файл *gazebo.launch*:
```xml
<launch>
  <node args="-u -r --verbose -e ode worlds/empty.world" name="gazebo" output="screen" pkg="gazebo_ros" respawn="false" type="gzserver"/>
  <node name="gazebo_gui" output="screen" pkg="gazebo_ros" respawn="false" type="gzclient"/>
</launch>
```

Запуск
> roslaunch gazebo.launch

Если все выполнено успешно должны запуститься 2 узла:
* gzserver (пакет gazebo_ros) - сервер gazebo. Фоновый процесс обязательный для работы gazebo
* gzclient (пакет gazebo_ros) - UI gazebo. Пользовательская среда Gazebo