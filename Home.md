# Як разгарнуць праект на лакальным серверы.

Шагі прапісаны зыходзячы з таго, што хутчэй за ўсё ў вас Windows:
1. Усталяваць https://www.virtualbox.org/ 
2. Усталяваць на яго Ubuntu [16.04](https://www.omgubuntu.co.uk/2018/08/ubuntu-16-04-5-release-download)
3. Усталяваць асяродак і Друпал 7.59. Гайд https://abc-server.com/ru/blog/administration/install-drupal/
4. Разгарнуць ftest. Глядзець гайд па разгортванню ў [вікі](https://wiki.falanster.info/wiki/%D0%9A%D0%B0%D0%BA_%D1%80%D0%B0%D0%B7%D0%B2%D0%B5%D1%80%D0%BD%D1%83%D1%82%D1%8C_%D0%BF%D1%80%D0%BE%D0%B5%D0%BA%D1%82_%D0%BD%D0%B0_%D0%BB%D0%BE%D0%BA%D0%B0%D0%BB%D1%8C%D0%BD%D0%BE%D0%BC_%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D0%B5). 
Браць базу тут https://github.com/Omeljusik/Hello-world/blob/master/fsite-baza.gz
Важна:
ОС Ubuntu 16.04 (мінімум памылак і праблем з усталёўкай ftest  мінавіта на гэту ОС па нашэму гайду)
Cms Drupal 7

Дадатковая інфармацыя:
Гайд для ўсталёўкі phpmyadmin https://www.digitalocean.com/community/tutorials/how-to-install-and-secure-phpmyadmin-on-ubuntu-16-04

Для працы з Ubuntu хутчэй за ўсё вам спатрэбяцца каманды:
- ctrl+alt+t - адчыніць кансоль
- sudo -i  выконванне дзеянняў у кансолі пад правамі рута
- chmod 0777 -R /papka- снять права root с папок ці файлаў
- pkexec chmod 0440 /папка - Чтобы вернуть права на папку root
- sudo apt-get install назва_праграмы - усталяваць праграму
- sudo apt-get update
- sudo apt-get upgrade
- sudo service apache2 restart
- в командной панели выполнить команду sudo -i, чтобы продолжить давать команды от имени root.
- gedit [шлях да файла] - правіць файлы