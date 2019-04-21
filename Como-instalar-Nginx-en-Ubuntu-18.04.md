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


## Instalar yarn
https://yarnpkg.com/lang/en/docs/install/#debian-stable

## Desinstalar paquetes de forma permanente en ubuntu
https://vitux.com/how-to-uninstall-programs-from-your-ubuntu-system/

## Instalar mysql 8 
https://www.tecmint.com/install-mysql-8-in-ubuntu/


## Instalar MongoDB
Tener cuidado con mongo-org 
https://www.tecmint.com/install-mongodb-on-ubuntu-18-04/

Configurar usuario
```db.createUser({user:"root", pwd:"root", roles:[{role:"root", db:"admin"}]})``` 

Robo3T 1.2 como cliente mongo

## Configuración UFW

```
sudo ufw default deny incoming
sudo ufw default allow outgoing
```
