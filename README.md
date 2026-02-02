Распознавание речи в браузере с помощью модели [whisper-tiny](https://huggingface.co/Xenova/whisper-tiny) от Xenova (подключена локально) и [Transformers.js](https://github.com/xenova/transformers.js)

[Оригинальный ридмик от разработчиков](OLD_README.md) с описанием программы:

# Запуск на сервере с Debian 13**

Эта инструкция поможет вам развернуть whisper-web на сервере под управлением Debian 13. 
Оригинальный Readme с описание программы от разработчиков

## Требования
- Сервер с Debian 13
- Доступ от имени пользователя с правами sudo
- Минимум 2 ГБ RAM (рекомендуется 4+ ГБ для комфортной работы)
- Node.js ≥ 18
- npm или yarn

## Установка зависимостей
1. Обновите систему:
```bash
sudo apt update && sudo apt upgrade -y
```
2. Установите Node.js и npm (если ещё не установлены):
```bash
sudo apt install -y curl
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
node --version  # должен быть >= v18.x
npm --version
```
3. (Опционально) Установите git, если его нет:
```bash
sudo apt install -y git
```

## Развертывание приложения
1. Добавьте файлы модели в проект
```bash
git clone https://github.com/Nathalie-mac/whisper-web.git
cd whisper-web
mkdir -p public/models
7z x whisper-tiny.7z -opublic/models #whisper-tiny.7z ваш архив с моделью
```
**После распаковки архива структура папок должна выглядеть так:**
![img.png](img.png)

Запустите приложение из корня проекта:
```bash
npm install
npm run dev
```
2. Создайте конфиг для сайта:
```bash
sudo nano /etc/nginx/sites-available/whisper-web
```
Пример содержимого сайта:
```nginx
server {
    listen 80;
    server_name your-domain.com;  # или IP-адрес, или оставить пустым

    location / {
        proxy_pass http://127.0.0.1:5173;  # ваше приложение
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```
Активируйте конфиг:

```bash
sudo ln -s /etc/nginx/sites-available/whisper-web /etc/nginx/sites-enabled/
sudo nginx -t          # проверить конфигурацию
sudo systemctl reload nginx
```

3.  Откройте порты в фаерволе
Если используется ufw:
```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp  # если будете делать HTTPS
```
4. Опционально: HTTPS через Let's Encrypt
```bash
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d your-domain.com
```
Это автоматически обновит конфиг Nginx и добавит SSL.
