**Dockerfile: ds4reboot.Dockerfile**
<pre>
# pull official base image
FROM python:3.7-alpine

# set environment varibles
ENV PYTHONDONTWRITEBYTECODE 1
ENV PYTHONUNBUFFERED 1

# set work directory
WORKDIR /srv/ds4reboot/

# install dependencies
RUN pip install --upgrade pip \
	&& pip install pipenv

RUN apk update \
  	&& apk add --virtual build-deps gcc python3-dev musl-dev \
  	&& apk add postgresql-dev \
 	&& pip install psycopg2 \
 	&& apk del build-deps

COPY Pipfile /srv/ds4reboot/Pipfile
RUN pipenv install --skip-lock --system --dev

# Don't merge this with pipfile to speed up restart
COPY ./ds4reboot /srv/ds4reboot/

# Either go CircleCI or keep local
COPY ./secret_settings.py /srv/ds4reboot/ds4reboot/secret_settings.py
</pre>

** docker-compose.yml **

<pre>
version: '3.7'
services:
  nginx: 
    image: nginx:latest
    container_name: nginx
    ports:
      - 80:80
      - 443:443
    volumes:
      - ./data/nginx-data:/etc/nginx
      - ./static:/var/www/static
      - ./media:/var/www/media
      - ./data/certbot/conf:/etc/letsencrypt
      - ./data/certbot/www:/var/www/certbot
    restart: always
    depends_on:
      - django
    networks:
      back:
        ipv4_address: 172.22.0.2
    command: "/bin/sh -c 'while :; do sleep 6h & wait $${!}; nginx -s reload; done & nginx -g \"daemon off;\"'"
  django:
    image: django-custom:latest
    container_name: django
    command: "/bin/sh -c 'python manage.py migrate; gunicorn ds4reboot.wsgi:application --bind 0.0.0.0:80'"
    ports:
      - 8000:8000
    environment:
      SECRET_KEY:     ******
      SECRET_DB:      ******
      SECRET_DB_USER: ******
      SECRET_DB_PASS: ******
      SQL_HOST:       172.22.0.3
      SQL_PORT:       ******
    volumes:
      - ./static:/var/www/static
      - ./media:/var/www/media
      - ./django-backups:/var/www/django-backups
    depends_on:
      - db
    networks:
      back:
        ipv4_address: 172.22.0.4
  db:
    image: postgres:11.2-alpine
    container_name: db
    restart: always
    ports:
      - 5432:5432
    volumes:
      - ./data/db-data:/var/lib/postgresql/data
    environment:
      POSTGRES_DB: ******
      POSTGRES_USER: ******
      POSTGRES_PASSWORD: ******
    networks:
      back:
        ipv4_address: 172.22.0.3
  certbot:
    image: certbot/certbot
    restart: always
    volumes:
      - ./data/certbot/conf:/etc/letsencrypt
      - ./data/certbot/www:/var/www/certbot
    entrypoint: "/bin/sh -c 'trap exit TERM; while :; do certbot renew; sleep 12h & wait $${!}; done;'"
volumes:
  django-dumps:
  nginx-data:
  db-data:
  static:
  media:
networks:
  back:
    driver: bridge
    ipam:
      config:
        - subnet: 172.22.0.0/24

</pre>