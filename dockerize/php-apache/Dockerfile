FROM php:8.2-apache

# Install dependencies
RUN apt-get update && apt-get install -y \
    libpng-dev libjpeg62-turbo-dev libfreetype6-dev \
    libonig-dev libzip-dev libicu-dev \
    locales zip unzip \
    git curl wget msmtp msmtp-mta

# Clear cache
RUN apt-get clean && rm -rf /var/lib/apt/lists/*

# Install extensions
RUN docker-php-ext-install pdo_mysql mbstring zip exif pcntl mysqli sockets opcache intl
RUN docker-php-ext-configure gd --with-freetype --with-jpeg
RUN docker-php-ext-install gd


# Install msend for mailhog
RUN wget https://github.com/mailhog/mhsendmail/releases/download/v0.2.0/mhsendmail_linux_amd64
RUN chmod +x mhsendmail_linux_amd64
RUN mv mhsendmail_linux_amd64 /usr/local/bin/mhsendmail

# Copy config msmtp
COPY ./dockerize/msmtp/msmtprc /etc/msmtprc
RUN mkdir /var/log/msmtp/
# Set default environment
ARG APP_ENV

# If development environment then install xdebug
RUN if [ ${APP_ENV} = "dev" ]; then pecl install xdebug-3.1.6 && docker-php-ext-enable xdebug; fi

# enable mod rewrite in Apache
RUN ln -s /etc/apache2/mods-available/rewrite.load /etc/apache2/mods-enabled/rewrite.load

# Copy php config
COPY ./dockerize/php-apache/php/xdebug.ini /usr/local/etc/php/conf.d/
COPY ./dockerize/php-apache/php/zbx-bitrix.ini /usr/local/etc/php/conf.d/
COPY ./dockerize/php-apache/php/opcache.ini /usr/local/etc/php/conf.d/opcache.ini

# Copy apache config
COPY ./dockerize/php-apache/apache/sites-available/000-default.conf /etc/apache2/sites-available/000-default.conf
COPY ./dockerize/php-apache/apache/ports.conf /etc/apache2/ports.conf

#Copy src
#COPY ./src /var/www

# install Composer
RUN curl -sS https://getcomposer.org/installer | php -- --install-dir=/usr/local/bin --filename=composer

RUN usermod -u 1000 www-data

WORKDIR /var/www

EXPOSE 80

CMD ["apache2-foreground"]