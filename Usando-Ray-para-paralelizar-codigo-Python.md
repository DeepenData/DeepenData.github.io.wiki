> **TL;DR:** [Ray](https://ray.io/) es una libreria de Python para la ejecución de código paralelo en multiples maquinas, algo que es... complicado con _concurrent_.  
> ray.init(); funcion_paralelizada.remote(); ray.get( resultados )

### Unas pocas lineas de codigo

El principal punto de Ray es que se encarga de la paralelización suministrando una API de alto nivel; de forma que el codigo no-paralelo es prácticamente igual al codigo paralelo. 

#### No paralelizado

```python
#!/bin/python
"""Script que hace cosas interesantes"""

def funcion_interesante(a,b,c):
	# Logica interesante
	return poducto_paralelo

if __name__ == "__main__":
	# Sección con el programa a correr en si
	resultados = [] # Una lista vacia para resultados
	for data in dataset: 
		resultado = funcion_interesante( data )
		resultados.append( resultado ) # Guarda el reusltado a una lista
```

#### Paralelizado

```python
#!/bin/python
"""Script que hace cosas interesantes 𝑬𝑵 𝑷𝑨𝑹𝑨𝑹𝑨𝑳𝑬𝑳𝑶 (oh wow!)"""

@ray.remote # LINEA NUEVA
def funcion_interesante(a,b,c):
	# Logica interesante
	return poducto_paralelo

if __name__ == "__main__":
	# Sección con el programa a correr en si
	resultados = [ funcion_interesante.remote( data ) for data in dataset] # NUEVO
	resultados = ray.get( resultados ) # DEVUELVE LOS RESULTADOS
	
```

Como comentario, este código tiene errores como una tendencia a _sobre-paralelizar_, dado que se le están pasando todos los datos como procesos individuales, y el tiempo de transferencia y creación del proceso es no-trivial. 

#### Un mejor ejemplo de código  
Con la función `delta_centrality.py`

```python
@ray.remote # Usa el decorador de Ray para definir esta como la paralelizable
def delta_centrality(G, removed_nodes):
    # Logica interesante --- omite muchas lineas ---
    return centralities, breaks

if __name__ == "__main__":
	# MÁS LINEAS OMITIDAS

	INPUT_REMOVED_NODES = G.nodes # Todos los nodos
	N_WORKERS = abs(int(sys.argv[2])) if sys.argv[2] else 1 # Nucleos para procesamiento paralelo. Argumento del sistema

	# CREA UN SPLIT DEL WORKLOAD PARA EVITAR SOBREPARALELIZAR
	split_removed_nodes = np.array_split(INPUT_REMOVED_NODES, min(N_WORKERS, len(INPUT_REMOVED_NODES)//2) ) # Usa min(N_WORKERS, INPUT//2)

	# Pasa esto al object store antes que pasarlo multiples veces
	G_ray = ray.put(G) # DATASET DE TAMAÑO NO TRIVIAL

	deltas = [delta_centrality.remote(G_ray, NODES) for NODES in split_removed_nodes] # SECCIÓN QUE MANDA CODIGO PARALELO EN RAY

	## INTERLUDIO DE CENTRALIDADES BASE MIENTRAS RAY CALCULA LAS PERTURBADAS
	baseline_centralities = eight_centralities( G ) # Calcula centralidades base
	baseline_centralities = dict_list_to_numpy( baseline_centralities , G.nodes ) 

	deltas = ray.get( deltas ) # TOMA LAS RESPUESTAS DE VUELTA DEL CODIGO PARALELO

```

Esta sección de código incluye cosas como 
- Describibir el nivel de paralelización, para que cada Worker tenga un proceso de ~90 nodos, en lugar de 90 procesos de un nodo. 
	- La forma más facil de repartir una lista equitativamente es `numpy.array_split()`
- Usar `ray.put()` para subir un dataset al almacenamiento compartido replicado en todos los workers, sino el tiempo de copiar y pegar varias veces esto afecta el _performance_
- Correr proceso en el Worker mientras se espera a que Ray termine de procesar las cosas, en lugar de estar esperando a todos los resultados

### Un largo .sbatch

Una de las partes complicadas de usar Ray para encargarse de la paralelización, es que la arquitectura basada en _daemons_ de este sistema requiere que estos _daemon_ se inicien localmente en los workers. 
Es decir, hacemos un cluster virtual dentro del cluster. 

[Script adaptado de gregSchwartz18](https://github.com/ray-project/ray/issues/826#issuecomment-522116599)

```bash
#!/bin/bash
# Este script funciona para cualquier numero de nodos
# Ray se encarga de manejarlos. puedes definir este 
# parametro en la ejecución de la tarea como 
# 'sbatch submit-ray... --nodes=5'

#SBATCH --nodes=12

# Asigna todos los recursos de un nodo al proceso Ray
# el cual los maneja internamente
#SBATCH --ntasks-per-node=1
#SBATCH --gpus-per-task=0
#SBATCH --cpus-per-task=48

# DON NOT CHANGE THINGS HERE UNLESS YOU KNOW WHAT YOU ARE DOING #
# This script is a modification to the implementation suggest by gregSchwartz18 here:
# https://github.com/ray-project/ray/issues/826#issuecomment-522116599

# ACTIVA EL AMBIENTE DE CONDA
# usualmente dice que no hay que hacer cambios
conda activate human-metnet

echo "5555 INFO Empieza el setup: $(date)"

redis_password=$(uuidgen)
export redis_password

nodes=$(scontrol show hostnames $SLURM_JOB_NODELIST) # Getting the node names
nodes_array=( $nodes )

node_1=${nodes_array[0]} 
ip=$(srun --nodes=1 --ntasks=1 -w $node_1 hostname) # making redis-address
port=6379
ip_head=$ip:$port
export ip_head
echo "IP Head: $ip_head"

srun --nodes=1 --ntasks=1 -w $node_1 ./source/ray/start-head.sh $ip $redis_password &
sleep 30

worker_num=$(($SLURM_JOB_NUM_NODES - 1)) #number of nodes other than the head node
for ((  i=1; i<=$worker_num; i++ ))
do
  node_i=${nodes_array[$i]}
  srun --nodes=1 --ntasks=1 -w $node_i ./source/ray/start-worker.sh $ip_head $redis_password &
  sleep 5
done

#### SECCIÓN QUE SI EJECUTA CODIGO PYTHON Y DEMAS

ray status --address $ip_head --redis_password $redis_password

# Nucleos de computo, 48*12
N_NUCLEOS=576
MODELO='./data/stimulated_2021.json'

# EL PROGRAMA PYTHON EN SI
# Usa 'time' para obtener el timpo total de ejecución
time python -u ./source/delta_centrality.py $MODELO $N_NUCELOS

exit

```

Script `ray/start-head.sh`

```bash
#!/bin/bash

export LC_ALL=C.UTF-8
export LANG=C.UTF-8

echo "starting ray head node"
# Launch the head node
ray start --head --node-ip-address=$1 --port=6379 --redis-password=$2
sleep infinity

```

Script `ray/start-worker.sh`

```bash
#!/bin/bash

export LC_ALL=C.UTF-8
export LANG=C.UTF-8

echo "starting ray worker node"
ray start --address $1 --redis-password=$2
sleep infinity

```
