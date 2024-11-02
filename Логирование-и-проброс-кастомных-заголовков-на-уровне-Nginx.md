## Задача
- добавить в заголовки http запроса кастомный заголовок Session-Hash, Task-Hash, Task-Name
- на уровне Nginx поймать эти заголовки и записать лог с ними (могут быть не все заголовки) и другие данные 
- когда пойдет ответ на этот запрос, надо записать эти же заголовки в логи и пробросить их дальше



## Решение
**Nginx** может захватывать кастомные заголовки HTTP и записывать их в логи, а также добавлять эти заголовки в ответ на запрос. Для этого вам нужно будет использовать директивы Nginx для настройки логирования и обработки заголовков.

Вот шаги, которые помогут вам реализовать вашу задачу:

### 1. Запись кастомных заголовков в логи

Для начала вам нужно настроить формат логов, чтобы включить ваши кастомные заголовки. Вы можете добавить следующие строки в ваш конфигурационный файл Nginx (обычно это `nginx.conf` или файл конфигурации вашего сайта в папке `sites-available`):

```nginx
http {
    log_format custom '$remote_addr - $remote_user [$time_local] "$request" '
                     '$status $body_bytes_sent "$http_referer" '
                     '"$http_user_agent" "$http_session_hash" "$http_task_hash" "$http_task_name"';
    
    access_log /var/log/nginx/access.log custom;

    # Остальная конфигурация...
}
```

### 2. Добавление заголовков в ответ

Чтобы добавить кастомные заголовки в ответ на запрос, вы можете использовать директиву `add_header`. Это можно сделать в блоке `server` или `location`:

```nginx
server {
    listen 80;
    server_name your_domain.com;

    location / {
        add_header Session-Hash $http_session_hash;
        add_header Task-Hash $http_task_hash;
        add_header Task-Name $http_task_name;

        # Остальная конфигурация...
    }
}
```

### 3. Пример полной конфигурации

Ваша конфигурация может выглядеть примерно так:

```nginx
http {
    log_format custom '$remote_addr - $remote_user [$time_local] "$request" '
                     '$status $body_bytes_sent "$http_referer" '
                     '"$http_user_agent" "$http_session_hash" "$http_task_hash" "$http_task_name"';
    
    access_log /var/log/nginx/access.log custom;

    server {
        listen 80;
        server_name your_domain.com;

        location / {
            add_header Session-Hash $http_session_hash;
            add_header Task-Hash $http_task_hash;
            add_header Task-Name $http_task_name;

            # Обработка запроса...
        }
    }
}
```

### 4. Перезагрузка Nginx

После внесения изменений в конфигурационный файл не забудьте проверить конфигурацию на ошибки с по

мощью команды:

```bash
nginx -t
```

Если все в порядке, перезагрузите Nginx, чтобы изменения вступили в силу:

```bash
sudo systemctl reload nginx
```

### Примечание

- **Замена заголовков**: Если заголовки не существуют в запросе, в логах они будут отображаться как `-`. Это нормальное поведение.
- **Безопасность**: Убедитесь, что вы не записываете чувствительные данные в логи, так как это может привести к угрозам безопасности.

Теперь Nginx будет записывать ваши кастомные заголовки в логи и добавлять их в ответ на запросы.