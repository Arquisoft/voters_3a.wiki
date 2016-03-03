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

Hay Votos en BLANCO y ANULADOS para los de recuento. Y solo blancos en el sistema de votación. 

### ENTREGA: El 17/3/16 ANTES de la clase: 
### Respetar el estilo dado por que se deben unificar con el otro grupo. 

### Software:
https://ap.visual-paradigm.com/school-of-computer-science--university-of-oviedo

### Step by step
1. Buscar stakeholders 
2. Identificar RNF y RF
3. Pasar RNF a atributos
4. Convertir a escenarios MEDIBLES. 
5. Vistas suficientes para cubrir todos los escenarios. (2 a 4,5) (al dividir el trabajo se pierden vistas, asegurarse que no pasa...) (Si hay vistas dinámicas, no volverse muy loco con ellas, no pide detalle de cada vista dinamica)


> ### AQUILINO:
>     Quiero que la solución sea los más flexible posible para que pueda, de manera sencilla adaptarse a cualquier entorno de votación.
>     Quiero que la solución sea lo más barata posible (no tengo muchos presupuesto para la solución).
>     Quiero que sea muy segura, y que se garantice que los votos y los votantes no se registran de manera que pueda saberse quien voto a quien.
>     Quiero que no se pierdan votos por fallos en el sistema, si votan X personas habrá X votos en total.

> Ya sabéis, soy un Stakeholder y pido....vosotros sois ahora los Arquitectos y tendréis que tenerme en cuenta, pero ¿Cuánto podréis satisfacer mis requisitos? ¿Cuáles son imprescindibles? ?¿cuáles son negociables?

> Por otro lado (y este requisito es no negociable), debe haber una correspondencia absoluta entre la arquitectura y lo que implementéis. Cada artefacto de la arquitectura tiene que corresponderse con alguna pieza de código...(esto lo preguntaré durante la presentación y lo valoraré)

> ### LABRA 
> Sistema de votación. Este módulo será realizado por los equipos que han realizado el subsistema Censuses en el primer entregable
> Sistema de Recuento y publicación de resultados. Este módulo será realizado por los equipos que han realizado el subsistema Voters en el primer entregable.

`APUNTES TOMADOS EN CLASE POR CARLOS`
	`SEGUNDO ENTREGABLE ASW`

`diseñar arquitectura para el sistema.`
`Manejamos los stakeholders`
`el primero qeu aparece es el otro grupo(censuses).`
`Tienen que coincidir para poder hacerlo.`
`Definir la arquitectura de nuestro sistema, con lo que hemos hecho nosotros.`
`Hay que entregar finalmente un pdf.`
`Tenemos que ponernos de acuerdo con el otro grupo para la documentación también.`

`SISTEMA DE VOTACION`

`Se encarga del proceso electoral, desde que empiezan hasta el dia que se vota`
`tiene qeu haber una junta electoral que es la que tiene poder absoluto.`

`Las votaciones se realizan en un tiempo concreto, se abre a una hora la votación y se cierra de forma automatica.`
`Si hay un usuario que tarda mucho en votar y llega la hora del cierre, tieen que permitir igualmente votar, ya que lo estaba haciendo en el plazo`
`permitido.`

`Ponernos de acuerdo en la base de datos, tanto la plataforma, las tablas, etc`

`No puede saberse quien voto qué cosas.`
`En la pagina al votar si sabe quienes somos, pero al votar mis datos se van a otra parte y el voto a otra distinta.`
`No debe quedar rastro de quien voto qué, así que hay que evitar que se sepa.`

`Una vez cerrados los colegios electorales, se hace recuento`
`Se debe mostrar en tiempo real(no vale con mostrarlo de la base de datos).`
`Cada colegio electoral mostrara los resultados que tiene.`
`Hay que procurar hacer un diseño que tenga el cuenta el maximo posible de opciones (aunque no se implementen). Que sea un diseño muy flexive`
`y que el sistema pueda crecer facilmente(aquilino en la exposición preguntara seguramente "y si quisiese añadir esta opción, donde`
`habría que tocar y qué habria que hacer").`
`Hay que adaptarlo todo al final para un referendum(al final se elige entre un numero de opciones y el resultado es el resultado directo de los votos).`
`Al fina lleva a un sistema corrector, antes de dar los resultados finales(no hace falta implementarlo, pero si luego se quisiese que funcionase`
`ya estaria ese corrector).`
`Hay que ver que tipo de voto sería, si es al senado, al congreso...(que el sistema sea flexible por si se quiere que pueda hacerse esto)`
`El sistema almacena los votos en la base de datos y luego los mostraria (sin encriptar, aunque en la realidad se encriptarian, los votos se meten sin mas`
`en la base de datos).`
`El usuario entraria con firma electronica no con nombre y contraseña sin mas (flexible, no tiene por que estar implementado, podria ser un `
`metodo que devuelva lo mismo que le llega, pero luego si fuese necesario se podria implementar ese metodo).`
`Se podria votar de forma electronica y fisica, para poder evitar que se vote dos veces por una misma persona, si se vota en persona y luego se intenta`
`por correo, el de correo se omite/borra y ya esta. Y los que votan por correo, habra que tener un checkbox para decir si vas a votar por correo, `
`y luego al ir a la mesa ya aparecería que voto asi que no le permitiría.`

`La herramienta CASE, no hace falta perder el tiempo quitando la basura que genera. (se puede quitar pero es trabajo para nada, cortar y pegar que es `
`lo eficiente, que sea bonito no es tan importante).`

`NO ENTREGAR NINGUN CODIGO EN ESTA ENTREGA.`

`DOCUMENTACION EN PDF!!`


`1 - Identificar stakeholders: Profesores, el otro grupo(censuses)`

`2 - Lista de requisitos: Funcionales(son sagrados, no se puede pasar de él) y no funcionales(primero los convertimos en atributos de calidad, `
			`escenarios que tienen que ser medibles el numero votantes y de votos tiene que ser el mismo. `
			`Al final de la votación no debería haberse perdido ningún voto)`
`3 - Una vez hechos los escenarios de calidad, hacer soluciones tecnologicas`

`Hay que documentar cada uno de los modulos igual que lo que nos entregaron en la primera práctica.`
`Hay que hacer vistas suficientes para cubrir todos los escenarios(todas las situaciones posibles en el sistema, `
`si falta algun escenario, se necesitaran mas vistas)(entre dos y cuatro vistas deberían ser suficientes para solucionarlo, `
`pero poner 5 no sería ningún problema)`


