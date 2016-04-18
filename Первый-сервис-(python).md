### Задача
Реализовать:

а) сервис, который будет принимать два целых числа и возращать их сумму

б) клиента, работающего с сервисом

### Код сервиса
Созданим в папке пакета **my_package** файл server.py
```
(trusty)user@ubuntu:~$ roscd my_package/scripts/
(trusty)user@ubuntu:~/catkin_ws/src/my_package/scripts$ nano server.py
```
следующего содержания
```python
#!/usr/bin/env python

from beginner_tutorials.srv import *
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

### Проверка работы

