# Arquitectura de Computadoras.
## Examen Práctico 2.
### Link al video demostrativo: https://youtu.be/Ug2A2AJsrRk 
### Este es un programa hecho en Python y ejecutado en una Raspberry Pi que permite realizar las siguientes tareas:

### 1.- Escritura y lectura de datos.
   - Se escriben 20 diferentes datos en las 10 primeras localidades de memoria de una 24LC256. Los datos se ingresan por el usuario a través de la terminal. Los datos se etiquetan del 1 al 20.
        > a. Las localidades pares se suman y se almacena el resultado en la localidad 21.

        > b. Las localidades nones se restan y se almacena el resultado en la localidad 22.

        > c. Las localidades que son número primo se multiplican y se almacenan en la localidad 23.

        > d. Las localidades que son múltiplo de 3 se eleva cada valor al cuadrado y se suman y se almacena en la localidad 24.

### 2.- Mostrar resultados de las operaciones.
   - Se muestran los datos usados en cada operación y el resultado de la misma en una pantalla OLED.

### 3.- El usuario sobrescribe en localidades de memoria.
   - Se permite al usuario escribir a través de la terminal en las localidades 21 a 24 con los valores que decida.

### 4.- Mostrar resultado de la suma de números qué ingresó el usuario.
   - Se toma el resultado de la suma de las localidades pares y se suman los valores recién agregados a las localidades 21 a 24.
   - Se imprime el resultado en la pantalla OLED.

### 5.- Finaliza el programa.
   - Limpia la pantalla OLED.
   - Termina la ejecución del código.

### Diagrama de conexiones empleado.
![diagrama](https://raw.githubusercontent.com/Fernando74lr/Examen-2-Practico-Parte-1/main/diagrama.jpg)