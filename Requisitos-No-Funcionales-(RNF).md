## 2.1 Plataforma y Arquitectura

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
</head>

<body link="#467886" vlink="#96607D">


Identificador | Nombre | Descripción | Meditación
-- | -- | -- | --
RNF-001 | Plataforma de desarrollo | El sistema debe desarrollarse en Java   utilizando Spring Boot para el backend . | Cumplimiento total si el proyecto   compila y ejecuta bajo Spring Boot 3.x.
RNF-002 | Base de datos | El sistema debe usar MongoDB para   almacenar información de usuarios, reservas, cupos y transacciones. | Conexión estable y consultas   exitosas en la base de datos para todas las funcionalidades clave.
RNF-003 | Patrón de arquitectura | El sistema debe seguir el patrón MVC (o   Arquitectura de Capas) para mantener la separación entre la lógica, los datos   y la presentación. | Revisión estructural del código y   carpetas que demuestre la correcta división de responsabilidades.
RNF-004 | Servicios REST | El backend debe   exponer sus funcionalidades mediante servicios   REST para realizar operaciones CRUD (Crear, Leer,   Actualizar, Borrar). | Respuesta HTTP 200 OK en el 99% de   los puntos finales   finales de prueba.
RNF-005 | Entorno de Despliegue | La aplicación debe estar preparada   para ser contenida (Docker) para   facilitar su implementación en cualquier entorno de nube. | Existencia de Dockerfile funcional y   exitoso implementado en un contenedor.

</body>

</html>


## 2.2 Seguridad y Fiabilidad
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<body link="#467886" vlink="#96607D">


Identificador | Nombre | Descripción | Meditación
-- | -- | -- | --
RNF-006 | Cifrado de Contraseñas | Todas las contraseñas de usuario y   administrador deben ser almacenadas utilizando BCrypt o un   algoritmo de hash seguro. | Auditoría de la base de datos que   muestrea el uso de un algoritmo de hash seguro con salting para las   contraseñas.
RNF-007 | Validación de credenciales | El sistema debe validar las   credenciales del usuario antes de permitir el acceso a su información   personal. | Validación correcta del usuario   en$\leq 1 \text{ segundo}$.
RNF-008 | Protección de datos de pago | El sistema no debe   almacenar datos sensibles de tarjetas de pago (Conforme a   PCI DSS). | Confirmación de que solo se guardan tokens de   transacción, nunca datos de tarjeta, por el equipo de seguridad.
RNF-009 | Fiabilidad del LPR | La precisión del sistema de   reconocimiento de matrículas (LPR) debe ser de al menos 98% en   condiciones normales de luz. | Pruebas de campo que confirman el   éxito del reconocimiento en 98 de 100 vehículos.



</body>

</html>


## 2.3 Rendimiento y Disponibilidad
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
</head>

<body link="#467886" vlink="#96607D">


Identificador | Nombre | Descripción | Meditación
-- | -- | -- | --
RNF-010 | Tiempo de respuesta de búsqueda | El tiempo de respuesta para la búsqueda de   tazas disponibles no debe exceder los 2 segundos . | Pruebas de carga que confirman que   el 90% de las transacciones de búsqueda se completan en menos de 2 segundos.
RNF-011 | Tiempo de validación de acceso | El tiempo que tarda el sistema en validar el   código QR/Matrícula y activar la barrera no debe exceder los 500   milisegundos . | Medición de tiempo de extremo a   extremo (escaneo/lectura a activación de barrera).
RNF-012 | Disponibilidad | El sistema debe garantizar una   disponibilidad del 99,5% de su   tiempo de operación. | Monitoreo continuo que registra   menos de 43.8 horas de inactividad por año.



</body>

</html>

## 2.4 Usabilidad
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
</head>

<body link="#467886" vlink="#96607D">


Identificador | Nombre | Descripción | Meditación
-- | -- | -- | --
RNF-013 | Compatibilidad Móvil | La interfaz de usuario debe ser   totalmente responsiva y utilizable desde dispositivos móviles (iOS y   Android). | Pruebas de usabilidad en al menos   un dispositivo de cada sistema operativo (iOS/Android) con éxito del 100%.



</body>

</html>

