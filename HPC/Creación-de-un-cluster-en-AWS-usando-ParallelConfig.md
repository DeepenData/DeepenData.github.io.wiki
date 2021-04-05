> **TL;DR:** AWS + Parallel Cluster = SLURM - dificultades

Lo primero que debemos considerar en computación distribuida es que esta es _distribuida_ en varias maquians de computo, ie. un cluster. 

Podemos crear un cluster fisicamente, comprando varias computadoras y poniendolas en red. 
Esto es poco práctico, especialmente en pandemias. 
La solución: usamos la nube en AWS. 

Aqui, el equivalente a las maquinas son las instancias, que son recursos asignados como maquinas virtuales por el hipervisor de AWS. 
Existen varios tipos, y esto resulta util cuando queremos probar distintas configuraciones de infraestructura; eg. maquinas de mayor capacidad, más RAM, con o sin GPU, etc. 

Podemos crear las instancias manualmente, como animales, o podemos usar herramientas para crear _Infrastructure as Code_ (IaC) para solo dar una especificación y dejar que AWS se encargue del resto. 
La herramienta a usar en este caso es **AWS Parallel Cluster**, una utilidad escrita en Python que se encarga de desplegar configuraciones segun un simple esquema descriptivo. 

[Instrucciones para descargar e instalar AWS Parallel Cluster](https://docs.aws.amazon.com/parallelcluster/latest/ug/install.html) - 
[Documentación completa](https://docs.aws.amazon.com/parallelcluster/latest/ug/what-is-aws-parallelcluster.html)

Una vez instalada, podemos crear una configuración con `pcluster configure`, lo que abre un wizzard que nos pregunta que parametros queremos. 

En el caso de uso, estamos intentando replicar el cluster de Leftratu, pero tenemos consideraciones prácticas que acatar. 
- Usamos _CentOS 8_ como sistema operativo y _SLURM_ como gestor de workloads. 
- Usamos una instancia `t3.medium` como Master, siendo esta una balance adecuado de capacidad y costo
- Usamos instancias de computo `c5.12xlarge`, las más similares a la arquitectura 2 x Intel Xeon de los nodos Leftraru
	- Definimos una cantidad de nodos de 0 a 10, la cual es dinamicamente escalada
	- Usamos instancias `spot`, más economicas que las instancias bajo demanda
- Opciones menores:
	- Usamos la region `us-west-2` porque es la misma donde tenemos el Bucket de S3 con nuestra data a analizar. Transferencias en la misma region son gratis. 
	- Definimos un key, que en este caso fue `manu-oregon.pem`, pero podemos añadir otros desde master creado
	- Minimizamos la exposición dejando solo el nodo Master en una IP pública, los Worker se encuentran en una VPC privada  

Así, generamos un `magi-01-config`, disponible (y versionado) [aquí](https://gist.github.com/manu-mg/14e8f0d4af6edb0f053293f8307dbdf6). 

Luego, usamos `pcluster create -c magi-01-config magi-01` para lanzar nuestro cluster a la existencia. 
Esto demora un poco, así que ve a preparar té o algo. 
Puedes usar `pcluster status magi-01` para ver cuando el proceso ha terminado. 

### Versionado y acceso al cluster

> **TL;DR:** Git + IaC = _respawn points_ si algo se incendia

Una ventaja de _IaC_ es que podemos mantener un historial de cambios de la infraestructura, y podemos replicar facilmente esta en caso de querer expandir capacidad o de que algo explote. 

Como este archivo es relativamente simple, podemos almacenarlo en Github Gist, tal y como esta [puesto anteriormente](https://gist.github.com/manu-mg/14e8f0d4af6edb0f053293f8307dbdf6). 
Incluso podemos configurar una acción como gatillante para que si se modifique el archivo, se modifique el cluster acorde, pero esto es mala idea en consideración de la no-observabilidad. 
Tampoco es como que modificar el cluster tome demasiado. 

```bash
# Copiando desde GitHub
gist_url='https://gist.github.com/14e8f0d4af6edb0f053293f8307dbdf6.git'
git clone $gist_url magi-01
# Actualiza el cluster
pcluster update -c './magi-01/magi-01-config' magi-01
```

Para actualizar debes detener el cluster con `pcluster stop magi-01`. 
El comando `update` se encarga de revisar si los cambios son correctos, y de aplicarlos una vez resueltos los posibles errores. 
Esto demora menos que la creación inicial, y despues de unos minutos puedes usar `pcluster start magi-01` para volver a encender el sistema. 

> El cluster entero se puede re-crear con `pcluster create -c './magi-01/magi-01-config' magi-02`

### Adendum: ingeniería inversa de Leftraru

Por información recopilada en medios de noticias internas del NLHPC, medios de prensa, y la Wiki del NLHPC, _Leftraru_ cuenta con: 

- Una partición genera de 48 workers
- Cada nodo de computo (worker) cuenta con dos procesadores _Intel Xeon Gold 6152_, haciendo un total de **44 nucléos por worker**
	- Adicionalmente, **son procesadores Intel**
- Utiliza **CentOS** (versión inespecificada) como sistema operativo
- Utiliza **slurm** como gestor de Workloads
	- Esto **limita el uso de contenedores**, dado que Kubernetes y Docker suelen necesitar privilegios de _root_. 
	- Aún no está del todo descartado, dado que este _root privilege_ es realmente el unico limitante. Si usamos una _daemon_ o _daemonless_ que no requiera privilegios podria funcionar, pero ¿es necesario?
- Utiliza **L(ua)Mod** como gestor de modulos y dependencias
	- **Miniconda 3** está disponible, así que podemos usar ambientes replicados en Conda
		- No son tan cool como usar contenedores

- Alternativamente, la partición _slims_ cuenta con 128 workers de 10 núcleos, para un total de 1280 núcleos. 
	- Tiene menos RAM por worker, pero es no parece ser un limitante para nuestros analisis
