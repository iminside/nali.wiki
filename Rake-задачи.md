Для просмотра списка всех доступных задач, выполните в терминале команду
```
$ bundle exec rake --tasks
```
#### Компиляция клиентских файлов для production окружения
```
$ bundle exec rake client:compile
```
эта команда соберет 

* все Ваши javascript-файлы в `public/client/application.js`
* все Ваши stylesheets-файлы в `public/client/application.css`
* все Ваши html-шаблоны в `public/index.html`

что позволит в production окружении отдавать их уже готовыми. 
Для того, чтобы скомпилировать клиентские файлы для production окружения, находясь при этом в окружении development, необходимо явно задать это окружение в вызове команды

```
$ bundle exec rake client:compile RACK_ENV=production
```

#### Удаление скомпилированных клиентских файлов
```
$ bundle exec rake client:clean
```

#### Очистка закешированных клиентских файлов
```
$ bundle exec rake client:cache:clean
```
команда очистит папку `tmp`. Данная процедура бывает необходима при удалении/переименовании клиентских файлов (видов, моделей...).

#### Создание базы данных 
```
$ bundle exec rake db:create
```
#### Создание миграции базы данных 
```
$ bundle exec rake db:create_migration NAME=create_users
```
#### Удаление базы данных 
```
$ bundle exec rake db:drop
```
#### Версия базы данных 
```
$ bundle exec rake db:version
```