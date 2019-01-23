# Як разгарнуць праект на лакальным серверы.

Шагі прапісаны зыходзячы з таго, што хутчэй за ўсё ў вас Windows:
1. Усталяваць https://www.virtualbox.org/ 
2. Усталяваць на яго Ubuntu 16.04 
3. Усталяваць асяродак і Друпал 7.59. Гайд https://abc-server.com/ru/blog/administration/install-drupal/
4. Разгарнуць ftest. Глядзець гайд па разгортванню ў вікі. 
Браць базу тут https://github.com/Omeljusik/Hello-world/blob/master/fsite-baza.gz
Важна:
ОС Ubuntu 16.04 (мінімум памылак і праблем з усталёўкай ftest  мінавіта на гэту ОС па нашэму гайду)
Cms Drupal 7

Дадатковая інфармацыя:
Гайд для ўсталёўкі phpmyadmin https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-on-ubuntu-16-04

Для працы з Ubuntu хутчэй за ўсё вам спатрэбяцца каманды:
- sudo -i  выконванне дзеянняў у кансолі пад правамі рута
- chmod 0777 -R /papka- снять права root с папок ці файлаў
- pkexec chmod 0440 /папка - Чтобы вернуть права на папку root
- sudo apt-get install назва_праграмы - усталяваць праграму
- sudo apt-get update
- sudo apt-get upgrade
- sudo service apache2 restart
- в командной панели выполнить команду sudo -i, чтобы продолжить давать команды от имени root.
- gedit [шлях да файла] - правіць файлы