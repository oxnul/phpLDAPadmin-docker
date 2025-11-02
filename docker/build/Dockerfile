FROM rockylinux:9

RUN yum update -y && yum upgrade -y && yum install epel-release -y

RUN yum install phpldapadmin vim telnet -y 
RUN yum install httpd php php-ldap php-fpm -y

RUN mkdir -p /run/php-fpm/ \
    && chown apache:apache /run/php-fpm/

RUN chmod 0751 /etc/phpldapadmin/
EXPOSE 80
CMD ["/bin/sh", "-c", "php-fpm & httpd -D FOREGROUND"]
