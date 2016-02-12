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

### Diagrama contextual de negocio del sistema
[VotingSystem]--queryInfo|updatePassword-->[VoterInfo]--getData|updatePassword-->[Database]

### Diagrama de flujo de datos del sistema:
[VoterInfo]<--queryInfo|updatePassword-->[Database]

# 8. Escenarios de calidad
VoterAccess, DBManagement, DBUpdate

# 9. Vistas
[]--GetVoteInfo|ChangePassword--[Voters]--getVoter|updatePasswd-->[Database]

El módulo Voters permite al usuario entrar en sesión a través del servicio web GetVoterInfo para
comprobar sus datos. Para ello Voters pide los datos al módulo DataBase a través de la interfaz
GetVoter.

Opcionalmente se puede implementar la interface ChangePassword que permite al usuario
cambiar su clave, para ello el módulo Voters solicita al módulo DataBase el cambio de clave a
través de la clase UpdatePasswd.

### Interfaces / Puertos
Voters:
- GetVoterInfo  Interface.  Servicio Web.  Este servicio se invocará a través de una petición HTTP
DataBase:
- GetVoter  Interface.  Invocación a Método. Devuelve los datos de un votante.
- UpdatePasswd  Interface.  Invocación a Método. Actualiza la clave del usuario en la base de datos.
- UpdateDB  Interface.  Invocación a Método. Inserta en la base de datos...

### Comportamiento
Componentes:
- VoterAccess (GetVoterInfo, ChangePasswoerd)
- DBManagement (GetVoter)

### Elementos
VoterAccess  Se accede a través de dos servicios web: GetVoterInfo, que permite al usuario acceder a sus datos en el sistema y (opcional) ChangePassword que permite al usuario cambiar su clave de acceso.

DBManagement  Se accede a través de dos interfaces: GetVoter, que devuelve los datos de un votante en la base de datos y (opcional) UpdatePassword, para actualizar un cambio de clave en la base de datos.

### Relaciones
El Sistema de Voto invoca VoterAccess utilizando una llamada a un servicio web que es procesada por GetVoterInfo (enviado email/contraseña) y éste accede a los datos encapsulados en DBManagement mediante la interface GetVoter. Si la combinación email/contraseña es correcta se devuelve la información del usuario en formato JSON.

(Opcional) El usuario (votante) accede a VoterAccess de forma manual al servicio web ChangePassword enviado usuario/password/newPasswod) y éste llama a la interface UpdatePassword para modificar la clave a través del componente DBManagement.

### Interfaces / Puertos
VoterAccess:
- GetVoterInfo  Interface  Servicio Web  Permite el acceso a los datos de un votante mediante la combinación email/contraseña.
- GetVI  Port  Hace la validación del usuario antes de pedir los datos.
- ChangePassword  Interface  Servicio Web  Permite el cambio de clave a un votante mediante email/contraseña/nuevaContraseña.
- ChangePass  Port  Hace la validación del usuario antes de solicitar el cambio de clave.
- UpdatePassword  Interface (Requerida) Invocación a Métodos Solicita el cambio de clave para el usuario.
- UpPssR  Port 
- GetVoter  Interface (Requerida) Invocación a Métodos Solicita la información para el usuario
- GetVR  Port

DBManagement:
- UpdatePassword  Interface  Invocación a Métodos Permite la solicitud de cambio de contraseña para el usuario.
- UpPssR  Port 
- GetVoter  Interface  Invocación a Métodos Permite la solicitud la de información para el usuario.
- GetVR  Port

### Comportamiento
Implementa un servicio web REST para gestionar las peticiones de información sobre los usuarios. La petición principal será una petición HTTP POST que se realizará a la dirección:

`<URIServicioWeb>/user`

Donde URIServicioWeb representa la URI en la que está desplegado el servicio Web. La petición POST contiene datos JSON con la siguiente estructura:

`{"login": email, "password": password}`

En caso de que la combinación (email, password) aparezca en la base de datos, la respuesta será `200 OK` con el cuerpo JSON de la forma:

`{"Name": name, "NIF": NIF, "email": email, "PollingStationCode": code}`

En caso de que la combinación (email, password) no aparezca, la respuesta será `404 Not found`.

(Optional) Se puede implementar un interfaz HTML para que el servicio Web pueda también ser utilizado por personas a través de un navegador Web convencional.

(Optional) El servicio Web puede ser extendido para permitir a los usuarios cambiar su password.

DBManagement: Encapsula todos los accesos a la base de datos mediante Hibernate.
