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

Заполним файл robot1.urdf данными

```xml
<?xml version="1.0"?>
<!-- Название робота -->
<robot name="Robot1">

	<!--  Элементы -->
	<!--  Элемент 1 -->
	<link name="base_link">
		<visual>
			<geometry>
				<box size="0.2 .3 .1"/>
			</geometry>
			<origin rpy="0 0 0" xyz="0 0 0.05"/>
			<material name="white">
				<color rgba="1 1 1 1"/>
			</material>
		</visual>
	</link>
	<!--  Элемент 2 -->
	<link name="wheel_1">
		<visual>
			<geometry>
				<cylinder length="0.05" radius="0.05"/>
			</geometry>
			<origin rpy="0 1.5 0" xyz="0.1 0.1 0"/>
			<material name="black">
				<color rgba="0 0 0 1"/>
			</material>
		</visual>
	</link>
	<!--  Элемент 3 -->
	<link name="wheel_2">
		<visual>
			<geometry>
				<cylinder length="0.05" radius="0.05"/>
			</geometry>
			<origin rpy="0 1.5 0" xyz="-0.1 0.1 0"/>
			<material name="black"/>
		</visual>
	</link>
	<!--  Элемент 4 -->
	<link name="wheel_3">
		<visual>
			<geometry>
				<cylinder length="0.05" radius="0.05"/>
			</geometry>
			<origin rpy="0 1.5 0" xyz="0.1 -0.1 0"/>
			<material name="black"/>
		</visual>
	</link>
	<!--  Элемент 5 -->
	<link name="wheel_4">
		<visual>
			<geometry>
				<cylinder length="0.05" radius="0.05"/>
			</geometry>
			<origin rpy="0 1.5 0" xyz="-0.1 -0.1 0"/>
			<material name="black"/>
		</visual>
	</link>

	<!--  Сочленение 1 -->
	<joint name="base_to_wheel1" type="fixed">
		<parent link="base_link"/>
		<child link="wheel_1"/>
		<origin xyz="0 0 0"/>
	</joint>
	<!--  Сочленение 2 -->
	<joint name="base_to_wheel2" type="fixed">
		<parent link="base_link"/>
		<child link="wheel_2"/>
		<origin xyz="0 0 0"/>
	</joint>
	<!--  Сочленение 3 -->
	<joint name="base_to_wheel3" type="fixed">
		<parent link="base_link"/>
		<child link="wheel_3"/>
		<origin xyz="0 0 0"/>
	</joint>
	<!--  Сочленение 4 -->
	<joint name="base_to_wheel4" type="fixed">
		<parent link="base_link"/>
		<child link="wheel_4"/>
		<origin xyz="0 0 0"/>
	</joint>
</robot>
```

Заполним файл display.launch данными
```xml
<?xml version="1.0"?>
<launch>
	<arg name="model"/>
	<arg default="False" name="gui"/>
	<param name="robot_description" textfile="$(arg model)"/>
	<param name="use_gui" value="$(arg gui)"/>
	<node name="joint_state_publisher" pkg="joint_state_publisher" type="joint_state_publisher"/>
	<node name="robot_state_publisher" pkg="robot_state_publisher" type="state_publisher"/>
</launch>
```