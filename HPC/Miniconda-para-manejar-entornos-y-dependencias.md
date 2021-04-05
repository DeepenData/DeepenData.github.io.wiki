> **TL;DR:** podemos crear un unico entorno de Conda en computadores propios, y replicarlo en el cluster para no caer en la miseria de las dependencias

Para manejar las dependencias dentro del cluster, podemos usar entornos creados con Conda, aptos para paquetes de Python, R, Julia, e incluso algunos programas de instalación directa, como _pcluster_. 
Una de las ventajas principales es que podemos guardar la información del entorno en un archivo `.yml` y luego facilmente replicarlo. 
Es decir, podemos copiar rapidamente nuestro entorno de desarrollo al entorno del cluster. 

En este punto ya resulta relevante la documentación del [programa que estamos tratando](HPC-proyecto-metabolismo).

Asumire que _conda_ esta instalado via `module Miniconda3/4.5.12`, o siguiendo la [guía de instalación](https://docs.anaconda.com/anaconda/install/silent-mode/). 

### Re-creando un entorno de Conda

Esto es usando como ejemplo el repo y archivo de configuración del proyecto de metabolismo. 
[Configuración del ambiente](https://github.com/DeepenData/human-metnet/blob/main/source/conda_environment.yml).

```bash
# En bash, dentro de la carpeta raiz del repo, con conda activado
# conda init bash

# Crea el ambiente a partir de un archivo de configuración
conda env create -n human-metnet --file ./source/conda_environment.yml

# Activa el ambiente recien creado
conda activate human-metnet

```

Es posible instalar nuevos paquetes con `conda install <paquete>`. 

Despues de instalar paquetes, es recomendable mantener las dependencias al dia en el registro de git corriendo `conda env export > ./source/conda_environment.yml`.  
Esto sobreescribira el archivo anterior, el cual podra luego ser grabado en git via `git add ./source/conda_environment.yml && git commit -m "Actualiza el ambiente de Conda"`

### Limitaciondes de Conda 

Conda es capaz de mantener una estructura jerarquica de dependencias, y utiliza _hradlinks_ para evitar duplicar paquetes entre ambientes, por lo que al clonar un ambiente no se usa más espacio de disco. 

Sin embargo, los ambientes son dependientes de los repositorios de conda. 
Puede manejar cosas en _pip_, pero prefiere no hacerlo. 
Lo mismo con binarios instalados via _dnf_ o _apt_. 

Finalmente, algunos paquetes estan disponibles solo para ciertas arquitecturas. 
Por ejemplo, **Ray no está disponible en Windows**, sino que corre en un kernel Linux paralelo (WSL2). 

Además, el proceso de _re-crear_ ambientes puede ser tedioso en cuanto a tiempo, por lo que los contenedores pueden resultar una mejor alternativa de no ser por las limitaciones de correr como _root_. 
