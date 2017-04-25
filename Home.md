# Добро пожаловать в вики команды **Лавразия**!

## Как начать работу
 * Сделайте форк
 * `git clone https://github.com/<your_name>/team3.git`
 * `cd team3`
 * `npm i`
 * добавьте в файл `.env` в корне проекта все обязательные переменные окружения из конфигурационного файла [env.js](https://github.com/urfu-2016/team3/blob/master/configs/env.js)
 * `npm run dev` (запускается `webpack watcher` и сервер `nodemon`)
 * `npm run build && npm start` (`npm start == node .`)
 * Приложение определяет режим запуска *production/development* на основе переменной окружения `NODE_ENV`. Причем значение **всегда** сравнивается с `'production'`.
