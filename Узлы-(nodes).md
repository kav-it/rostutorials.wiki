В [[Элементы]] введено определение Узла ROS. Примеры:

#### Список узлов
```
(trusty)user@ubuntu:~$ rosnode list
/rosout
```

#### Информация по узлу
```
(trusty)user@ubuntu:~$ rosnode info /rosout 
--------------------------------------------------------------------------------
Node [/rosout]
Publications: 
 * /rosout_agg [rosgraph_msgs/Log]

Subscriptions: 
 * /rosout [unknown type]

Services: 
 * /rosout/set_logger_level
 * /rosout/get_loggers


contacting node http://ubuntu:33443/ ...
Pid: 8081
```

#### Пример запуска узла /turtle_sim (из поставки ROS)
```
(trusty)user@ubuntu:~$ rosrun turtlesim turtlesim_node 
[ INFO] [1460757031.359734055]: Starting turtlesim with node name /turtlesim
[ INFO] [1460757031.366911041]: Spawning turtle [turtle1] at x=[5.544445], y=[5.544445], theta=[0.000000]
```