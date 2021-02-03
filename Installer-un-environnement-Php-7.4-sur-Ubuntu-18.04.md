Le dépôt Php d'Ubuntu s'arrête au Php `7.2`. Il faut donc faire quelques manipulation pour mettre à jours Php en `7.4`.

Tout d'abord, il faut installer un `ppa` :

```bash
sudo apt install software-properties-common
sudo add-apt-repository ppa:ondrej/php
sudo apt update
```

Ensuite dans mon cas, j'ai un Nginx de présent sur mon laptop, et pas d'Apache. Il s'agit donc d'installer Php FPM: 

```bash
sudo apt install php-cli php-fpm php-mbstring php-xml php-intl php-pgsql
```

Et là, en tout cas cela a fonctionné chez moi, la stack Php déjà présente en `7.2` est mise à jours en `7.4` !

## Compose

Ensuite, j'ai installé [Composer](https://getcomposer.org/) en global:

```bash
sudo apt install curl git unzip
cd ~
curl -sS https://getcomposer.org/installer -o composer-setup.php
sudo php composer-setup.php --install-dir=/usr/local/bin --filename=composer
```

## Symfony CLI

En fait, j'ai installé Php sur mon laptop pour travailler sur un projet Symfony. J'ai donc ajouté la [CLI](https://symfony.com/doc/current/setup.html) :

```bash
wget https://get.symfony.com/cli/installer -O - | bash

symfony check:req
```

## Références

* https://www.cloudbooklet.com/upgrade-php-version-to-php-7-4-on-ubuntu/
* https://www.digitalocean.com/community/tutorials/how-to-install-and-use-composer-on-ubuntu-18-04
* https://symfony.com/download
