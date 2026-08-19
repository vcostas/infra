* [Comandos de docker](https://bitbucket.org/edua_it/infra/wiki/docker)
* Backup: mysqldump -u root -ps3cr3t --routines --single-transaction testfameghino_edua | gzip > /backup/fameghino/testfameghino_2025-10-24_04:00.sql.gz
* Descargar dump: scp root@190.210.176.76:/backup/fameghino/testfameghino_2025-10-24_04\:00.sql.gz /home/victoria/Downloads/dumps
* Copiar clave ssh local al servidor: ssh-copy-id user@ip-del-servidor



# Release UBUNTU 2 - WNPOWER - (fameghino, soporte + capacitaciones) #

* SSH old: PJoeBV<5/165
```
ssh root@190.7.61.142, Glh4865.$%
pass bitbucket: h6NWwjq22XqmHcntBhmd
Api key: ATATT3xFfGF07wPT5O0W7FlGuNObKEbRLKc-GVU2OABmZsmzj6A9-OGptvwIUQgBQhOfPIMe-Pu6oSPKAXstIBQVFADAnVYDfwWcQsRiCkuSwbr6PJbdltkmLQ7hLy9ssiy3uCcD_tE9tPvCiTXy6suAR7ywyyivYjN1QJ_QP6QJ-jeat-Xddo4=BB3BCA59

```
* Instalar 
```
cd /src/master && git pull
cd /src/infra && git pull (opcional)
cd /src/infra/docker && bash build-3.8.sh [tag]
cd /src/infra/docker && bash build-celery.sh [tag]

Instalar prod:
cd /src/infra/ubuntu2/XXX && bash install_prod.sh [tag]

Instalar testing:
# cd /src/infra/ubuntu2/XXX && bash generate_schema_testing.sh
cd /src/infra/ubuntu2/XXX && bash install_test.sh [tag]
```

##### CELERY #####

[http://sis.fameghino.com.ar:5558](http://sis.fameghino.com.ar:5558 )

[http://test.fameghino.com.ar:5557](http://test.fameghino.com.ar:5557)

[http://soporte.edua.ar:5559](http://soporte.edua.ar:5559)





### Si surgen errores ver log ###
tail /srv/fameghino/edua/test/logs/error.log






# Release UBUNTU 7 - BAEHOST - (colegioemanuel, demo) #

* SSH 
```
ssh linuxadmin@168.205.95.22, PsD:}?Hx&5mV

```


* Instalar 
```
sudo su
cd /src/master && git pull
cd /src/infra && git pull (opcional)
cd /src/infra/docker && bash build-3.8.sh [tag]
cd /src/infra/docker && bash build-celery.sh [tag]

Por cada app de producción (colegio-emanuel, etc):
cd /src/infra/ubuntu7/XXX && bash install_prod.sh [tag]

DEMO:
cd /src/infra/ubuntu7/demo && bash install.sh [tag]

Por cada app de testing:
cd /src/infra/ubuntu7/XXX && bash install_test.sh [tag]

RESETEAR LOGOS: 
sudo git restore images/logo192.png
sudo git restore images/logo512.png
```

##### CELERY #####

[http://colegioemanuel.edua.ar:5558](http://colegioemanuel.edua.ar:5558)

[http://testcolegioemanuel.edua.ar:5557](http://testcolegioemanuel.edua.ar:5557)




# Release UBUNTU 8 - DONWEB - (códgio) #

```
ssh -p5353 root@200.45.208.145, oLQW%GA33aN8/J
nodo:yoga001

```


# Release UBUNTU 9 - DONWEB - (volúmenes y mysql) #

```
ssh -p5202 root@200.45.208.169, pi7YhW&e_9-Hg4
nodo:yoga001

```

# Branch de cada instancia #

## Beta ##

* test (fameghino)
* sis (fameghino)

## Master -> Stable ##

* soporte
* demo
* escueladelencuentro
* colegioemanuel



# Versiones #

## Taggear codigo en repositorio ##


```
Asignar un número de versión: Convención para el formato: mayor.menor
mayor: el software sufre grandes cambios y mejoras. Se aumenta secuencialmente.

menor: el software sufre pequeños cambios y/o correcciones de errores. Fecha expresada en yymmdd de instalación.
```


Convención: 
```
verision: X.Y.Z.b
X cambio de version, esteticos, muy notorios.
Y cambios en master
Z cambios en beta
b cambios hotfix

Otra alternativa:
X cambio de año
Y cambio de mes
```



## Git releases ##
http://aprendegit.com/git-flow-release-branches/


## Organizar Branches ##
https://danielkummer.github.io/git-flow-cheatsheet/index.es_ES.html
https://nvie.com/posts/a-successful-git-branching-model/