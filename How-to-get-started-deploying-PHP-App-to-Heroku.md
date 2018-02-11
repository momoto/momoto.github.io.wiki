yum install epel-release
yum install nodejs npm --enablerepo=epel
rpm -ivh http://rpms.famillecollet.com/enterprise/remi-release-7.rpm

yum install php php-mbstring php-mysqlnd php-pdo php-xml
yum install php56 php56-php php56-php-mbstring php56-php-mcrypt php56-php-mysqlnd php56-php-pdo php56-php-xml

yum install git mariadb mariadb-server httpd

curl -sS https://getcomposer.org/installer | php
mv composer.phar /usr/local/bin/composer


wget http://cli-assets.heroku.com/heroku-cli/channels/stable/heroku-cli-REPLACEME_OS-REPLACE_ME_ARCH.tar.gz -O heroku.tar.gz

curl http://cli-assets.heroku.com/heroku-cli/channels/stable/heroku-cli-linux-x64.tar.gz > heroku.tar.gz
tar -xvzf heroku.tar.gz
mkdir -p /usr/local/lib /usr/local/bin
mv heroku-cli-v6.9.0-b2ea476-linux-x64 /usr/local/lib/heroku
ln -s /usr/local/lib/heroku/bin/heroku /usr/local/bin/heroku

composer require silex/silex "~2.0"
composer require twig/twig
composer require symfony/twig-bridge
composer install