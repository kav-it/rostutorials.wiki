Создадим в директории: /home/user/catkin_ws/src/my_package директории:
```
(trusty)user@ubuntu:~/catkin_ws/src/my_package$ tree
.
|-- CMakeLists.txt
|-- include
|   `-- my_package
|-- package.xml
|-- robot1_description                  <--- директория описания 3D-модели 
|   |-- launch
|   |   `-- display.launch              <--- Запуск просмотра модели в RVIZ
|   `-- urdf
|       `-- robot1.urdf                 <--- 3D-модель (формат URDF)
|-- scripts
|   |-- client.py
|   |-- listener.py
|   |-- server.py
|   `-- talker.py
|-- src
`-- srv
    `-- AddTwoInts.srv
  
```