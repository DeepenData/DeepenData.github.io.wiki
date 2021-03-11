> **TL;DR:** ssh

El nodo Master esta expuesto en una dirección IP pública, por lo que podemos acceder via _ssh_. 

```bash
ssh centos@<IP_del_Master> -i 'keyfile.pem'
```

La IP no es estática, algo que podemos solucionar con una IP elástica de AWS, o con un servicio DyDNS que nos redirija al cúster. 

<!-- TODO: continuar cosas de configuración de DyDNS y control de acceso --> 