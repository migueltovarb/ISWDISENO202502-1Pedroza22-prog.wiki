<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">








# Escenarios de Calidad del Sistema de Gestión de Reservas de Parqueaderos
<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/julia/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
</head>

<body link="#467886" vlink="#96607D">


N° | Atributo   de Calidad | Estímulo | Fuente | Ambiente | Respuesta   Esperada | Medida de   Éxito | Prioridad
-- | -- | -- | -- | -- | -- | -- | --
1 | rendimiento | El usuario hace clic en "Buscar   Cupos Disponibles" con un rango de 24 horas. | Autenticado | Carga Normal | El mapa de cupos y la lista de   precios se cargan correctamente. | $\leq 2 \text{ segundos}$ | Alta
2 | rendimiento | Un vehículo presenta su QR o   matrícula ante el lector de la barrera de ingreso. | Sistema de Control | Entrada/Salida | El sistema valida la reserva y la   barrera se levanta. | $\leq 500 \text{ ms}$ | Alta
3 | Seguridad | Un atacante intenta acceder a la   tabla de usuarios en la base   de datos. | Atacante Interno | Base de datos | Las contraseñas recuperadas son hashes seguros y   no pueden ser leídas. | Imposibilidad de reversión del hash BCrypt. | Alta
4 | Seguridad | Un usuario intenta utilizar un código   QR que ha sido cancelado   previamente. | Usuario | Lector de humildad | El sistema niega el acceso y muestra   un mensaje de "Código Inválido/Expirado". | Bloqueo inmediato del acceso. | Alta
5 | Disponibilidad | Se simula una caída temporal de la conexión a   la base de datos (MongoDB). | Aplicación Backend | Falla Temporal | El sistema debe reiniciar la conexión   sin mostrar errores críticos al usuario final. | Reconexión automática en$\leq 10   \text{ segundos}$. | Medios de comunicación
6 | Disponibilidad | Se registra un pico de 100 reservas   simultáneas en menos de 5 minutos. | Múltiples clientes | Carga Máxima | El sistema procesa correctamente las   transacciones sin caídas o errores de concurrencia. | Tasa de éxito del$99.9\%$de las   transacciones. | Alta
7 | Usabilidad | El usuario navega y reserva una cupo   desde un smartphone (Android o   iOS). | Usuario | su Móvil | Todos los elementos (formulario,   mapa, botones) son visibles y funcionales. | Cumplimiento del$100\%$de las pruebas   de diseño   responsivo . | Medios de comunicación
8 | Integración | Un usuario cancela una reserva que   califica para el reembolso. | Autenticado | Sistema Financiero | El sistema inicia automáticamente la transacción   de reembolso . | Correo de confirmación de reembolso   enviado$\leq 5 \text{ minutos}$. | Alta
9 | Integración | Un vehículo pasa por la cámara LPR   con condiciones   de poca luz (noche). | Sistema LPR | Producción | El sistema detecta y lee   correctamente la matrícula registrada en la reserva. | Tasa de éxito de lectura del$\geq   90\%$en condiciones de poca luz. | Medios de comunicación
10 | Mantenibilidad | Un desarrollador migra una   actualización del código a un servidor de prueba . | Administrador Técnico | Entorno de Pruebas | El sistema se despliega en el nuevo   entorno y pasa las pruebas básicas. | Tiempo de migración$\leq 30 \text{   minutos}$pecados errores. | Medios de comunicación
11 | rendimiento | El administrador genera el reporte de   ingresos para todo el año anterior. | Administrador | Servidor de Reportes | El sistema entrega el archivo   exportable (CSV/PDF) al administrador. | Generación y descarga completada   en$\leq 5 \text{ segundos}$. | Medios de comunicación
12 | Seguridad | Un intenta acceder a la información   de otra reserva manipulando el ID de usuario de la URL . | Atacante | Producción | El sistema debe validar la   pertenencia del recurso a la sesión activa y negar el acceso. | Bloqueo con código HTTP 403   (Prohibido) o 401 (No Autorizado). | Alta
13 | Usabilidad | El usuario final comete un error al   ingresar su correo o contraseña en el   login. | Usuario | Acceso | El sistema muestra un mensaje de   error claro y no ambiguo ("Credenciales incorrectas"). | Mensaje de error visible en$\leq 1   \text{ segundo}$. | Alta
14 | Disponibilidad | El sistema de envío de   correos (notificaciones/recordatorios) experimenta una falla. | Sistema de Notificación | Producción | El sistema debe registrar la falla e   intentar reenviar el correo después de   un tiempo definido. | Éxito en el reenvío$\geq 95\%$de las   veces en la segunda o tercera iteración. | Medios de comunicación
15 | Mantenibilidad | Se necesita modificar la tarifa por   hora del parqueadero. | Administrador | Panel de Gestión | El cambio se aplica de manera   centralizada y afecta solo a las nuevas reservas , sin   interrumpir las reservas existentes. | Cambio de tarifa aplicado   correctamente a las nuevas reservas en$\leq 1 \text{ minuto}$. | Alta



</body>

</html>
