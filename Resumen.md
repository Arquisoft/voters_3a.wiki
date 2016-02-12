# 2. Requisitos
Módulo VoterInfo: Comprueba que un usuario puede votar.

Los usuarios deben poder acceder al sistema para comprobar que han sido dados de alta, a partir de la información de la carta recibida. Para ello se creará un servicio Web sencillo que tome como parámetros codificados en una llamada POST el nombre de usuario y la clave, y devuelva información sobre el código de colegio electoral del votante en caso correcto o informe del error en case incorrecto. Tanto los parámetros como la respuesta se enviarán en formato JSON.

(Opcional) Se creará un sencillo interfaz de acceso en HTML para que los usuarios puedan entrar en el sistema y consultar su información.

(Opcional) Mediante negociación de contenido, se podrá utilizar otros formatos como XML

(Opcional) Se puede extender la funcionalidad para que el servicio Web permita cambiar la clave de acceso al sistema.

(Opcional) Se puede extender el sistema para contemplar aspectos de seguridad.

# 5. Atributos de calidad

# 7. Ámbito del sistema y contexto
Proceso: Voters: Se encarga de las comprobaciones de los votantes.

[VotingSystem]--queryInfo|updatePassword-->[VoterInfo]--getData|updatePassword-->[Database]

