1) Первая часть сделана по раздатке https://docs.google.com/document/d/1SYD_2bufeQLznLSXE9xazHpfmT2Xq-tY0-CJljNow2Q/edit При попытках деплоя будут вылазить различные ошибки связанные с гемами, базой данных итд. Надо гуглить их и исправлять. В некоторых ошибках он сам вам будет выдавать ссылки что ему надо.

Создание .ssh директории с помощью команды    ssh-keygen -t rsa

Ошибки с которыми я столкнулся при деплое нашего проекта:

1) ExecJS::RuntimeError:
Решение: добавил в Gemfile  gem 'therubyracer'

Также у меня при деплое требовали ключ. командой rake secret в рубимайне генерируется ключ Нужно скопировать ключ в файл config/secrets.yml (вместо цифр поставить сгенерированный ключ) production: secret_key_base: 124124124143124124124124124124214 И запушить на гит.
2) После того как сервер успешно задеплоен, идем по этой ссылке https://gorails.com/deploy/ubuntu/16.04 Настройка NGINX на сервере

Устанавливаем на сервер RUBY. Устанавливаем RVM Устанавливаем gem bundler Устанавливаем NGINX My SQL не ставил, так как у нас еще проект на SQLITE Capistrano не ставим, так как мы уже это сделал в раздатке. Adding The Nginx Host выполняем все в этой статье Все остальное в этой статье я не делал.

Если вы все правильно сделали, переходите на свой айпишник. Сайт должен отобразиться.

После того как сервер успешно задеплоен, идем по этой ссылке https://gorails.com/deploy/ubuntu/16.04 Настройка NGINX на сервере

3) Наш сайт пока что без сидов. Чтобы добавить сиды есть множество способов. Мы используем гем. https://github.com/dei79/capistrano-rails-collection Устанавливаем гем. Добавляем к остальным гемам капистрано в гемфайле. В рубимайне после деплоя используем команду cap production rails:rake:db:seed На сервере после прогона сидов используем команду sudo service nginx restart Обновляем страницу, видим сиды на сайте.

4) bundle exit status: 137
Решение: нехватка оперативной памяти. Настройте swap.
https://www.digitalocean.com/community/tutorials/how-to-add-swap-on-ubuntu-14-04 
Настройка файла подкачки на сервере. 

5) Paperclip::Errors::CommandNotFoundError: Could not run the `identify` command. Please install ImageMagick.

Решение: You need to change the files production.rb and development.rb which are in:

config/environments:
# Paperclip config:
Paperclip.options[:image_magick_path] = "/opt/ImageMagick/bin"
Paperclip.options[:command_path] = "/opt/ImageMagick/bin"



https://github.com/dei79/capistrano-rails-collection для сидов гем. Доп команды.

http://askubuntu.com/questions/235347/what-is-the-best-way-to-uninstall-nginx Как удалить нгинх
