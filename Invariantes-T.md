Invariantes T
Lo primero que hicimos fue usar el análisis de invariantes de PIPE para obtener las transiciones que pertenecían a cada invariante. 
![image](https://user-images.githubusercontent.com/1294391/87883624-1840a080-c9df-11ea-90e1-7af7c849a952.png)
Resultado de análisis de T-invariante del software PIPE.
Lo que nos dice este resultado es que hay 4 invariantes, pero no nos aclara el orden de las transiciones que forman cada invariante.
En consecuencia analizamos la red para obtener el orden y descubrimos que para alguno de los invariantes puede haber más de un orden en los que se pueden suceder. 
Por ejemplo, para la primer invariante nos quedó el siguiente árbol:

![https://drive.google.com/file/d/1XqSpR-Iw3b16iHqCFL1fYtD6ttzfxIRp/view?usp=sharing](https://user-images.githubusercontent.com/1294391/76710781-f5c51080-66e8-11ea-8175-4cf28fcd8976.png)

Las invariantes de transiciones que buscaremos quedan así:
```
----------- Primera invariante de transición -------------
ARRIVAL_RATE
START_BUFFER_1
START_SERVICE_1
END_SERVICE_RATE_1
CONSUME_PENDING_TASK_TOKEN_1


ARRIVAL_RATE
START_BUFFER_1
START_SERVICE_1
CONSUME_PENDING_TASK_TOKEN_1
END_SERVICE_RATE_1

ARRIVAL_RATE
START_BUFFER_1
CONSUME_PENDING_TASK_TOKEN_1
START_SERVICE_1
END_SERVICE_RATE_1


----------  Segunda invariante de transición  ----------

ARRIVAL_RATE
START_BUFFER_2
START_SERVICE_2
END_SERVICE_RATE_2
CONSUME_PENDING_TASK_TOKEN_2


ARRIVAL_RATE
START_BUFFER_2
START_SERVICE_2
CONSUME_PENDING_TASK_TOKEN_2
END_SERVICE_RATE_2

ARRIVAL_RATE
START_BUFFER_2
CONSUME_PENDING_TASK_TOKEN_2
START_SERVICE_2
END_SERVICE_RATE_2

-------   Tercera invariante de transición -------------------

ARRIVAL_RATE
START_BUFFER_1
WAKE_UP_1
POWER_UP_DELAY_1
START_SERVICE_1
END_SERVICE_RATE_1
POWER_DOWN_THRESHOLD_1

-------------   Cuarta invariante de transición  --------------


ARRIVAL_RATE
START_BUFFER_2
WAKE_UP_2
POWER_UP_DELAY_2
START_SERVICE_2
END_SERVICE_RATE_2
POWER_DOWN_THRESHOLD_2
```
Para el primer grupo de invariantes (los 3 órdenes), el mapa de la regex, queda así

![Mapa de regex para primer invariante](https://user-images.githubusercontent.com/6274052/76689523-83cfc700-6615-11ea-860b-41fa55455414.png)

siendo la expresión regular creada, la siguiente
```regex
ARRIVAL_RATE,(.*?)START_BUFFER_1,(.*?)(?:START_SERVICE_1,(.*?)(?:END_SERVICE_1,(.*?)CONSUME_PENDING_TASK_TOKEN_1|CONSUME_PENDING_TASK_TOKEN_1,(.*?)END_SERVICE_1)|CONSUME_PENDING_TASK_TOKEN_1,(.*?)START_SERVICE_1,(.*?)END_SERVICE_1)
```

## Approach del último arrival rate

Luego nos dimos cuenta que si empezamos matcheando desde el primer arrival rate el patrón detecta incorrectamente la invariante.

En la imagen se puede observar como, al tener dos invariantes anidadas, el patrón no logra matchearlas correctamente. La primer invariante, que comienza con el primer ARRIVAL_RATE, debería terminar con el último END_SERVICE_RATE_1. Sin embargo, es detectado como si terminara con el primero, el cual corresponde a la segunda.

![](https://user-images.githubusercontent.com/6274052/76709272-5d289380-66dc-11ea-8672-127b888f8980.png)

Al ocurrir esto, si eliminaramos la invariante como es detectada, estaríamos eliminando transiciones que pertenecen a otra invariante.

Entonces cambiamos el patrón para que empiece a matchear la última coincidiencia de arrival rate, con la expresión resultante siendo:
```regex
(.*)ARRIVAL_RATE(.*?)START_BUFFER_1(.*?)(?:START_SERVICE_1(.*?)(?:END_SERVICE_RATE_1(.*?)CONSUME_PENDING_TASK_TOKEN_1|CONSUME_PENDING_TASK_TOKEN_1(.*?)END_SERVICE_RATE_1)|CONSUME_PENDING_TASK_TOKEN_1(.*?)START_SERVICE_1(.*?)END_SERVICE_RATE_1)(.*)
```

Y el arbol:
![](https://user-images.githubusercontent.com/1294391/76709217-cbb92180-66db-11ea-94a3-28c5c55486a9.png)

Podemos observar, utilizando el ejemplo anterior, como ahora sí matchea correctamente la invariante intermedia. Lo cual permite que, una vez eliminada esa invariante, no se pierdan las transiciones de invariantes que no correspondan.

![](https://user-images.githubusercontent.com/6274052/76709312-a1b42f00-66dc-11ea-83d9-f089c90e33ee.png)

## Expresión Regular finalizada:
Se puede visualizar aquí: https://www.debuggex.com/r/YyjNMVwEjgDRgdxQ
![image](https://user-images.githubusercontent.com/1294391/76710579-708d2c00-66e7-11ea-80c3-1dc6002390cf.png)


## Pruebas sobre el la red andando

Se muestran las pruebas de T-Invariantes variando las siguiente condiciones
* Tareas totales a despachar
* Arrival rate [alfa millis, beta millis]
* Service rate 1 [alta millis, beta millis]
* Service rate 2 [alfa millis, beta millis]


### Prueba 1
* Tareas totales a despachar = 100
* Arrival rate = [1,10000]
* Service rate 1 = [20,1000]
* Service rate 2  [20,1000]

