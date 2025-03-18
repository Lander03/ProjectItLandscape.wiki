# 1 Wordpress

---

## 1.1 Waarom WordPress?

Ik heb voor Wordpres gekozen, omdat de naam mij aansprak. Ik heb er eentje genomen die bekende is, en waar er een grootte community van is. Wordpress is ook een van de meest populaire CMS (Content Management System) ter wereld. Het is open source, dus gratis te gebruiken.
Wordpress is ook heel gemakkelijk om te gebruiken, dus heel gebruiksvriendelijk voor startende of gevorde ontwikkelaars. Omdat Wordpress zo groot is zijn er al heel wat plugins geschreven die je gewoon zo kan gebruiken in je project.

---

## 1.2 De belangrijkste concepten van Wordpress

### Functies

WordPress biedt de mogelijkheid om de opmaak van de pagina aan te passen via thema's of zelfgemaakte template files. Hierdoor kan de standaardvormgeving worden omzeild. Er zijn heel veel plugins beschikbaar die veel functies bieden zoals spamfilters. Dit maakt het gebruik veel makkelijker zonder uitgebreide technische kennis.

---

### Thema's

WordPress ondersteunt ook meerdere thema's die eenvoudig kunnen worden geïnstalleerd en gewisseld via het Dashboard of FTP. Thema's veranderen namelijk het uiterlijk en de functionaliteit van de site en zijn beschikbaar in de gratis en premium versie.

---

### Plug-ins

Met gigantisch veel plugins in de WordPress.org database kunnen gebruikers en ontwikkelaars nieuwe mogelijkheden aan WordPress toevoegen. Dit is namelijk een van de meest populaire functies van wordpress.

---

### Widgets

Widgets zijn namelijk kleine functionaliteiten die via een drag and drop aan de sidebar en footer van een website kunnen worden toegevoegd. Ze kunnen heel veel elementen bevatten.

## 1.3 Websites that use Wordpress

- microsoft
- NASA
- Harvard University
- And a lot more websites

---

# 2 Use Wordpress with Docker

I chose to make a Wordpress website with mysql and Phpmyadmin so that you can see i know what I am doing.

## 2.1 Install Docker Compose

To use Wordpress on docker, we need first to install docker itself. If you folowed the previous Docker documentation, then you already have it installed. If you have not, you need to go to this link and download it.

```sh
https://docs.docker.com/desktop/setup/install/windows-install/
```

## 2.2 Installing and viewing dependencies

We need to use 3 official images for this tutorial. The oness I will use is

1. Wordpress
2. Mysql
3. Phpmyadmin

We use Phpmyadmin to be able to do something, and see the tablles that we have in the database.

## 2.3 making the yml file

So if you have docker desktop installed, you need to run it before we continue.
After you did that, you need to make a new yml file named:

```sh
docker-compose.yml
```

Then we are going to add the following lines to it:

```sh
version: '3'

services:
  # Database
  db:
    image: mysql:5.7
    volumes:
      - db_data:/var/lib/mysql
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: password
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wordpress
      MYSQL_PASSWORD: wordpress
    networks:
      - wpsite
  # phpmyadmin
  phpmyadmin:
    depends_on:
      - db
    image: phpmyadmin/phpmyadmin
    restart: always
    ports:
      - '8080:80'
    environment:
      PMA_HOST: db
      MYSQL_ROOT_PASSWORD: password
    networks:
      - wpsite
  # Wordpress
  wordpress:
    depends_on:
      - db
    image: wordpress:latest
    ports:
      - '8000:80'
    restart: always
    volumes: ['./:/var/www/html']
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wordpress
      WORDPRESS_DB_PASSWORD: wordpress
    networks:
      - wpsite
networks:
  wpsite:
volumes:
  db_data:
```

This code installs the wordpress, mysql and Phpmyadmin so that we can use it in the docker container.
If you did that, you neet to go to the directory where you made that file(in the terminal), and then you need to run this command

```sh
{name of the docker yml file} up -d
```

Then it wil install the depencies from the yml file, and run it after that.

## 2.4 The url in the web

If you did all of thos before, and the Docker container is running, then you need to go to

```sh
http://localhost:8000
```

There it will open a window like this:

Here you can choose the language you want to use. After that ypu need to folow the instructions on the screen to install wordpress. Then you need to log in with the username and password that you setted.
Then you wil see a page something like this:

And now you can go and create your own website pages with a database.
