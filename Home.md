Як разгарнуць праект на лакальным серверы:

1. Зрабіць дампбазы з актыўнага сервера. - https://falanster.by/be/admin/config/system/backup_migrate
2. Скапіраваць канфіг з /sites/default/default.settings.php у /sites/default/settings.php (шлях абазначаны з карнявой папкі друпал інсталяцыі)
3. https://github.com/falanster/devfalanster - кланіраваць рэпазіторый на свой віртуальны хост
4. Забраць файл .htaccess з [.htaccess](https://github.com/falanster/devfalanster/wiki/.htaccess)
5. Закаменціць у файле .htaccess радок з Options +SymLinksIfOwnerMatch
6. Раскаменціць у файле .htaccess радок з Options +FollowSymLinks
7. Не забыць расшарыць /sites/default/files для запісу