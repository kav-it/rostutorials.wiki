В [[Элементы]] дано определение сервисов.

Пример: просмотр списка сервисов
```shell
(trusty)user@ubuntu:~$ rosservice list
/rosout/get_loggers
/rosout/set_logger_level
(trusty)user@ubuntu:~$ rosservice type /rosout/get_loggers 
roscpp/GetLoggers
```
