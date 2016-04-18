Создадим первый тестовый узел ROS, реализующий функции Издателя (Publisher) и Подписчика (Subscriber) на языке Python. Можно использовать C++, но Python проще и удобней. 

### Публикация топика
Перейдем в директории пакета **my_package**, созданного в предыдущих главах.
```
(trusty)user@ubuntu:~$ roscd my_package/
(trusty)user@ubuntu:~/catkin_ws/src/my_package$ ls -la
total 28
drwxrwxr-x 4 user user 4096 Apr 11 04:58 .
drwxrwxr-x 3 user user 4096 Apr 11 04:58 ..
-rw-rw-r-- 1 user user 6157 Apr 11 04:58 CMakeLists.txt
drwxrwxr-x 3 user user 4096 Apr 11 04:58 include
-rw-rw-r-- 1 user user  508 Apr 11 05:10 package.xml
drwxrwxr-x 2 user user 4096 Apr 11 04:58 src
```

Создадим в директории пакета папку **scripts** для хранения скрипта python
```
(trusty)user@ubuntu:~/catkin_ws/src/my_package$ mkdir scripts
(trusty)user@ubuntu:~/catkin_ws/src/my_package$ cd scripts/
(trusty)user@ubuntu:~/catkin_ws/src/my_package/scripts$ 
```

Загрузим готовую заготовку примера [talker.py](https://raw.github.com/ros/ros_tutorials/indigo-devel/rospy_tutorials/001_talker_listener/talker.py) и сделаем скрипт выполняемым
```
(trusty)user@ubuntu:~/catkin_ws/src/my_package/scripts$ wget https://raw.github.com/ros/ros_tutorials/indigo-devel/rospy_tutorials/001_talker_listener/talker.py
(trusty)user@ubuntu:~/catkin_ws/src/my_package/scripts$ chmod +x talker.py
```

Содержимое скачанного скрипта можно просмотреть командой
```
rosed my_package talker.py
```
Содержимое выглядит так
```{r, engine='python', count_lines, code_block_name}
#!/usr/bin/env python
# Текст лицензии удален для уменьшения размера

import rospy
from std_msgs.msg import String

def talker():
    pub = rospy.Publisher('chatter', String, queue_size=10)
    rospy.init_node('talker', anonymous=True)
    rate = rospy.Rate(10) # 10hz
    while not rospy.is_shutdown():
        hello_str = "hello world %s" % rospy.get_time()
        rospy.loginfo(hello_str)
        pub.publish(hello_str)
        rate.sleep()

if __name__ == '__main__':
    try:
        talker()
    except rospy.ROSInterruptException:
        pass
```

Кодом ниже указывается, что узел публикует топик **chatter**. Тип передаваемых через топик сообщений - **string**. Максимальный размер очереди сообщений - 10
```
pub = rospy.Publisher('chatter', String, queue_size=10)
rospy.init_node('talker', anonymous=True)
```
Следующей строков **rospy.init_node** выполняется регистрация узла в системе ROS с именем *talker*. **Важно**: имя узла должно быть записано в формате [*base*](Термины), т.е. не должно начинаться содержать символов прямого слеша ('/'). 

```
rate = rospy.Rate(10) # 10hz
```
Строка создает объект rate (тип Rate). Параметр 10 означает частоту: 10 Гц = 10 раз в секунду. 

*Прим*: Объект rate удобно использовать, вместо прямого вызова sleep. 
```
rate.sleep() vs time.sleep(100)
```

Код, представленный ниже, представляет собой бесконечный цикл (с проверкой нажатия Ctrl+C или завершения работы ROS вызовом *rospy.is_shutdown()*)
```{r, engine='python'}
while not rospy.is_shutdown():
    hello_str = "hello world %s" % rospy.get_time()
    rospy.loginfo(hello_str)
    pub.publish(hello_str)
    rate.sleep()
```
Внутри цикла вызывается метод *pub.publish(hello_str)* передающий в опубликованный топик *pub* строку вида: "hello_world " каждые 100 мс (10 раз в секунду)
Строка *rospy.loginfo(hello_str)* записывает в лог ROS-а (см. /rosout) публикуемую строку (для отладки)

Запустим созданный узел, для оценки его работоспособности
```shell
(trusty)user@ubuntu:~/catkin_ws/src/my_package/scripts$ rosrun my_package talker.py 
[INFO] [WallTime: 1460958600.491729] hello world 1460958600.49
[INFO] [WallTime: 1460958600.592346] hello world 1460958600.59
[INFO] [WallTime: 1460958600.692156] hello world 1460958600.69
...
```

### Подписка на топик
Скачаем скрип-заготовку для реализации кода подписчика и сделаем скрипт исполняемым
```python
(trusty)user@ubuntu:~$ roscd my_package/scripts/
(trusty)user@ubuntu:~/catkin_ws/src/my_package/scripts$ wget https://raw.github.com/ros/ros_tutorials/indigo-devel/rospy_tutorials/001_talker_listener/listener.py
(trusty)user@ubuntu:~/catkin_ws/src/my_package/scripts$ chmod +x listener.py
```

Скачанный код представлен ниже
```{r, engine='python'}
#!/usr/bin/env python
# Текст лицензии удален для уменьшения размера

import rospy
from std_msgs.msg import String

def callback(data):
    rospy.loginfo(rospy.get_caller_id() + 'I heard %s', data.data)

def listener():

    # В ROS, все узлы имеют уникальные имена. Если одновременной запускаются If two nodes with the same
    # 2 узла с одним именем, первый запущенный выгружается, а последний запущенный остается. 
    # Флаг anonymous=True flag указывает rospy выбрать уникальное имя для узла.
    # Т.о. можно запускать одновременно несколько подписчиков. Имя в таком случает для узла будет выглядеть 
    # таким образов: /listener_23778_1460959314304, где последние числа генерируются автоматически
    rospy.init_node('listener', anonymous=True)

    rospy.Subscriber("chatter", String, callback)

    # метод spin() переводит узел в режим бесконечного ожидания завершения работы узла
    rospy.spin()
```

Строка **rospy.init_node('listener', anonymous=True)** создает узел 'listner' с уникальными именем в системе ROS

Строка **rospy.Subscriber("chatter", String, callback)** выполняется подписку созданного узла на топик "chatter". Тип данных топика: String (2-й параметр). callback (3-й параметр) - метод, который будет вызван при получении данных

Строка **rospy.spin()** переводит узел в бесконечное ожидания завершения работы узла. 

### Проверка работы 
1 Запустить ROS (как фоновый процесс, чтобы не плодить терминалы)
```
(trusty)user@ubuntu:~/catkin_ws$ roscore &
```

2 Запустить узел, публикующий топик
```
(trusty)user@ubuntu:~/catkin_ws$ rosrun my_package talker.py 
[INFO] [WallTime: 1460960294.010422] hello world 1460960294.01
[INFO] [WallTime: 1460960294.111639] hello world 1460960294.11
[INFO] [WallTime: 1460960294.211588] hello world 1460960294.21
[INFO] [WallTime: 1460960294.310740] hello world 1460960294.31
[INFO] [WallTime: 1460960294.410865] hello world 1460960294.41
[INFO] [WallTime: 1460960294.511687] hello world 1460960294.51
```

3 Запустить в новом терминале узел, принимающий данные из топика
```
(trusty)user@ubuntu:~$ rosrun my_package listener.py 
[INFO] [WallTime: 1460960359.912949] /listener_24430_1460960359685I heard hello world 1460960359.91
[INFO] [WallTime: 1460960360.012027] /listener_24430_1460960359685I heard hello world 1460960360.01
[INFO] [WallTime: 1460960360.113067] /listener_24430_1460960359685I heard hello world 1460960360.11
[INFO] [WallTime: 1460960360.213021] /listener_24430_1460960359685I heard hello world 1460960360.21
```