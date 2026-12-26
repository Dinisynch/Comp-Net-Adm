# Лабораторная работа. Ansible и Caddy

## 1. Установка и настройка Ansible

### 1.1. Подготовка окружения

Работу я выполнял локально в Ubuntu 24.04.5 LTS под WSL 2. Управляющей и целевой машиной служил один экземпляр Ubuntu.

Перед установкой Ansible проверил версию Python, запущенную систему инициализации и доступность репозиториев Ubuntu.

```bash
pwd
cat /etc/os-release
python3 --version
ps -p 1 -o comm=
whoami
sudo apt update
```

![Рисунок 1. Проверка окружения Ubuntu в WSL 2](screenshots/image%201.png)

В системе установлен Python 3.12.3. Процесс с PID 1 — `systemd`, поэтому для управления службой Caddy можно использовать `systemctl`.

### 1.2. Установка Ansible

Для установки Ansible я создал виртуальное окружение Python в директории проекта. Так зависимости лабораторной работы хранятся отдельно от системных пакетов Ubuntu.

```bash
sudo apt install python3-pip python3-venv -y
python3 -m venv .venv
source .venv/bin/activate
python3 -m pip install --upgrade pip
python3 -m pip install ansible
```

### 1.3. Настройка Inventory

В [ansible.cfg](./ansible.cfg) указал путь к файлу со списком управляемых узлов.

```ini
[defaults]
inventory = inventory/hosts
```

В [inventory/hosts](./inventory/hosts) создал группу `my_servers` и добавил в неё локальный узел `local_server`.

```ini
[my_servers]
local_server ansible_host=localhost ansible_python_interpreter=/usr/bin/python3
```

При первом подключении Ansible автоматически выбрал Python из виртуального окружения и вывел предупреждение о возможной смене интерпретатора. Для выполнения модулей на целевом узле я явно указал системный Python. Сам Ansible по-прежнему запускается из `.venv`.

```bash
ansible --version
ansible-inventory --graph
```

![Рисунок 3. Конфигурационный файл Ansible и состав группы my_servers](screenshots/image%203.png)

### 1.4. Проверка подключения

Для проверки подключения использовал модуль `ping`. Параметр `-c local` позволяет выполнять команды непосредственно в Ubuntu без подключения по SSH.

```bash
ansible my_servers -m ping -c local
ansible my_servers -m setup -c local -a 'filter=ansible_distribution*'
```

![Рисунок 4. Проверка подключения и получение сведений об операционной системе](screenshots/image%204.png)

Ответ `pong` означает, что Ansible смог выполнить Python-модуль на целевом узле. Модуль `setup` собирает сведения о системе. С помощью фильтра я ограничил вывод данными о дистрибутиве и его версии.

### 1.5. Работа с файлом через Ad-hoc команды

В домашней директории пользователя я создал файл `test.txt` с текстом `test_file_content`. Для этого использовал модуль `shell`, поскольку команда содержит перенаправление вывода в файл.

```bash
ansible my_servers -c local -m shell -a 'echo test_file_content > $HOME/test.txt'
ls -l ~/test.txt
cat ~/test.txt
```

После проверки содержимого удалил файл с помощью модуля `file` и повторно выполнил `ls`.

```bash
ansible my_servers -c local -m file -a 'path=$HOME/test.txt state=absent'
ls -l ~/test.txt
```

![Рисунок 5. Создание, проверка и удаление test.txt](screenshots/image%205.png)

Сообщение `No such file or directory` при повторной проверке подтверждает удаление файла.

## 2. Самостоятельное задание № 1. Работа с файлом через Playbook

Последовательность действий из предыдущего пункта я перенёс в [file_operations.yml](./file_operations.yml). Перед удалением добавил изменение содержимого файла и повторное чтение, чтобы в выводе плейбука можно было сравнить обе версии текста.

| Этап | Действие |
| --- | --- |
| Создание | Модуль `copy` записывает в файл строку `test_file_content` |
| Проверка | Модуль `command` читает файл, а `debug` выводит результат |
| Изменение | Модуль `copy` заменяет текст на `updated_file_content`, после чего файл читается повторно |
| Удаление | Модуль `file` удаляет файл, а `stat` проверяет его отсутствие |

Результат каждой команды чтения я сохранял в переменную с помощью `register`. Для чтения указал `changed_when: false`, поскольку команда `cat` не меняет содержимое файла.

```bash
ansible-playbook file_operations.yml --syntax-check
ansible-playbook file_operations.yml
```

![Рисунок 7. Проверка удаления файла и итог выполнения плейбука](screenshots/image%207.png)

Выполнены все 9 задач. В итоговой статистике `changed=3` соответствует созданию, изменению и удалению файла. После удаления условие `not file_status.stat.exists` выполнилось, и Ansible вывел сообщение `File successfully deleted`.

## 3. Установка Caddy с помощью роли Ansible

### 3.1. Создание роли

Для установки и дальнейшей настройки веб-сервера я создал роль `caddy_deploy`.

```bash
mkdir -p roles
cd roles
ansible-galaxy init caddy_deploy
cd ..
tree roles
```

![Рисунок 8. Структура роли после выполнения ansible-galaxy init](screenshots/image%208.png)

Задачи установки и настройки я разместил в [tasks/main.yml](./roles/caddy_deploy/tasks/main.yml). Основной плейбук [caddy_deploy.yml](./caddy_deploy.yml) определяет группу узлов, способ подключения и роль, которую необходимо выполнить.

```yaml
---
- name: Install and configure Caddy webserver
  hosts: my_servers
  connection: local
  become: true

  roles:
    - caddy_deploy
```

Параметр `become: true` позволяет устанавливать пакеты, изменять файлы в системных директориях и управлять службой Caddy с повышенными привилегиями.

### 3.2. Установка и запуск веб-сервера

В роли я описал установку зависимостей, загрузку открытого GPG-ключа и подключение стабильного репозитория Caddy. После обновления списка пакетов модуль `apt` устанавливает Caddy, а `systemd_service` запускает службу и включает её автозапуск.

```bash
ansible-playbook caddy_deploy.yml --syntax-check
ansible-playbook caddy_deploy.yml -K
```

Ключ `-K` используется для запроса пароля `sudo` при запуске плейбука.

![Рисунок 9. Установка и запуск Caddy через Ansible](screenshots/image%209.png)

### 3.3. Проверка стандартной страницы

После установки проверил версию веб-сервера, состояние службы и заголовки HTTP-ответа.

```bash
caddy version
systemctl status caddy --no-pager
```

![Рисунок 10. Версия Caddy, состояние службы и ответ сервера](screenshots/image%2010.png)

В браузере Windows открыл стандартную страницу Caddy. На этом этапе сервер отдавал файлы из стандартной директории и принимал запросы по HTTP.

![Рисунок 11. Стандартная страница Caddy](screenshots/image%2011.png)

## 4. Настройка Caddy и самостоятельное задание № 2а

### 4.1. Подготовка переменных и шаблона Jinja2

Для локального варианта работы я использовал доменное имя `lab3.localhost`. Публичный домен на DuckDNS не регистрировал. Сертификат для сайта выпускает внутренний центр сертификации Caddy.

В [vars/main.yml](./roles/caddy_deploy/vars/main.yml) вынес имя сайта, путь к его файлам и параметры журнала запросов.

```yaml
domain_name: lab3.localhost
site_root: /var/www/lab3

log:
  file: /var/log/caddy/access.log
  level: INFO
```

Для генерации конфигурации создал шаблон [Caddyfile.j2](./roles/caddy_deploy/templates/Caddyfile.j2). При выполнении роли модуль `template` подставляет значения переменных и сохраняет результат в `/etc/caddy/Caddyfile`.

```jinja2
{{ domain_name }} {
    tls internal
    root * {{ site_root }}
    file_server

    encode zstd gzip

    header {
        X-Lab-Number "3"
        X-Content-Type-Options "nosniff"
        X-Frame-Options "SAMEORIGIN"
    }

    log {
        output file {{ log.file }}
        format json
        level {{ log.level }}
    }
}
```

### 4.2. Замена стандартной страницы и расширение конфигурации

В рамках задания № 2а я подготовил собственную страницу [index.html](./roles/caddy_deploy/files/index.html) с информацией об окружении. В роль добавил создание директории `/var/www/lab3` и копирование в неё HTML-файла.

Дополнительно настроил сжатие ответов с помощью Zstandard и gzip, запись запросов в формате JSON и три HTTP-заголовка.

| Заголовок | Назначение |
| --- | --- |
| `X-Lab-Number: 3` | Позволяет по ответу сервера проверить, что применяется моя конфигурация |
| `X-Content-Type-Options: nosniff` | Запрещает браузеру подменять объявленный MIME-тип при загрузке скриптов и стилей |
| `X-Frame-Options: SAMEORIGIN` | Разрешает встраивание страницы во фрейм только в пределах того же источника |

В [handlers/main.yml](./roles/caddy_deploy/handlers/main.yml) создал обработчик `Reload Caddy`. При изменении конфигурации задача отправляет ему уведомление через `notify`. В конце выполнения плейбука обработчик применяет новую конфигурацию без полной остановки службы.

![Рисунок 12. Структура проекта после добавления шаблона и HTML-страницы](screenshots/image%2012.png)

### 4.3. Ошибка при применении конфигурации

При повторном запуске плейбука Ansible выполнил 10 задач, но обработчик `Reload Caddy` завершился с ошибкой.

![Рисунок 13. Ошибка обработчика Reload Caddy](screenshots/image%2013.png)

Для выяснения причины я просмотрел последние записи журнала службы.

```bash
sudo journalctl -u caddy -n 40 --no-pager
```

![Рисунок 14. Отказ в доступе к файлу access.log в журнале Caddy](screenshots/image%2014.png)

В журнале появилась строка `open /var/log/caddy/access.log: permission denied`. Служба Caddy не могла открыть файл для записи. В роли я задал владельца директории журнала, но отдельно не настроил права на сам файл.

В [tasks/main.yml](./roles/caddy_deploy/tasks/main.yml) после создания директории добавил задачу, которая назначает пользователя `caddy` владельцем файла и предоставляет ему права на чтение и запись.

```yaml
- name: Create Caddy access log file
  ansible.builtin.file:
    path: "{{ log.file }}"
    state: touch
    owner: caddy
    group: caddy
    mode: '0640'
    modification_time: preserve
    access_time: preserve
  notify: Reload Caddy
```

Значение `preserve` сохраняет временные метки существующего файла. Благодаря этому повторный запуск роли не вызывает обработчик только из-за обновления времени доступа или изменения файла.

После исправления прав я повторно запустил плейбук.

```bash
ansible-playbook caddy_deploy.yml -K
```

![Рисунок 15. Применение конфигурации после исправления прав доступа](screenshots/image%2015.png)

## 5. Проверка работы веб-сервера

### 5.1. HTTPS и перенаправление запросов

Для проверки отправил два запроса к одному и тому же сайту по разным протоколам.

```bash
curl -kI https://lab3.localhost
curl -I http://lab3.localhost
```

![Рисунок 16. Ответ HTTPS и перенаправление с HTTP на HTTPS](screenshots/image%2016.png)

На запрос по HTTPS сервер вернул `HTTP/2 200`. В ответе присутствуют все три заголовка, заданные в шаблоне. По заголовку `X-Lab-Number: 3` видно, что Caddy применил новую конфигурацию.

На запрос по HTTP сервер ответил `308 Permanent Redirect`. В заголовке `Location` указан адрес `https://lab3.localhost/`. Таким образом, при обращении по HTTP клиент получает указание повторить запрос по HTTPS.

### 5.2. Проверка сертификата и страницы в Windows

В первом запросе ключ `-k` отключал проверку сертификата. Для отдельной проверки доверия в Windows используется корневой сертификат локального центра Caddy. В Ubuntu он расположен в `/var/lib/caddy/.local/share/caddy/pki/authorities/local/root.crt`.

![Рисунок 17. Собственная HTML-страница в браузере Windows](screenshots/image%2017.png)


### 5.3. Журнал запросов и повторный запуск роли

Для проверки логирования после открытия страницы используется последняя запись из `access.log`. Из JSON можно выбрать метод запроса, имя узла, путь, протокол, код ответа и время обработки.

```bash
sudo tail -n 1 /var/log/caddy/access.log | jq '{
  method: .request.method,
  host: .request.host,
  uri: .request.uri,
  protocol: .request.proto,
  status: .status,
  size: .size,
  duration: .duration
}'
```

![Рисунок 19. Запись о запросе к сайту в access.log](screenshots/image%2019.png)

Для проверки идемпотентности роли достаточно повторно запустить плейбук без изменения переменных, шаблона и HTML-страницы.

```bash
ansible-playbook caddy_deploy.yml -K
```

![Рисунок 20. Повторный запуск роли Caddy без изменения исходных файлов](screenshots/image%2020.png)

Критерий успешной проверки — `changed=0` и `failed=0`. В отличие от первого плейбука, который каждый раз создаёт и удаляет тестовый файл, роль Caddy должна сохранять уже настроенное состояние сервера.
  