FROM php:8.6-fpm-trixie

LABEL maintainer.name="Pivotal Agency" \
      maintainer.email="tech@pvtl.io"

ENV PATH=/usr/local/go/bin:/root/.composer/vendor/bin:$PATH

RUN apt update && apt install -y --no-install-recommends \
    ca-certificates \
    cron \
    fonts-powerline \
    git \
    gnupg \
    iputils-ping \
    less \
    libfreetype6-dev \
    libicu-dev \
    libjpeg62-turbo-dev \
    libmemcached-dev \
    libpng-dev \
    libpq-dev \
    libssl-dev \
    libtool \
    libwebp-dev \
    libxml2-dev \
    libxslt-dev \
    libz-dev \
    libzip-dev \
    nano \
    powerline \
    ssh \
    sudo \
    supervisor \
    socat \
    unzip \
    zsh \
  && apt clean \
  && rm -rf /var/lib/apt/lists/*

# PIE
COPY --from=ghcr.io/php/pie:bin /pie /usr/bin/pie

# PHP Extensions
# The latest stable releases of memcached (3.4.0), redis (6.3.0) and Xdebug (3.5.x) don't install
# on PHP 8.6 yet, so use upstream development builds. Switch back to stable releases once they ship.
# PCOV does not yet support PHP 8.6; enable it once upstream support is released.
RUN pie install php-memcached/php-memcached:dev-master \
  && pie install phpredis/phpredis:dev-develop \
  && pie install "xdebug/xdebug:^3.6@alpha" \
  # && pie install pecl/pcov \
  && docker-php-ext-configure gd --with-freetype --with-jpeg --with-webp \
  && docker-php-ext-install -j$(nproc) bcmath calendar exif intl mysqli pdo_mysql pdo_pgsql soap xsl zip gd \
  && docker-php-ext-enable memcached redis
# && docker-php-ext-enable pcov

# Blackfire
# RUN version=$(php -r "echo PHP_MAJOR_VERSION.PHP_MINOR_VERSION;") \
#   && architecture=$(uname -m) \
#   && curl -A "Docker" -o /tmp/blackfire-probe.tar.gz -D - -L -s https://blackfire.io/api/v1/releases/probe/php/linux/$architecture/$version \
#   && mkdir -p /tmp/blackfire \
#   && tar zxpf /tmp/blackfire-probe.tar.gz -C /tmp/blackfire \
#   && mv /tmp/blackfire/blackfire-*.so $(php -r "echo ini_get ('extension_dir');")/blackfire.so \
#   && printf "extension=blackfire.so\nblackfire.agent_socket=tcp://blackfire:8307\n" > $PHP_INI_DIR/conf.d/blackfire.ini \
#   && rm -rf /tmp/blackfire /tmp/blackfire-probe.tar.gz

# Helper script for switching PHP debugging tools (PCOV, Xdebug, Blackfire)
# Disable all by default
COPY ./change_debug_tool.sh /usr/local/bin/change_debug_tool.sh
RUN chmod +x /usr/local/bin/change_debug_tool.sh \
  && /usr/local/bin/change_debug_tool.sh --disable-all

# Composer
COPY --from=composer:2 /usr/bin/composer /usr/bin/composer

# Mailpit
# (so we can use it's "sendmail" compatible binary)
COPY --from=axllent/mailpit:latest /mailpit /usr/bin/mailpit

# Node.js using "Node Version Manager"
RUN curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.7/install.sh | bash \
  && export NVM_DIR="$HOME/.nvm" \
  && [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" \
  && [ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion" \
  && nvm install 24

# Wordpress CLI
COPY --from=wordpress:cli /usr/local/bin/wp /usr/local/bin/wp

# Update site's directory permissions
RUN chown -R www-data /var/www/

# Custom PHP.ini config
COPY ./conf/custom.ini /usr/local/etc/php/conf.d/zza-custom.ini

# PHP-FPM and CRON supervisord config
COPY ./conf/supervisord.conf /etc/supervisor/supervisord.conf
COPY ./conf/socat.conf /etc/supervisor/conf.d/socat.conf
RUN touch /etc/supervisor/supervisord.pid

ENTRYPOINT []
CMD ["/usr/bin/supervisord"]
