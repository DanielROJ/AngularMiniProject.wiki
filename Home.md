## Angular Mini Project

### Frontend : Angular - Bakend: Node js
![](https://github.com/DanielROJ/AngularMiniProject/blob/master/ImagesWiki/neonNode.png)  - - - - -  ![](https://github.com/DanielROJ/AngularMiniProject/blob/master/ImagesWiki/angularNeon.png)
#### Tecnologias utilizadas:
##### Frontend:
● Angular 6+
● CSS - Framework (BootsTrap)
● Html 5.
##### Backend (REST) :
● Node js - Framework (Express .js)
● ORM sequelize js
Database:
● POSTGRESQL 10.1
Protocol:
● Http
Media:
● JSON

#### Explicacion Construccion
##### Backend:
Primero se implementó una base de datos relacional en postgresql, esta permite
contener la integridad de los datos en una escalabilidad futura permitiendo siempre
mantener la relación de origen de datos, aunque para esta versión solo se realizó
la creación de una tabla, esta se puede normalizar y indexar para búsquedas más
eficientes a futuro. Para el servidor (Web o de Aplicaciones) se utilizó Node js con
ayuda del framework Express que permite subir el servidor en minutos, por lo tanto
se escoge tanto por desarrollo ágil y rendimiento en procesamiento de peticiones de
entrada y salida, como ventaja añadida maneja javascript, por lo tanto se puede
establecer en un mismo lenguaje con el FrontEnd. Para la comunicación del servidor
con la base datos se establecieron dos formas, la primera con sentencias sql para
realizar el CRUD o para mayor rapidez y seguridad se puede utilizar un ORM
(​ Object Relational Mapping)​ , una herramienta y técnica de programación orientada
al manejo de objetos que gestiona el CRUD de una forma rápida, fácil y segura.Como detalles agregados a la construcción del Backend, se estableció la recepción
de peticiones y respuesta en de formatos json, se configuraron las cabeceras
CORS, por si hace solicitudes a la api desde diferentes dominios, por ultimo, manejo
de excepciones en cada módulo, para mejorar el servicio se puede hacer el uso de
interceptores es las peticiones para manejo de tokens de seguridad en la
peticiones.
El diseño del sistema está orientado a:
Modelo(ORM) - Vista(routes API) - Controlador(Middlewares, Controllers)

##### FrontEnd:
Para el desarrollo de las vistas se utilizó Angular, donde el CRUD se dividió en dos
componentes ( primero (UPDATE,CREATE), segundo(DELETE,READ) ) esto se
realiza para agilizar el desarrollo, pero para futuras mejoras cada uno debería
poseer su propio componente para mantenibilidad de la funciones. Para la consulta
del Servicio Rest, se creó un servicio general de consumo global de aplicación, una
forma sencilla y válida de uso, solo se estableció la cabecera de uso de formato
json, las peticiones GET, DELETE, utilizan un flujo de datos por parámetros en la
solicitud, aunque esto es invisible para el usuario. En la maquetación, de la vistas se
utilizó HTML5 con división correspondientes en los componentes, para estilizar, se
utilizó Bootstrap (CDN), en primer lugar, por su facilidad en uso y agilidad en el
desarrollo, en modo CDN para no sobrecargar el uso de recursos para la aplicación.
Para el aviso del estado de peticiones en la interacción del usuario se usó un
componente de Angular Material.

Como detalles añadidos se utilizó, programación orientada objetos, se individualiza
cada segmento en la funcionalidades utilizando encapsulamiento de la información,
se abarca un manejo de excepciones en cada uso de los servicios y flujo de
información de la aplicación, para mejorar a futuro se puede retocar el estilo y dada
la división de funcionalidades se podrían hacer dinámicos los formularios y
búsquedas. 

#### Arquitectura del Sistema
![](https://github.com/DanielROJ/AngularMiniProject/blob/master/ImagesWiki/arquitecura.png)