# Cargas de trabajo paralelos para pruebas del NLHPC

> **TL;DR:** el scope del proyecto es un programa con varios scripts Python y R, corriendo distribuidamente en un cluster similar al del NLHPC. 

En un proximo proyecto del laboratorio recibiremos una _interesante_ cantidad de datos. Aproximadamente 40,000 datasets en un _span_ de varios años. 
Esto en si no es un problema, considerando que el almacenamiento es barato y ya tenemos configuraciones en AWS S3 listas para recibirlos. 

El problema viene con el analisis. 

Para cada dataset, en cada punto temporal, necesitamos crear un modelo metabolico que sera luego analizado en referencia a un modelo _sano_ y en busca de caracteristicas comunes entre modelos enfermos. 
Esto significa un ajuste por punto temporal, seguido de un analisis de sensibilidad por modelo, sumado al agregado de sets similares, y la comparación de estos con el set control y los puntos temporales anteriores. 
En resumen, una cantidad nefasta de computo. 

Pero tenemos acceso al clúster de computación del NLHPC, con cerca de 50 TFPS de procesamiento, y nuestra carga de trabajo es en principio tan _embarrassingly parallel_ que podemos procesarla con el computo de sobra del sistema. 
Aun así, este es un recurso limitado, por lo que tenemos que demostrar que nuestros programas funcionan. 

> Un trabajo _embarrassingly parallel_ es uno que puede ser paralelizado sin dificultad, o que en principio ya es paralelo.  
> Por ejemplo, el trabajo de revolver mazos de cartas puede ser distribuido en 4 personas, pasando una parte del mazo a cada una para que la revuelvan. Esto es _embarrassingly parallel_.  
> En contraparte, si se busca ordenar un mazo de cartas, este trabajo se puede dividir de forma que en principio se separen por color y tipo las cartas, y luego estas pintas puedan ordenarse. Esto requiere una cordinación y resultados intermedios, por lo que la paralelización ya no es completa ni trivial.  
> Finalmente, si el trabajo fuese anotar el orden de las cartas de un mazo desordenado, esto ya no es paralelizable. 

Otro problema: _no sabemos hacer computación paralela HPC._

Claramente, necesitamos un programa de prueba y aprendizaje antes. 
Así, como prueba de concepto, haremos otro proyecto que es similar pero con un scope más limitado: 
un programa que hace la parte del analisis de centralidades de un modelo de redes metabolicas agregadas. 
Esto significa varios scrips `.py` para analisis, varios scripts `rmd` que generan figuras y resultados, scripts `.sh` de inicialización para llamar a S3, la data, y los repositorios de código, y un `.sbatch` para mandar toda la ejecución a SLURM. 
