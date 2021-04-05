> **TL;DR:** _SLURM_ es la cosa que se encarga de mandar nuestros trabajos a los Workers que le pidamos. Si lo enojamos, nos dejara en una fila de espera igual de nefasta que las de los permisos de circulación y licencias de conducir  
> sbatch cosa_slurm.sbatch; squeue; sinfo --Node --long

[_Simple Linux Utility for Resurce Management_](https://slurm.schedmd.com/) es un gestor de workloads para clusters de computación de alto rendimiento. Básicamente, se encarga de distribuir los trabajos y agendarlos para maximizar el uso del cúster, incluyendo cosas como reservas de tiempo, reservas de recursos, etc. 

Luego, se encarga de ejecutar las multiples instancias de un programa paralelo en los nodos especificados; y otras cosas utiles como manejar los logs del tiempo de uso y los mails de alerta en caso de que todo explote. 

## Comandos

- Manejo y alocación de trabajos
	- [[HPC-slurm-sbatch]] envia un script para alocación y posterior ejecución. 
	- **salloc** crea un trabajo para alocación y crea una shell para usar los recursos en modo interactivo; eg. si tienes que debugear algo y trabajas en un Worker
	- **srun** crea un trabajo y lanza un step
	- **sattach** conecta el stdin/out/err de un trabajo existente
	- **scancel** permite cancelar trabajos
	- **scast** permite transferir archivos a los Workers. No es tan necesario, si tienes otras herramientas que se encarguen de eso. 
- Información sobre condiciones del cluster
	- **sinfo** tiene resumenes del uso y disponibilidad de recursos dentro del cluster
		- `--Node` da un listado de nodos y su utilización
	- **squeue** da información sobre los trabajos
		- `-i60` reporta trabajos en ejecución cada 60 segundos 
	- **sview** permite reportar el status del clsuter y trabajos con una GUI. 
		- **smap** es similar, pero más limitada, basada en una TUI con _curses_. 
	- **sreport** da información sobre el uso de recursos por cluster, partición, usuario, etc. 
	- **sprio** da información sobre los factores que afectan la prioridad de un trabajo. Basicamente, nos explica porque nuestro trabajo se ejecutara en 5 semanas. 

Existen más herramientas para administradores de sistemas, que tienen que ver con las cuentas, uso, y basicamente lo que pagan los usuarios. 
De momento omito esto, porque los clusters en AWS son de uso exclusivo, no compartido entre varios usuarios. Simplemente se crean más clusters. 

## Contras

- Nativamente, Slurm tiene problemas para correr contenedores de Docker o Kubernetes, principalmente porque estos requieren privilegios de administrador
<!-- - En ocasiones es tan intuitivo como un [Plumbus](https://rickandmorty.fandom.com/wiki/Plumbus) -->

## Plugins

Los plugins son objetos dinamicamente linkeados en runtime, segun la configuración inicial. Es decir, son como los ambientes de Conda. 