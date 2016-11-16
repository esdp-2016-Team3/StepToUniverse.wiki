1) Первая часть сделана по раздатке https://docs.google.com/document/d/1SYD_2bufeQLznLSXE9xazHpfmT2Xq-tY0-CJljNow2Q/edit При попытках деплоя будут вылазить различные ошибки связанные с гемами, базой данных итд. Надо гуглить их и исправлять. В некоторых ошибках он сам вам будет выдавать ссылки что ему надо.

Ошибки, которые были у меня при деплое нашего проекта 1. An error occurred while installing nio4r (1.2.1), and Bundler cannot continue. Make sure that gem install nio4r -v '1.2.1' succeeds before bundling.

Мне не хватало этих библиотек (их требовал gem nio4r) sudo apt-get install build-essential libgl1-mesa-dev (откуда взял http://doc.qt.io/qt-5/linux.html)

01:57 deploy:assets:precompile 01 ~/.rvm/bin/rvm default do bundle exec rake assets:precompile 01 rake aborted! 01 Bundler::GemRequireError: There was an error while trying to load the gem 'activeadmin'. 01 Gem Load Error is: Could not find a JavaScript runtime. See https://github.com/rails/execjs for a list of available runtimes. 01 Backtrace for gem load error is:
На сервер установил NODE JS, active admin его требовал. sudo apt-get update sudo apt-get install nodejs (Инфу взял отсюда https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-16-04)

Также у меня при деплое требовали ключ. командой rake secret в рубимайне генерируется ключ Нужно скопировать ключ в файл config/secrets.yml (вместо цифр поставить сгенерированный ключ) production: secret_key_base: 124124124143124124124124124124214 И запушить на гит.
2) После того как сервер успешно задеплоен, идем по этой ссылке https://gorails.com/deploy/ubuntu/16.04 Настройка NGINX на сервере

Устанавливаем на сервер, RUBY если еще этого не сделали. Устанавливаем RVM Устанавливаем gem bundler Устанавливаем NGINX My SQL не ставил, так как у нас еще проект на SQLITE Capistrano не ставим, так как мы уже это сделал в раздатке. Adding The Nginx Host выполняем все в этой статье Все остальное в этой статье я не делал.

Если вы все правильно сделали, переходите на свой айпишник. Сайт должен отобразиться.

3) Наш сайт пока что без сидов. Чтобы добавить сиды есть множество способов. Мы используем гем. https://github.com/dei79/capistrano-rails-collection Устанавливаем гем. Добавляем к остальным гемам капистрано в гемфайле. В рубимайне после деплоя используем команду cap production rails:rake:db:seed На сервере после прогона сидов используем команду sudo service nginx restart Обновляем страницу, видим сиды на сайте.

https://www.digitalocean.com/community/tutorials/how-to-add-swap-on-ubuntu-14-04 Настройка файла подкачки на сервере. https://github.com/dei79/capistrano-rails-collection для сидов гем. Доп команды.

http://askubuntu.com/questions/235347/what-is-the-best-way-to-uninstall-nginx Как удалить нгинх
