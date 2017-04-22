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

## Работа с Heroku
Вся работа с Heroku сводится к тому, что нужно работать в обычном режиме.
 * При коммите в мастер, Heroku автоматически задеплоит новую версию.
 * При открытии *Pull request*, нужно зайти в pipeline в Heroku и нажать на кнопку создания приложения (*Review app*).
 * После создания *Review app* в *Pull request* появится сообщение о том, что приложение развернуто со ссылкой на это приложение.
 * При каждом коммите в *Pull request* с активным *Review app*, это *Review app* автоматически обновляется
 * *Review app* остается активным до 5 дней бездействия в *Pull request*, затем приложение удаляется.
 * После закрытия *Pull request* *Review app* удаляется автоматически