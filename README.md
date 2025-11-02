# 🧩 phpLDAPadmin (Containerized Version)

A containerized version of **phpLDAPadmin** for managing your LDAP directory in a clean, portable, and reproducible way.
This setup fixes compatibility issues found in Ubuntu’s default phpLDAPadmin packages.

✅ Tested on Docker and Podman
🧱 Base Image: Rocky Linux 9
💡 Contains phpLDAPadmin installed via EPEL repository


---

## 🚀 Overview

This container provides a ready-to-use phpLDAPadmin instance that connects to your existing LDAP server.
All major configuration values can be easily customized by editing `config.php`

## Run the Container

```yml
version: '3'
services:
  php:
    image: oxnul/phpldapadmin:0.1
    container_name: phpldapadmin
    volumes:
      - ./conf/apache/phpldapadmin.conf:/etc/httpd/conf.d/phpldapadmin.conf
      - ./conf/phpldapadmin/:/etc/phpldapadmin/
      - ./logs/:/var/log/httpd
    network_mode: host
    restart: always
```

To start with Podman, you can use the same file with `podman-compose up -d`.

## ⚙️ Configuration

Before building or running the container, make sure to update the following variables inside your `config.php` file:

```php
$servers->setValue('server','host','LDAP-SERVER-IP');
$servers->setValue('server','base',array('YOUR-DN'));
$servers->setValue('login','bind_id','YOUR-ADMIN-DN');
```

---
> This repository only provides a containerized environment to run phpLDAPadmin on Rocky Linux.
