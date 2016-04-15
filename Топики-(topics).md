В [[Элементы]] дано определение топиков.

Рассмотрим пример использования. Запустим в 3-х разных терминалах (либо в одном, но с окончанием *&* для запуска процесса в фоне)

1. Запуск ROS
> roscore

2. Запуск узла **/turtlesim** (GUI-окно с черепахой)
> rosrun turtlesim turtlesim_node

3. Запуск узла **/turtle_teleop_key** (обработка нажатий "стрелочек" на клавиатуре")
> rosrun turtlesim turtle_teleop_key

Запустим средство визуализации графа ROS для понимания логики передачи данных
> rqt_graph

Из полученного графа видно, что узел **/turtle_teleop_key** опубликовал топик **/turtle1/cmd_vel**, а узел **/turtlesim** подписан на этот топик. Т.о. сообщения о нажатии кнопок на клавиатуре, обрабатываемые узлом **/turtle_teleop_key** передаются в топик **/turtle1/cmd_vel**, из которого поступают в узел **/turtlesim**, создавая "магию движения черепахи"

Рассмотрим формат сообщений обмена. Для этого сначала нужно определить тип сообщений топика
```
(trusty)user@ubuntu:~$ rostopic type /turtle1/cmd_vel 
geometry_msgs/Twist
```

Теперь можно просмотреть структуру сообщения типа **geometry_msgs/Twist**
```
(trusty)user@ubuntu:~$ rosmsg show geometry_msgs/Twist
geometry_msgs/Vector3 linear
  float64 x
  float64 y
  float64 z
geometry_msgs/Vector3 angular
  float64 x
  float64 y
  float64 z
```


