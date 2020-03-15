En el enunciado del trabajo se propuso la siguiente red

![](https://user-images.githubusercontent.com/6274052/76710802-26a54580-66e9-11ea-8804-c8a5879da876.png)

a la cual se tuvo que extender a una red que representara el mismo sistema, pero con dos núcleos en vez de uno solo. El diseño al que se llegó fue el siguiente:

![](https://user-images.githubusercontent.com/6274052/76710835-74ba4900-66e9-11ea-98b2-8b8ba07aa749.png)

## Problemas
El único problema que se encontró en esta etapa fue que en el primer diseño utilizado se eliminaron los auto-loops de la red para poder utilizar el [código del monitor](https://github.com/brunoperezm/prog_concurrente_tp3/blob/master/src/main/java/Monitor.java) que ya se tenía del trabajo práctico anterior. Al ser corregido esto, se volvieron a agregar los mismos a la red, y se modificó el código para utilizar las dos matrices de incidencia I+ e I-.