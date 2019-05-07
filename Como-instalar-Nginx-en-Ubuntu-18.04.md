## Instalar Nginx
Prerequisito: 
```# ufw enable``` 
```# ufw allow OpenSSH```

https://www.digitalocean.com/community/tutorials/how-to-install-nginx-on-ubuntu-18-04


## Instalar la ultima versión de node y npm

Se recomienda Install Node.js from the NodeSource repository

```
# Using Ubuntu
curl -sL https://deb.nodesource.com/setup_11.x | sudo -E bash -
sudo apt-get install -y nodejs
```

https://linuxize.com/post/how-to-install-node-js-on-ubuntu-18.04/

node source:
https://github.com/nodesource/distributions/blob/master/README.md

Posible problema con certificados inválidos:
https://tecadmin.net/expired-key-expkeysig-with-apt/?cerror=missing-input-response#respond

## Instalar yarn
https://yarnpkg.com/lang/en/docs/install/#debian-stable

## Instalar PM2

`npm install pm2@latest -g`

## Desinstalar paquetes de forma permanente en ubuntu
https://vitux.com/how-to-uninstall-programs-from-your-ubuntu-system/

## Instalar mysql 8 
https://www.tecmint.com/install-mysql-8-in-ubuntu/

Configuración de usuarios remotos:

**Crear un usuario remoto con privilegios de administrador**

`CREATE USER 'administrator'@'165.22.130.179' IDENTIFIED BY 'AdminPass1#';`

`GRANT ALL PRIVILEGES ON *.* TO 'administrator'@'165.22.130.179';`

**Listar usuarios actuales**
`SELECT user,host FROM mysql.user;`

**Eliminar usuario**
`DROP User 'root'@'165.22.130.179';`

conexión remota
`mysql -h doapps-mysql-prod.c1okpv6cpklp.us-east-2.rds.amazonaws.com -uroot -p`
## Instalar MongoDB
Usar la guía oficial: https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/
*Importante: en el último paso no usar:
```sudo apt-get install -y mongodb-org```

En lugar de eso usar:
```sudo apt-get install -y mongodb```

Usar esta guia para configurar el usuario admin
https://www.tecmint.com/install-mongodb-on-ubuntu-18-04/

Configurar usuario
```db.createUser({user:"root", pwd:"root", roles:[{role:"root", db:"admin"}]})``` 

Robo3T 1.2 como cliente mongo'

Conexion remota:
mongo -u root -p root 142.93.172.57:27017 --authenticationDatabase admin

## Configuración UFW

https://www.digitalocean.com/community/tutorials/how-to-set-up-a-firewall-with-ufw-on-ubuntu-18-04
https://www.digitalocean.com/community/tutorials/ufw-essentials-common-firewall-rules-and-commands

```
sudo ufw default deny incoming
sudo ufw default allow outgoing

sudo ufw allow from 165.22.130.179/32 to any port 27017
sudo ufw allow from 165.22.130.179/32 to any port 3306
```

## Configuracion timezone ubuntu

configurar timezone `sudo dpkg-reconfigure tzdata`

Ver la configuración actual`timedatectl`

## Reverse Proxy NGINX

https://www.linode.com/docs/web-servers/nginx/use-nginx-reverse-proxy/

## Liberar puertos

Listar todos
$ sudo lsof -i -P -n | grep LISTEN 

Listar puerto especifico
$ lsof -i tcp:3000

Liberar puerto matando proceso
$ kill -9 PID

## Usar crontab

https://geekytheory.com/programar-tareas-en-linux-usando-crontab