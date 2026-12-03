# PHP 7.3 está em EOL desde 12/2021 - 7.3.33 é a última versão lançada
FROM php:7.3.33-fpm-alpine

WORKDIR /projects

ENV LANG C.UTF-8

RUN echo "date.timezone = UTC" >> /usr/local/etc/php/php.ini
RUN echo "default_charset = UTF-8" >> /usr/local/etc/php/php.ini

RUN apk add --update icu-dev \
&& apk add libzip-dev postgresql-dev \
libpng-dev libjpeg-turbo-dev freetype-dev \
&& apk --no-cache add pcre-dev ${PHPIZE_DEPS} \
&& docker-php-ext-configure gd --with-jpeg-dir=/usr/include/ --with-freetype-dir=/usr/include/ \
&& docker-php-ext-install zip intl pdo pdo_mysql bcmath gd pdo_pgsql mysqli pgsql \
&& docker-php-ext-enable zip intl pdo pdo_mysql bcmath gd pdo_pgsql mysqli pgsql

RUN pecl install xdebug-2.7.2 \
    && docker-php-ext-enable xdebug \
    && apk del pcre-dev ${PHPIZE_DEPS}

RUN curl -sS https://getcomposer.org/installer | php; \
mv composer.phar /usr/local/bin/composer;

COPY uploads.ini /usr/local/etc/php/conf.d/uploads.ini
