# Laboratorium 13: Stos LEMP w Docker Compose
**Autor:** Anna Wójcik

## Plik Docker-compose

```yaml
services:
  mysql:
    image: mysql:8.0
    container_name: mysql
    environment:
      MYSQL_ROOT_PASSWORD: ${DB_ROOT_PASSWORD}
      MYSQL_DATABASE: ${DB_NAME}
    networks:
      - back
    volumes:
      - mysql_data:/var/lib/mysql
  
  php:
    image: php:8.2-fpm-alpine
    container_name: php
    restart: unless-stopped
    networks:
      - back
    volumes:
      - ./src:/var/www/html
  
  nginx:
    image: nginx:1.25-alpine
    container_name: nginx
    restart: unless-stopped
    ports:
      - "4001:80"
    networks:
      - front
      - back
    volumes:
      - ./src:/var/www/html
      - ./nginx/default.conf:/etc/nginx/conf.d/default.conf
    depends_on:
      - php
  
  phpmyadmin:
    image: phpmyadmin:5.2
    container_name: phpmyadmin
    restart: unless-stopped
    ports:
      - "6001:80"
    environment:
      PMA_HOST: mysql
      PMA_PORT: 3306
    networks:
      - back
    depends_on:
      - mysql
  
networks:
  front:
  back:

volumes:
  mysql_data:
```

## Uzasadnienie konfiguracji sieci dla phpMyAdmin
Usługa `phpMyAdmin` została dołączona wyłącznie do sieci `back`. Jest to konieczne, aby mogła nawiązać bezpośrednie połączenie TCP z kontenerem `mysql`. Aplikacja nie wymaga podłączenia do sieci `front`, ponieważ komunikacja ze światem zewnętrznym odbywa się za pomocą mechanizmu mapowania portów platformy Docker (`ports: - "6001:80"`). Docker Proxy automatycznie tuneluje zapytania do wyizolowanej sieci wewnętrznej, zachowując wyższy poziom bezpieczeństwa usług zaplecza.

## Uruchomienie aplikacji w tle (tryb detached):
```bash
   docker compose up -d
```

![alt text](image-3.png)

## Weryfikacja działania kontenerów i przypisanych portów:
```bash
`docker compose ps`
```

![alt text](image-2.png)

## Sprawdzenie przypisania sieci do kontenerów z backendu i frontendu:
```bash
`docker network inspect lab12_lemp_stack_back
```

![alt text](image-4.png)
![alt text](image-5.png)

```bash
`docker network inspect lab12_lemp_stack_front
```
![alt text](image-6.png)

## Testowanie aplikacji
**Strona główna**: `http://localhost:4001`
![alt text](image.png)

**Baza danych**: `http://localhost:6001`
![alt text](image-1.png)