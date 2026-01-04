# Todo Application

Простое веб-приложение для управления задачами, построенное на Spring Boot.

## Возможности

- ✅ Создание новых задач
- ✏️ Редактирование существующих задач
- ✅ Отметка задач как выполненных/невыполненных
- 🗑️ Удаление задач
- 📅 Автоматическое отслеживание даты создания и обновления

## Технологии

- **Spring Boot** - фреймворк для Java приложений
- **Spring Data JPA** - для работы с базой данных
- **H2 Database** - встроенная база данных (в памяти)
- **Thymeleaf** - шаблонизатор для HTML
- **Gradle** - система сборки

## Локальный запуск

### Требования

- Java 17 или выше
- Gradle (или используйте gradlew wrapper)

### Запуск приложения

1. Клонируйте репозиторий или перейдите в директорию проекта
2. Запустите приложение:

```bash
./gradlew bootRun
```

Или на Windows:

```bash
gradlew.bat bootRun
```

3. Откройте браузер и перейдите по адресу: `http://localhost:8080`

4. Для доступа к консоли H2 Database: `http://localhost:8080/h2-console`
   - JDBC URL: `jdbc:h2:mem:tododb`
   - Username: `sa`
   - Password: (оставьте пустым)

## Развертывание на Ubuntu

### 1. Подготовка сервера

```bash
# Обновление системы
sudo apt update
sudo apt upgrade -y

# Установка Java 17
sudo apt install openjdk-17-jdk -y

# Проверка версии Java
java -version
```

### 2. Сборка приложения

На вашей локальной машине или на сервере:

```bash
# Сборка JAR файла
./gradlew build

# JAR файл будет создан в: build/libs/todo-0.0.1-SNAPSHOT.jar
```

### 3. Запуск на Ubuntu

#### Вариант 1: Запуск напрямую

```bash
# Перейдите в директорию с JAR файлом
cd build/libs

# Запустите приложение
java -jar todo-0.0.1-SNAPSHOT.jar
```

#### Вариант 2: Создание systemd сервиса (рекомендуется)

1. Создайте файл сервиса:

```bash
sudo nano /etc/systemd/system/todo.service
```

2. Добавьте следующее содержимое:

```ini
[Unit]
Description=Todo Application
After=network.target

[Service]
Type=simple
User=your-username
WorkingDirectory=/path/to/your/app
ExecStart=/usr/bin/java -jar /path/to/your/app/build/libs/todo-0.0.1-SNAPSHOT.jar
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

3. Замените:
   - `your-username` на ваше имя пользователя
   - `/path/to/your/app` на полный путь к вашему приложению

4. Запустите сервис:

```bash
# Перезагрузите systemd
sudo systemctl daemon-reload

# Включите автозапуск
sudo systemctl enable todo.service

# Запустите сервис
sudo systemctl start todo.service

# Проверьте статус
sudo systemctl status todo.service
```

### 4. Настройка файрвола (если нужно)

```bash
# Разрешить порт 8080
sudo ufw allow 8080/tcp

# Или если используете другой порт, замените 8080 на нужный
```

### 5. Настройка Nginx как обратного прокси (опционально)

Если хотите использовать домен и HTTPS:

1. Установите Nginx:

```bash
sudo apt install nginx -y
```

2. Создайте конфигурацию:

```bash
sudo nano /etc/nginx/sites-available/todo
```

3. Добавьте конфигурацию:

```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://localhost:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

4. Включите конфигурацию:

```bash
sudo ln -s /etc/nginx/sites-available/todo /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

## Изменение порта

Чтобы изменить порт приложения, отредактируйте `src/main/resources/application.properties`:

```properties
server.port=8080
```

## Использование PostgreSQL вместо H2 (для продакшена)

Для продакшена рекомендуется использовать PostgreSQL:

1. Добавьте зависимость в `build.gradle`:

```gradle
runtimeOnly 'org.postgresql:postgresql'
```

2. Обновите `application.properties`:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/tododb
spring.datasource.username=your-username
spring.datasource.password=your-password
spring.jpa.hibernate.ddl-auto=update
spring.jpa.database-platform=org.hibernate.dialect.PostgreSQLDialect
```

3. Установите PostgreSQL на Ubuntu:

```bash
sudo apt install postgresql postgresql-contrib -y
sudo -u postgres createdb tododb
sudo -u postgres createuser -P your-username
```

## Структура проекта

```
src/
├── main/
│   ├── java/
│   │   └── com/gulim/todo/
│   │       ├── ToDoApplication.java      # Главный класс приложения
│   │       ├── controller/
│   │       │   └── TodoController.java   # REST контроллер
│   │       ├── model/
│   │       │   └── Todo.java             # Модель данных
│   │       ├── repository/
│   │       │   └── TodoRepository.java   # Репозиторий JPA
│   │       └── service/
│   │           └── TodoService.java      # Бизнес-логика
│   └── resources/
│       ├── application.properties        # Конфигурация
│       └── templates/
│           └── index.html                # HTML шаблон
└── test/
    └── java/
        └── com/gulim/todo/
            └── ToDoApplicationTests.java
```

## Лицензия

Этот проект создан для демонстрационных целей.

