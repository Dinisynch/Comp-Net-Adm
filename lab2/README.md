# Лабораторная работа. Мониторинг и логирование Nextcloud

## 1. Логирование

### 1.1. Подготовка окружения

В [docker-compose.yml](./docker-compose.yml) я описал шесть сервисов. Вместо Promtail для чтения логов использовал Grafana Alloy. Функции Zabbix разделил между двумя сервисами. Blackbox Exporter проверяет Nextcloud по HTTP, а Prometheus собирает и хранит результаты проверок.

| Сервис | Назначение | Порт на компьютере |
| --- | --- | --- |
| Nextcloud | Тестовое приложение | 8080 |
| Grafana Alloy | Чтение файла логов и отправка записей в Loki | Не опубликован |
| Loki | Хранение и поиск логов | 3100 |
| Prometheus | Сбор и хранение метрик | 9090 |
| Blackbox Exporter | Проверка HTTP-ответа Nextcloud | 9115 |
| Grafana | Отображение метрик и логов | 3000 |

Для Nextcloud и Alloy подключил общий том `nc-data`. Nextcloud записывает события в `/var/www/html/data/nextcloud.log`. В контейнере Alloy тот же файл доступен по пути `/opt/nc_data/nextcloud.log` только для чтения.

В [config.alloy](./config.alloy) настроил три компонента. `local.file_match` находит файлы по маске `/opt/nc_data/*.log` и присваивает им метку `job="nextcloud_logs"`. Затем `loki.source.file` читает новые строки, а `loki.write` отправляет их на `http://loki:3100/loki/api/v1/push`.

Запустил первую группу контейнеров и проверил их состояние.

```powershell
docker compose up -d nextcloud loki alloy grafana
docker compose ps -a
```

![01. Состояние контейнеров Nextcloud, Loki, Alloy и Grafana](screenshots/image%201.png)

### 1.2. Проверка сбора логов

Открыл Nextcloud, создал учётную запись администратора и завершил установку. Затем проверил последние пять записей в журнале приложения.

```powershell
docker exec -it nextcloud tail -n 5 /var/www/html/data/nextcloud.log
```

![02. Последние записи в nextcloud.log](screenshots/image%202.png)

Чтобы проверить, обнаружил ли Alloy файл, отфильтровал вывод по его имени.

```powershell
docker logs alloy 2>&1 | Select-String "nextcloud.log"
```

Сообщение `tail routine: started` показало, что Alloy начал отслеживать файл. В строке `Seeked` указаны `Offset:0` и `Whence:0` — чтение началось с начала файла.

![03. Alloy начал чтение nextcloud.log](screenshots/image%203.png)

Затем запросил значения метки job в Loki. В ответе получил `status: success` и значение `nextcloud_logs`. Таким образом, поток логов появился в Loki.

![04. Метка nextcloud_logs в ответе Loki](screenshots/image%204.png)

## 2. Мониторинг

### 2.1. Настройка проверки Nextcloud

По условию работы состояние приложения определяется по полю `maintenance` в ответе `/status.php`. Значение `true` означает, что включён режим технического обслуживания.

В [blackbox.yml](./blackbox.yml) создал модуль `nextcloud_http`. Он отправляет GET-запрос и ожидает в течение пяти секунд ответ с кодом 200 и значением `false` в поле `maintenance`.

```yaml
modules:
  nextcloud_http:
    prober: http
    timeout: 5s
    http:
      method: GET
      valid_status_codes: [200]
      preferred_ip_protocol: ip4
      fail_if_body_not_matches_regexp:
        - '"maintenance"\s*:\s*false'
```

В [prometheus.yml](./prometheus.yml) задал интервал сбора метрик 15 секунд. В разделе `relabel_configs` передал адрес `http://nextcloud/status.php` в параметр `target` и сохранил его в метке `instance`. Сам запрос Prometheus отправляет на `blackbox-exporter:9115/probe`.

Запустил оставшиеся сервисы.

```powershell
docker compose up -d
docker compose ps -a
```

### 2.2. Ошибка при первой проверке

При первом запросе Blackbox Exporter получил `probe_http_status_code 400` и `probe_success 0`. Экспортер смог установить соединение, но Nextcloud отклонил запрос.

![05. Первая проверка завершилась с HTTP 400](screenshots/image%205.png)

Из браузера я обращался к приложению через `localhost:8080`, а внутри сети Docker экспортер использовал имя `nextcloud`. Проверил список доверенных доменов и добавил внутреннее имя контейнера под свободным индексом.

```powershell
docker exec -u www-data nextcloud php occ config:system:get trusted_domains
docker exec -u www-data nextcloud php occ config:system:set trusted_domains 1 --value=nextcloud
```

Для отдельной проверки ответа приложения использовал команду:

```powershell
curl.exe http://localhost:8080/status.php
```

![06. Ответ Nextcloud с выключенным режимом обслуживания](screenshots/image%206.png)

После изменения настроек повторная проверка прошла успешно. На странице Targets проверил, что Prometheus получает данные от экспортера.

![07. Задача nextcloud в разделе Targets](screenshots/image%207.png)

В интерфейсе Prometheus выполнил запрос:

```promql
probe_success{job="nextcloud"}
```

Получил значение `1`. В отличие от статуса `UP` на странице Targets, эта метрика показывает результат проверки самого Nextcloud.

![08. Успешная проверка Nextcloud в Prometheus](screenshots/image%208.png)

### 2.3. Проверка режима технического обслуживания

Чтобы проверить реакцию мониторинга, включил режим обслуживания через консольную утилиту Nextcloud.

```powershell
docker exec -u www-data nextcloud php occ maintenance:mode --on
```

Дождался нескольких проверок и вернул приложение в рабочий режим.

```powershell
docker exec -u www-data nextcloud php occ maintenance:mode --off
```

На графике `probe_success` видно, как значение изменилось с 1 на 0 и после отключения режима обслуживания вернулось к 1.

![09. Изменение probe_success во время эксперимента](screenshots/image%209.png)

## 3. Визуализация в Grafana

### 3.1. Подключение источников данных

В Grafana открыл **Connections → Data sources → Add data source**. Для Loki указал адрес `http://loki:3100`, для Prometheus — `http://prometheus:9090`. Использовал имена сервисов, поскольку Grafana обращается к ним из сети Docker. Для каждого подключения выполнил **Save & test**.

![10. Проверка подключения Loki](screenshots/image%2010.png)

![11. Проверка подключения Prometheus](screenshots/image%2011.png)

### 3.2. Запросы в Explore

В разделе **Explore** выбрал Loki и вывел все записи Nextcloud с помощью LogQL.

```logql
{job="nextcloud_logs"}
```

![12. Записи Nextcloud в Grafana Explore](screenshots/image%2012.png)

Для поиска неудачных попыток входа добавил фильтр по тексту сообщения.

```logql
{job="nextcloud_logs"} |= "Login failed"
```

Затем выбрал Prometheus и с помощью PromQL проверил, какую долю успешных проверок за последний час зафиксировал экспортер.

```promql
avg_over_time(probe_success{job="nextcloud"}[1h]) * 100
```

Успешная проверка даёт 1, неуспешная — 0. Поэтому среднее значение, умноженное на 100, показывает процент успешных проверок среди полученных измерений. Пропущенные измерения в расчёт не входят.

![13. Процент успешных проверок в Grafana Explore](screenshots/image%2013.png)

### 3.3. Создание дашборда

По примеру из методички разместил на одном дашборде **Nextcloud Monitoring** две панели.

Для верхней панели **Nextcloud status** выбрал визуализацию **Stat** и запрос `probe_success{job="nextcloud"}` в режиме **Instant**. В разделе **Value mappings** настроил подписи и цвета.

| Значение | Текст на панели | Цвет фона |
| --- | --- | --- |
| 1 | Nextcloud is: HEALTHY | Зелёный |
| 0 | Nextcloud is: UNHEALTHY | Красный |

Для нижней панели **Nextcloud logs** выбрал визуализацию **Table** и запрос `{job="nextcloud_logs"}`. Оставил столбец `Line` с исходными записями приложения.

В рабочем режиме верхняя панель показывает зелёную плашку, а под ней видны записи журнала.

![14. Дашборд Nextcloud в рабочем режиме](screenshots/image%2014.png)

Повторно включил режим обслуживания. После очередной проверки цвет панели изменился на красный, а надпись — на **UNHEALTHY**. После эксперимента отключил режим обслуживания.

![15. Дашборд Nextcloud в режиме обслуживания](screenshots/image%2015.png)

## 4. Ответы на контрольные вопросы

### 1. Чем SLO отличается от SLA?

SLO — целевое значение показателя качества сервиса. Например, команда ставит цель обеспечить доступность 99,9% за месяц. SLA — соглашение с клиентом, в котором закреплены обязательства по уровню обслуживания и возможные последствия их нарушения. Например, если доступность упадёт ниже оговорённого уровня, клиент получит компенсацию.

### 2. Чем отличается инкрементальный бэкап от дифференциального?

Инкрементальная копия содержит изменения с момента последнего резервного копирования, а дифференциальная — с момента последней полной копии.
То есть для восстановления данных при инкрементальном резервном копировании необходимы последняя полная копия и все последующие инкрементальные копии, а при дифференциальном — последняя полная копия и последняя дифференциальная.

### 3. В чём разница между мониторингом и observability?

Мониторинг отслеживает заданные показатели и помогает заметить отклонение. Observability (наблюдаемость) — свойство системы, которое позволяет по её внешним данным разобраться, что происходит внутри и почему возникла проблема.

В этой работе значение `probe_success = 0` показало, что проверка не прошла. Чтобы понять причину, я посмотрел HTTP-код ответа, проверил адрес запроса и настройки доверенных доменов. По одной красной плашке отличить ошибку конфигурации от планового обслуживания было бы невозможно.
