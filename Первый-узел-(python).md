Создадим первый тестовый узел ROS, реализующий функции Издателя (Publisher) и Подписчика (Subscriber) на языке Python. Можно использовать C++, но Python проще и удобней. 

### Реализация функции Издатель (publisher)
Перейдем в директории пакета **my_package**, созданного в предыдущих главах.
```
roscd my_package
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
```