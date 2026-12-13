# dynamicweb_lab  - репозиторий для развёртывания лабораторного стенда по выполненному ДЗ Развёртывание WEB-приложения. Вариант развёртывания в виде контейнеров через Docker-compose

Для развёртываний используйте команды:

```
git clone https://github.com/kosogoroff/dynamicweb_lab.git/
cd dynamicweb_lab
vagrant up
```
Для создания репозитория использовались команды:

```
[admin_insta11@mv334 dynamicweb_lab]$ git init
подсказка: Using 'master' as the name for the initial branch. This default branch name
подсказка: is subject to change. To configure the initial branch name to use in all
подсказка: of your new repositories, which will suppress this warning, call:
подсказка: 
подсказка: 	git config --global init.defaultBranch <name>
подсказка: 
подсказка: Names commonly chosen instead of 'master' are 'main', 'trunk' and
подсказка: 'development'. The just-created branch can be renamed via this command:
подсказка: 
подсказка: 	git branch -m <name>
Инициализирован пустой репозиторий Git в /home/admin_insta11/dynamicweb_lab/.git/
[admin_insta11@mv334 dynamicweb_lab]$ 
[admin_insta11@mv334 dynamicweb_lab]$ git add .
[admin_insta11@mv334 dynamicweb_lab]$ 
[admin_insta11@mv334 dynamicweb_lab]$ git commit -m "first commit"
[master (корневой коммит) fedd2de] first commit
 14 files changed, 386 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 README.md
 create mode 100644 Vagrantfile
 create mode 100644 project/.env
 create mode 100644 project/docker-compose.yml
 create mode 100644 project/nginx-conf/nginx.conf
 create mode 100644 project/node/test.js
 create mode 100644 project/python/Dockerfile
 create mode 100644 project/python/manage.py
 create mode 100644 project/python/mysite/settings.py
 create mode 100644 project/python/mysite/urls.py
 create mode 100644 project/python/mysite/wsgi.py
 create mode 100644 project/python/requirements.txt
 create mode 100644 prov.yml
[admin_insta11@mv334 dynamicweb_lab]$ 
[admin_insta11@mv334 dynamicweb_lab]$ git branch -M main
[admin_insta11@mv334 dynamicweb_lab]$ 
[admin_insta11@mv334 dynamicweb_lab]$ git remote add origin https://github.com/kosogoroff/dynamicweb_lab.git
[admin_insta11@mv334 dynamicweb_lab]$ 
[admin_insta11@mv334 dynamicweb_lab]$ git push -u origin main

(gnome-ssh-askpass:638239): dbind-WARNING **: 18:05:07.374: Couldn't connect to accessibility bus: Empty address ''

(gnome-ssh-askpass:638258): dbind-WARNING **: 18:05:14.852: Couldn't connect to accessibility bus: Empty address ''
Перечисление объектов: 21, готово.
Подсчет объектов: 100% (21/21), готово.
При сжатии изменений используется до 24 потоков
Сжатие объектов: 100% (16/16), готово.
Запись объектов: 100% (21/21), 5.98 КиБ | 875.00 КиБ/с, готово.
Total 21 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To https://github.com/kosogoroff/dynamicweb_lab.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
[admin_insta11@mv334 dynamicweb_lab]$ 
```
