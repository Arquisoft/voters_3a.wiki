# 20016/03/3 Acta de reunión

## Votación para un Referéndum o no...

Profesores:
El diseño debe tener la máxima adaptación posible y poder crecer por todos lados (Sobre todo las cosas opcionales). Si en algún momento se debe elegir entre 2 caminos, razonar por que se ha elegido ese camino y por que no el otro. 

Sacar votos a favor, contra (si no), nulo. Y recordar que a veces hay sistemas correctores de votos. No se aplicará pero el sistema debe permitirlo. 

Senado (elección abierta, se elije a que senadores 1 a 1) y Congreso (voto lista cerrada, grupo de personas no divisible). 

En el diseño debe tenerse en cuenta la seguridad, **aunque luego la implementación sea vacía. **

Si alguien vota 2 veces hay que decidir que hacer. Ignorar uno, si vota electrónico no salga en la lista de físico, poner un pc que controle quien voto electronicamente. 

Voto y votante no estarán en su tabla. Debe haber un sistema de transacción que garantice que un votante ha votado, ya que se puede caer a mitad de operacion... ¡savepoints y rollback!

No se entrega código, como mucho prototipos que NO se pueden usar para el sistema real. 

### ENTREGA: El 17/3/16 ANTES de la clase: 
### Respetar el estilo dado por que se deben unificar con el otro grupo. 


> ### AQUILINO:
>     Quiero que la solución sea los más flexible posible para que pueda, de manera sencilla adaptarse a cualquier entorno de votación.
>     Quiero que la solución sea lo más barata posible (no tengo muchos presupuesto para la solución).
>     Quiero que sea muy segura, y que se garantice que los votos y los votantes no se registran de manera que pueda saberse quien voto a quien.
>     Quiero que no se pierdan votos por fallos en el sistema, si votan X personas habrá X votos en total.

> Ya sabéis, soy un Stakeholder y pido....vosotros sois ahora los Arquitectos y tendréis que tenerme en cuenta, pero ¿Cuánto podréis satisfacer mis requisitos? ¿Cuáles son imprescindibles? ?¿cuáles son negociables?

> Por otro lado (y este requisito es no negociable), debe haber una correspondencia absoluta entre la arquitectura y lo que implementéis. Cada artefacto de la arquitectura tiene que corresponderse con alguna pieza de código...(esto lo preguntaré durante la presentación y lo valoraré)

### Software:
https://ap.visual-paradigm.com/school-of-computer-science--university-of-oviedo

### Step by step
1. Buscar stakeholders 
2. Identificar RNF y RF
3. Pasar RNF a atributos
4. Convertir a escenarios MEDIBLES. 
5. Vistas suficientes para cubrir todos los escenarios. (2 a 4,5) (al dividir el trabajo se pierden vistas, asegurarse que no pasa...) (Si hay vistas dinámicas, no volverse muy loco con ellas, no pide detalle de cada vista dinamica)

