> **TL;DR:** usa S3 para los resultados serializados de 10 GB. Usa git para el código.  
> aws s3 sync resultados s3://resultado ; aws s3 cp s3://resultado resultado_local

Si bien podemos usar Github para almacenar objetos de hasta 50MB, los respositorios gratuitos tienen un limite en 2GB, por lo que es recomendable solo mantener el texto ahi. 

Para almacenar archivos binarios, como los _pickles_ serializados de Python, es mejor utilizar una carpeta excluida de sincronización con Github (aunque de desplegar nuestro propio hub seria posible guardar y mantener un control de cambios de estos binarios), y sincronizar esta carpeta con S3. 

Existen distintas formas de llegar a este resultado: 
1. Simplemente usando `aws s3 sync <carpeta> <s3://bucket/carpeta>` al final de la generacion de los resultados, para sincronizar los cambios nuevos desde ahi hacia S3
	- Alternativamente, `aws s3 cp <archivo individual> <s3://bucket/carpeta>`  para archivos individuales
2. Usar un _mount_ como [goofys](https://github.com/kahing/goofys/) para conectar directamente S3 como una carpeta en el Master. 
	- No es del todo una buena idea, dado que los logs pueden llegar incompletamente, y tendrias varias transferencias de resultados incompletos que en el peor de los casos causan corrupción del archivo, o que cuentan como llamadas a la API de S3. 
	- En general, es mejor usar esto para importar data, no exportar resultados, aunque funciona

En S3 esto esta disponible para otras instancias EC2 en AWS, o para descargar con el **AWS-CLI** en maquinas personales

Adicionalmente, S3 permite control de versiones, pero esto puede resultar innecesario para objetos tipo _writte once, read many_
