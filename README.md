# Домашнее задание к занятию "`ELK`" - `Некрасов Александр`

---

### Задание 1. Elasticsearch
Установите и запустите Elasticsearch, после чего поменяйте параметр cluster_name на случайный.

`Приведите скриншот команды 'curl -X GET 'localhost:9200/_cluster/health?pretty', сделанной на сервере с установленным Elasticsearch. Где будет виден нестандартный cluster_name.`

### Решение 1.
![Screenshot_1.png](img/Screenshot_1.png)


---

### Задание 2. Kibana
Установите и запустите Kibana.

`Приведите скриншот интерфейса Kibana на странице http://<ip вашего сервера>:5601/app/dev_tools#/console, где будет выполнен запрос GET /_cluster/health?pretty.`

### Решение 2.
![Screenshot_2.png](img/Screenshot_2.png)

---

### Задание 3. Logstash
Установите и запустите Logstash и Nginx. С помощью Logstash отправьте access-лог Nginx в Elasticsearch.

`Приведите скриншот интерфейса Kibana, на котором видны логи Nginx.`

### Решение 3.
![Screenshot_3.png](img/Screenshot_3.png)
![Screenshot_4.png](img/Screenshot_4.png)
![Screenshot_5.png](img/Screenshot_5.png)
---

### Задание 4. Filebeat.
Установите и запустите Filebeat. Переключите поставку логов Nginx с Logstash на Filebeat.

`Приведите скриншот интерфейса Kibana, на котором видны логи Nginx, которые были отправлены через Filebeat.`

### Решение 4.
![Screenshot_6.png](img/Screenshot_6.png)

---
