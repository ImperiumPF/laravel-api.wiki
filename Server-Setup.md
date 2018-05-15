## Server Setup
Let's start by updating our server
```bash
sudo apt update && sudo apt dist-upgrade
```
Install the python-software-properties that will allow us to manage repos
```bash
sudo apt install python-software-properties
```
Add the repos so we can install the latest version of php and nginx
```bash
sudo add-apt-repository ppa:ondrej/php
sudo add-apt-repository ppa:ondrej/nginx
```
Update the packages with the new repos
```bash
sudo apt-get update
```
Install nginx
```bash
sudo apt-get install nginx
```
Install php 7.2
```bash
sudo apt-get install php7.2
```
Install the mysql server
```bash
sudo apt install mysql-server
```
Secure the mysql installation
```bash
sudo mysql_secure_installation
```