FROM nginx:1.25.2

RUN usermod -u 1000 www-data

COPY ./dockerize/nginx/conf.d/ /etc/nginx/conf.d/
COPY ./dockerize/nginx/sites-available/ /etc/nginx/sites-available/
COPY ./dockerize/nginx/ssl/ /etc/nginx/ssl/
COPY ./dockerize/nginx/nginx.conf /etc/nginx/nginx.conf

#COPY ./src /var/www
