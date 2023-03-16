# Práctica 10 de Entornos ~ Carol

## ¿En qué consiste?

En esta práctica tendremos que usar GitHub para coordinar un pequeño proyecto de programación y así ir acostumbrándonos a usarlo. Cada uno de nosotros deberá coordinar un equipo de 4 personas, asignando tareas a cada una y comprobando que el código esté bien realizado.

## Organización

Se ha creado un repositorio con un fork desde un repositorio del profesor, así como un proyecto con un tablero Kanban básico para dividir y asignar las tareas. El equipo para este proyecto se compone de Oscar, Marcos y Aitor C., coordinados por Carol.
Como el proyecto se divide en 4 grandes bloques, la división de tareas será la siguiente:
* DECIMALES: De esta parte del proyecto se encargará Aitor al completo. Se creará en la clase `Decimal`.
* STRINGS: Tanto Oscar como Marcos colaborarán en esta parte, cada uno con sus tareas asignadas. Se creará en la clase `Hilo`.
* NUMEROS: Aquí también colaborarán Marcos y Oscar para completar este bloque, cada uno encargándose de distintas tareas. Se creará en la clase `Numero`.
* ARRAYS: En este bloque, las cuatro personas del grupo aportarán una parte del código. Se creará en la clase `Arreglo`.

## Detalles
Dentro de cada uno de los bloques, hay una serie de puntos que deben ser incluídos en el código, que han sido asignados personalmente a cada uno de los desarroladores, y han de ser supervisados y validados por la coordinadora.
***

**TODOS LOS MÉTODOS DEBEN DEVOLVER EL RESULTADO, NO IMPRIMIRLO POR PANTALLA**
***


### Decimales `[Aitor]`
Dado un número decimal, habrá que crear un método para redondearlo al alza, y otro para eliminar los decimales de dicho número. Además en esta clase deberá haber un método, que si le introduces tres números, devuelva el resultado de la ecuación de segundo grado.
* Redondear el número al alza.
* Eliminar los decimales del número.
* Dados tres coeficientes, ejecutar la ecuación de segundo grado.

### Strings
En esta clase se deben hacer seis métodos que trabajes sobre Strings. Dado un string, hay que calcular su longitud, hay que pasarlo todo a mayúsculas, hay que pasarlo todo a mayúsculas y duplicar cada letra. Dado un string y una letra, hay que devolver un número indicando cuántas veces aparece dicha letra en dicho string. Por último, dados dos Strings y un número, hay que hacer un método para que ambos strings se repitan ese número de veces; y dados dos Strings, hay que eliminar del primero el segundo, es decir, borrar todas las veces que aparezca el segundo del primero.
* Calcular la longitud de un nombre `[Marcos]`
* Escribir el nombre todo en mayúsculas y todo en minúsculas (en dos métodos distintos) `[Marcos]`
* Devolver el número de ocurrencias de una letra `[Oscar]`
* Dados dos Strings distintos, hacer que se repitan las veces que informe el usuario. (Por ejemplo: Hola, Casa y 2 pasaría a ser HolaCasaHolaCasa) `[Marcos]`
* Dado un String, repetir cada ocurrencia de su letra. (Por ejemplo: NBA se convierte en NNBBAA, Madrid en MMaaddrriidd.) `[Oscar]`
* Dados dos Strings, borrar del primero las apariencias del segundo. (Por ejemplo, dado `Real Zaragoza es de la realeza` y `Real` ̧ la función devolverá Zaragoza es de la eza.) `[Oscar]`

### Números
En esta clase se recibirá un número entero, al cual se le realizarán diversas comprobaciones. Hay que hacer un método con cada comprobación. En el caso de la los 15 números de la serie de Pell se devolverá un String con los mismos. En el de la hora, también se devolverá un string. Los demás, menos el factorial (que devuelve un entero), devolverán un boolean.
* Calcular si el número es primo `[Marcos]`
* Calcular el factorial `[Oscar]`
* Dado un número en segundos, devolver horas y minutos (3680 segundos son 1 hora, 1 min, y 20 segundos). `[Marcos]`
* Devolver los primeros 15 números de la serie de Pell. `[Oscar]`
* Devolver si un número es un número de Armstrong, o no. `[Marcos]`
* Devolver si un número es un número de la suerte, o no. `[Oscar]`

### Arrays
El array recibido será un array de enteros, del cuál habrá que identificar el máximo, el mínimo, la media de todos los números del array y la mediana, así como ordenar los números de menor a mayor.
* Calcular máximo `[Marcos]`
* Calcular mínimo `[Aitor]`
* Calcular la mediana `[Carol]`
* Calcular la media `[Oscar]`
* Ordenar un Array de menor a mayor `[Carol]`
