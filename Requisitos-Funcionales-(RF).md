# Requerimientos del Sistema de Gestión de Reservas de Parqueaderos

## Requerimientos Funcionales (RF) del Sistema de Gestión de Reservas de Parqueaderos
### 1. Gestión de Usuarios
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


Identificador | Nombre | Descripción | Prioridad
-- | -- | -- | --
RF-001 | Registro de usuario | El sistema debe permitir a los   usuarios registrarse   proporcionando nombre, correo electrónico y contraseña, validando que el   correo no esté duplicado y tenga un formato válido. | Alta
RF-002 | Inicio de sesión | El sistema debe permitir a los   usuarios iniciar sesión ingresando   su correo electrónico y contraseña previamente registrada. | Alta
RF-003 | Recuperación de propiedad | El sistema debe permitir recuperar la   contraseña mediante el envío de un enlace de restablecimiento al   correo electrónico registrado del usuario. | Medios de comunicación
RF-004 | Cierre de sesión | El sistema debe permitir cerrar   sesión de forma segura, invalidando la sesión activa del   usuario. | Alta



</body>

</html>


### 2. Gestión de Reservas y Pagos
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


Identificador | Nombre | Descripción | Prioridad
-- | -- | -- | --
RF-005 | Distribución de cupos | El sistema debe permitir al usuario buscar la   disponibilidad de cupos por fecha y hora deseada (ingreso y salida). | Alta
RF-006 | Selección de cupo | El sistema debe permitir al usuario seleccionar una taza   específica   de entre los disponibles en el mapa. | Alta
RF-007 | Reserva anticipada | El sistema debe permitir al usuario reservar un cupo con   anticipación   (hasta un día antes) y que esta reserva quede bloqueada. | Alta
RF-008 | Cálculo de tarifa | El sistema debe calcular la tarifa total de la reserva   basándose en el tiempo de duración y la tarifa por hora vigente. | Alta



</body>

</html>



### 3. Control de Acceso y Notificaciones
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


Identificador | Nombre | Descripción | Prioridad
-- | -- | -- | --
RF-013 | Control de Acceso (QR) | El sistema debe validar el   código QR de la reserva en el punto de ingreso para permitir o   denegar la entrada. | Alta
RF-014 | Reconocimiento de Matrícula (LPR) | El sistema debe integrarse con un   sistema LPR para leer la matrícula del vehículo al ingreso   y salida. | Medios de comunicación
RF-015 | Validación de Acceso por Matrícula | El sistema debe comparar la   matrícula leída con la registrada en la reserva activa para   permitir el acceso. | Medios de comunicación
RF-016 | Registro de\/Salida | El sistema debe registrar la   hora exacta de ingreso y salida del   vehículo asociado a la reserva. | Alta
RF-017 | Envío de notificación | El sistema debe enviar un   correo electrónico al usuario con los detalles de la reserva   después de una transacción exitosa. | Alta
RF-018 | Notificación de recordatorio | El sistema debe enviar un correo   electrónico de recordatorio al usuario   un tiempo antes de la hora de inicio de su reserva. | Medios de comunicación



</body>

</html>

### 4. Gestión de Administración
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


Identificador | Nombre | Descripción | Prioridad
-- | -- | -- | --
RF-019 | Panel de control de cupos | El sistema debe permitir al   administrador visualizar en tiempo real el estado de ocupación de cada   taza (Libre, Reservado, En Uso). | Alta
RF-020 | Gestión de tarifas | El sistema debe permitir al   administrador configurar y actualizar la tarifa por hora del   parqueadero. | Alta
RF-021 | Generación de informes | El sistema debe generar informes   detallados de ingresos por día, semana y mes, así como el historial de   ocupación . | Alta
RF-022 | Gestión de responsabilidades Admin | El sistema debe permitir al   administrador principal crear, editar y desactivar cuentas de   administrador para el personal de gestión. | Medios de comunicación



</body>

</html>
