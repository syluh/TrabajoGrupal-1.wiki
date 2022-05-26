![image](https://user-images.githubusercontent.com/56032735/120117919-4f322780-c155-11eb-86b1-415562139384.png)
# Universidad Técnica Particular de Loja
### Intregrantes: Víctor Carrión y Adrián Rivera
### Uso de Threads y del modelo de actores en java

### Concepto de Threads

Una thread es un único flujo de control dentro de un programa. Algunas veces es llamado contexto de ejecución porque cada thread debe tener sus propios recursos, como el program counter y el stack de ejecución, como el contexto de ejecución. Sin embargo, toda thread en un programa aún comparte muchos recursos, tales como espacio de memoria  y archivos abiertos. Threads también son llamadas procesos livianos (lightweight process).

En Java los hilos están encapsulados en la clase Thread. Para crear un hilo tenemos dos posibilidades: Heredar de Thread redefiniendo el método run(). Crear una clase que implemente la interfaz Runnable que nos obliga a definir el método run().

### Concepto del modelo de actores

Es un modelo conceptual de comunicación concurrente basado en lo que se llaman “actores”. ¿Y qué es un “actor”?, un actor es un proceso computacional con una dirección. Esta dirección es como si tu le enviaras un mensaje al Actor. Es el equivalente a una dirección de correo. Como en el correo, los actores pueden tener diferentes direcciones o una sola dirección. Tu también le puedes asignar una sola dirección a múltiples actores. De esta manera es como puedes escalar tu aplicación para que pueda cumplir los requisitos de tráfico si un actor no es suficiente.