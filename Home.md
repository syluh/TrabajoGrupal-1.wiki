![image](https://user-images.githubusercontent.com/56032735/120117919-4f322780-c155-11eb-86b1-415562139384.png)
# Universidad Técnica Particular de Loja
### Intregrantes: Víctor Carrión y Adrián Rivera
### Uso de Threads y del modelo de actores en java

### Concepto de Threads

Una thread es un único flujo de control dentro de un programa. Algunas veces es llamado contexto de ejecución porque cada thread debe tener sus propios recursos, como el program counter y el stack de ejecución, como el contexto de ejecución. Sin embargo, toda thread en un programa aún comparte muchos recursos, tales como espacio de memoria  y archivos abiertos. Threads también son llamadas procesos livianos (lightweight process).

En Java los hilos están encapsulados en la clase Thread. Para crear un hilo tenemos dos posibilidades: Heredar de Thread redefiniendo el método run(). Crear una clase que implemente la interfaz Runnable que nos obliga a definir el método run().

### Concepto del modelo de actores

 El modelo de actores tiene como objetivo facilitar el diseño de sistemas basados en concurrencia. Se basa en pequeñas entidades llamadas actores que se envían mensajes y se comportan de una manera determinada ante la recepción de cada uno.

Los actores pueden crear otros actores y tienen la capacidad de supervisar a los que crean. La creación de actores sirve para delegar tareas, lo cual es útil para aliviar reponsabilidades y diseñar un buen modelo de actores: hay que intentar que cada uno tenga el menor número de competencias posible, de tal manera que quede claro qué mensajes debe procesar cada actor, cómo deben reaccionar a los mismos y cómo deben manejar errores. Si un actor no sabe cómo manipular un error, entonces deberá pasarle el problema a su supervisor; de esta manera, se consigue que los errores sean manejados por el actor adecuado. 

Para trabajar con el modelo de actores nos ayudaremos de Akka la cual es una biblioteca de código abierto que ayuda a desarrollar fácilmente aplicaciones concurrentes y distribuidas utilizando Java o Scala aprovechando el Modelo Actor.
