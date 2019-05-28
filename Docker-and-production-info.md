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

**docker-compose.yml**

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

**Certbot setup**
<pre>
#!/bin/bash

domains=(DOMAIN_HERE)
rsa_key_size=4096
data_path="./data/certbot"
email="EMAIL_HERE" # Adding a valid address is strongly recommended
staging=0 # Set to 1 if you're testing your setup to avoid hitting request limits

if [ -d "$data_path" ]; then
  read -p "Existing data found for $domains. Continue and replace existing certificate? (y/N) " decision
  if [ "$decision" != "Y" ] && [ "$decision" != "y" ]; then
    exit
  fi
fi


if [ ! -e "$data_path/conf/options-ssl-nginx.conf" ] || [ ! -e "$data_path/conf/ssl-dhparams.pem" ]; then
  echo "### Downloading recommended TLS parameters ..."
  mkdir -p "$data_path/conf"
  curl -s https://raw.githubusercontent.com/certbot/certbot/master/certbot-nginx/certbot_nginx/options-ssl-nginx.conf > "$data_path/conf/options-ssl-nginx.conf"
  curl -s https://raw.githubusercontent.com/certbot/certbot/master/certbot/ssl-dhparams.pem > "$data_path/conf/ssl-dhparams.pem"
  echo
fi

echo "### Creating dummy certificate for $domains ..."
path="/etc/letsencrypt/live/$domains"
mkdir -p "$data_path/conf/live/$domains"
docker-compose run --rm --entrypoint "\
  openssl req -x509 -nodes -newkey rsa:1024 -days 1\
    -keyout '$path/privkey.pem' \
    -out '$path/fullchain.pem' \
    -subj '/CN=localhost'" certbot
echo


echo "### Starting nginx ..."
docker-compose up --force-recreate -d nginx
echo

echo "### Deleting dummy certificate for $domains ..."
docker-compose run --rm --entrypoint "\
  rm -Rf /etc/letsencrypt/live/$domains && \
  rm -Rf /etc/letsencrypt/archive/$domains && \
  rm -Rf /etc/letsencrypt/renewal/$domains.conf" certbot
echo


echo "### Requesting Let's Encrypt certificate for $domains ..."
#Join $domains to -d args
domain_args=""
for domain in "${domains[@]}"; do
  domain_args="$domain_args -d $domain"
done

# Select appropriate email arg
case "$email" in
  "") email_arg="--register-unsafely-without-email" ;;
  *) email_arg="--email $email" ;;
esac

# Enable staging mode if needed
if [ $staging != "0" ]; then staging_arg="--staging"; fi

docker-compose run --rm --entrypoint "\
  certbot certonly --webroot -w /var/www/certbot \
    $staging_arg \
    $email_arg \
    $domain_args \
    --rsa-key-size $rsa_key_size \
    --agree-tos \
    --force-renewal" certbot
echo

echo "### Reloading nginx ..."
docker-compose exec nginx nginx -s reload
</pre>

**secret_settings.py (DUMMY)**
<pre>
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql_psycopg2',
        'NAME': '*****',
        'USER': '*****',
        'PASSWORD': '*****',
        'HOST': '172.22.0.3',
        'PORT': '5432',
    }
}
SECRET_APPS = []
SECRET_KEY = "*****"
DEBUG = False

ALLOWED_HOSTS = ['*****', 'localhost']
</pre>

**Webdav client**
<pre>
version: '3.7'
services:
    webdav:
        image: efrecon/webdav-client:latest
        container_name: 
            webdav-client
        devices:
            - /dev/fuse
        cap_add:
            - SYS_ADMIN
        security_opt:
            - apparmor:unconfined
        environment:
            WEBDRIVE_USERNAME:      ******
            WEBDRIVE_PASSWORD:      ******
            WEBDRIVE_URL:           ******
            DAVFS2_ASK_AUTH:        0
        volumes:
            - /mnt/tmp:/mnt/webdrive:rshared
        networks:
          docker_back:
            ipv4_address: 172.22.0.5
networks:
    docker_back:
        external: true
</pre>
