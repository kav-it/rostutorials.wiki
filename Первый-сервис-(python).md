### Задача
Реализовать:

а) сервис, который будет принимать два целых числа и возращать их сумму

б) клиента, работающего с сервисом

### Подготовка
Создадим директорию **srv** в пакете my_package
```
(trusty)user@ubuntu:~$ roscd my_package/
(trusty)user@ubuntu:~/catkin_ws/src/my_package$ mkdir srv
```
Создадим файл в директории srv с именем **AddTwoInts.srv** с содержимым
```
int64 a
int64 b
---
int64 sum
```
> Примечание: Файл с расширением srv содержат описание типов, используемых в сервисе. Подробности синтасиса файлов можно посмотреть [здесь](http://wiki.ros.org/srv)

Теперь нужно объяснить системе сборки ROS, что нужно использовать новый файл описания типов сервиса. Для этого нужно внести правки в 2 файла: **package.xml** и **CMakeLists.txt**
```xml
<?xml version="1.0"?>
<package>
  <name>my_package</name>
  <version>0.1.0</version>
  <description>Описание пакета</description>
  <maintainer email="author@author.ru">Автор</maintainer>
  <license>MIT</license>

  <!-- 
      --------------------------------------------------------
      Эти две строчки добавлены для использования с srv-файлов 
      --------------------------------------------------------
  -->
  <build_depend>message_generation</build_depend>
  <run_depend>message_runtime</run_depend>

  <buildtool_depend>catkin</buildtool_depend>
  <build_depend>roscpp</build_depend>
  <build_depend>rospy</build_depend>
  <build_depend>std_msgs</build_depend>
  <run_depend>roscpp</run_depend>
  <run_depend>rospy</run_depend>
  <run_depend>std_msgs</run_depend>
</package>
```
и в файле **CMakeLists.txt** 

1 добавить в строку **message_generation** в **find_package**
```
# Do not just add this to your CMakeLists.txt, modify the existing text to add message_generation before the closing parenthesis
find_package(catkin REQUIRED COMPONENTS
   roscpp
   rospy
   std_msgs
   message_generation
)
```
2 Расскомментировать блок **add_service_files** с заменой имен файлов srv
```
## Generate services in the 'srv' folder
add_service_files(
   FILES
   AddTwoInts.srv
 )
```
3 Расскоменнтировать блок **generate_messages**
```
## Generate added messages and services with any dependencies listed here
generate_messages(
   DEPENDENCIES
   std_msgs
)
```

Теперь нужно скомпилировать и установить новый тип сервиса
```
(trusty)user@ubuntu:~$ cd ~/catkin_ws/
(trusty)user@ubuntu:~/catkin_ws$ catkin_make install
```

### Код сервиса
Созданим в папке пакета **my_package** файл server.py
```
(trusty)user@ubuntu:~$ roscd my_package/scripts/
(trusty)user@ubuntu:~/catkin_ws/src/my_package/scripts$ nano server.py
```
следующего содержания
```python
#!/usr/bin/env python

from my_package.srv import *
import rospy

def handle_add_two_ints(req):
    print "Returning [%s + %s = %s]"%(req.a, req.b, (req.a + req.b))
    return AddTwoIntsResponse(req.a + req.b)

def add_two_ints_server():
    rospy.init_node('add_two_ints_server')
    s = rospy.Service('add_two_ints', AddTwoInts, handle_add_two_ints)
    print "Ready to add two ints."
    rospy.spin()

if __name__ == "__main__":
    add_two_ints_server()
```
Сделаем файл сервера исполняемым
```
(trusty)user@ubuntu:~/catkin_ws/src/my_package/scripts$ chmod +x server.py
```

### Код клиента сервиса
Созданим в папке пакета **my_package** файл server.py
```
(trusty)user@ubuntu:~$ roscd my_package/scripts/
(trusty)user@ubuntu:~/catkin_ws/src/my_package/scripts$ nano client.py
```
следующего содержания
```python
#!/usr/bin/env python

import rospy
from my_package.srv import *

def add_two_ints_client(x, y):
    rospy.wait_for_service('add_two_ints')
    try:
        add_two_ints = rospy.ServiceProxy('add_two_ints', AddTwoInts)
        resp1 = add_two_ints(x, y)
        return resp1.sum
    except rospy.ServiceException, e:
        print "Service call failed: %s" % e

def usage():
    return "%s [x y]" % sys.argv[0]

if __name__ == "__main__":
    if len(sys.argv) == 3:
        x = int(sys.argv[1])
        y = int(sys.argv[2])
    else:
        print usage()
        sys.exit(1)
    print "Requesting %s+%s" % (x, y)
    print "%s + %s = %s" % (x, y, add_two_ints_client(x, y))
```
Сделаем файл клиента исполняемым
```
(trusty)user@ubuntu:~/catkin_ws/src/my_package/scripts$ chmod +x client.py
```

Выполним сборку проекта
```
(trusty)user@ubuntu:~$ cd ~/catkin_ws/
(trusty)user@ubuntu:~/catkin_ws$ catkin_make
```

### Проверка работы
#### Запуск сервера
```python
(trusty)user@ubuntu:~$ rosrun my_package server.py 
Ready to add two ints.
```

#### Запуск клиента
```python
(trusty)user@ubuntu:~$ rosrun my_package client.py 
/home/user/catkin_ws/src/my_package/scripts/client.py [x y]
(trusty)user@ubuntu:~$ rosrun my_package client.py 1 2
Requesting 1+2
1 + 2 = 3
```
