# Historias de usuarios:

<table border="1">
  <tr>
    <th>IDENTIFICADOR</th>
    <td>HU001</td>
  </tr>
  <tr>
    <th>Nombre</th>
    <td>Registro de usuarios</td>
  </tr>
  <tr>
    <th>Descripción</th>
    <td>Como administrador del sistema, quiero poder registrar nuevos usuarios, para que puedan acceder a las áreas autorizadas.</td>
  </tr>
  <tr>
    <th>Criterios de aceptación</th>
    <td>
      <ul>
        <li>El administrador tendrá el poder de registrar nuevos usuarios en el sistema, ingresando su nombre, correo electrónico, rol y credenciales de acceso.</li>
        <li>Para asegurar la integridad de los datos, el sistema verificará que el correo electrónico proporcionado no haya sido registrado antes.</li>
        <li>Una vez completado el proceso de registro, se enviará un correo de confirmación al usuario para verificar su cuenta y legitimar su acceso.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <th>Mockups</th>
    <td></td>
  </tr>
  <tr>
    <th>Autor</th>
    <td>Juan José Burbano</td>
  </tr>
</table>

<br>

<table border="1">
  <tr>
    <th>IDENTIFICADOR</th>
    <td>HU002</td>
  </tr>
  <tr>
    <th>Nombre</th>
    <td>Asignación de Credenciales</td>
  </tr>
  <tr>
    <th>Descripción</th>
    <td>Como administrador, quiero asignar credenciales (tarjetas, códigos PIN o móviles) a los usuarios, para que puedan acceder a las puertas autorizadas.</td>
  </tr>
  <tr>
    <th>Criterios de aceptación</th>
    <td>
      <ul>
        <li>El administrador podrá vincular una credencial a un usuario dentro del sistema, garantizando que cada usuario tenga un acceso único.</li>
        <li>Antes de completar la vinculación, el sistema verificará que la credencial no haya sido asignada antes a otro usuario, evitando copias y/o suplantaciones.</li>
        <li>Una vez realizada la vinculación, el usuario recibirá una notificación con el entrenamiento necesario para el uso adecuado de su credencial.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <th>Mockups</th>
    <td></td>
  </tr>
  <tr>
    <th>Autor</th>
    <td>Juan José Burbano</td>
  </tr>
</table>

HU011: Configuración de Idiomas (Para Administrador, Personal de Seguridad y Usuarios)

<table border="1">
<tr>
<th>IDENTIFICADOR</th>
<td>HU011</td>
</tr>
<tr>
<th>Nombre</th>
<td>Configuración de Idiomas</td>
</tr>
<tr>
<th>Descripción</th>
<td>Como usuario, administrador o personal de seguridad, quiero poder cambiar el idioma de la interfaz, para usarla en mi idioma preferido.</td>
</tr>
<tr>
<th>Criterios de aceptación</th>
<td>
<ul>
<li>El administrador, personal de seguridad y usuarios pueden seleccionar el idioma de la interfaz (como español o inglés).</li>
<li>Los correos y notificaciones se enviarán en el idioma elegido por el usuario.</li>
</ul>
</td>
</tr>
<tr>
<th>Mockups</th>
<td></td>
</tr>
<tr>
<th>Autor</th>
<td>Juan José Burbano</td>
</tr>
</table>

HU012: Configuración de Roles (Para Administrador)

<table border="1">
<tr>
<th>IDENTIFICADOR</th>
<td>HU012</td>
</tr>
<tr>
<th>Nombre</th>
<td>Configuración de Roles</td>
</tr>
<tr>
<th>Descripción</th>
<td>Como administrador, quiero poder gestionar los roles de los usuarios (administrador, personal de seguridad, invitado), para tener un control detallado sobre sus permisos.</td>
</tr>
<tr>
<th>Criterios de aceptación</th>
<td>
<ul>
<li>El administrador puede asignar y modificar roles para los usuarios, estableciendo permisos específicos para cada rol (por ejemplo, invitado solo puede ver las puertas habilitadas).</li>
</ul>
</td>
</tr>
<tr>
<th>Mockups</th>
<td></td>
</tr>
<tr>
<th>Autor</th>
<td>Juan José Burbano</td>
</tr>
</table>

HU013: Integración con Sensores Ambientales (Para Administrador y Personal de Seguridad)

<table border="1">
<tr>
<th>IDENTIFICADOR</th>
<td>HU013</td>
</tr>
<tr>
<th>Nombre</th>
<td>Integración con Sensores Ambientales</td>
</tr>
<tr>
<th>Descripción</th>
<td>Como administrador o personal de seguridad, quiero monitorear las condiciones ambientales, como la temperatura y humedad, para garantizar el bienestar de los usuarios.</td>
</tr>
<tr>
<th>Criterios de aceptación</th>
<td>
<ul>
<li>El sistema muestra los datos de temperatura y humedad, y genera alertas en caso de condiciones extremas.</li>
<li>Toda la información de los sensores se almacena para auditorías y análisis.</li>
</ul>
</td>
</tr>
<tr>
<th>Mockups</th>
<td></td>
</tr>
<tr>
<th>Autor</th>
<td>Juan José Burbano</td>
</tr>
</table>

HU014: Acceso de Invitados (Para Administrador y Personal de Seguridad)

<table border="1">
<tr>
<th>IDENTIFICADOR</th>
<td>HU014</td>
</tr>
<tr>
<th>Nombre</th>
<td>Acceso de Invitados</td>
</tr>
<tr>
<th>Descripción</th>
<td>Como administrador o personal de seguridad, quiero poder gestionar el acceso de los invitados de forma temporal, otorgando permisos a las puertas necesarias.</td>
</tr>
<tr>
<th>Criterios de aceptación</th>
<td>
<ul>
<li>El administrador o personal de seguridad puede registrar invitados, asignarles permisos de acceso y generar un PIN o QR para que puedan acceder a las áreas autorizadas.</li>
</ul>
</td>
</tr>
<tr>
<th>Mockups</th>
<td></td>
</tr>
<tr>
<th>Autor</th>
<td>Juan José Burbano</td>
</tr>
</table>

HU015: Personalización de Mensajes de Alerta

<table border="1">
<tr>
<th>IDENTIFICADOR</th>
<td>HU015</td>
</tr>
<tr>
<th>Nombre</th>
<td>Personalización de Mensajes de Alerta</td>
</tr>
<tr>
<th>Descripción</th>
<td>Como administrador del sistema, quiero poder personalizar los mensajes de alerta, Para adaptarlos a las necesidades específicas de mi organización.</td>
</tr>
<tr>
<th>Criterios de aceptación</th>
<td>
<ul>
<li>El administrador tendrá la capacidad de personalizar el texto de los mensajes de alerta, permitiendo adaptar su contenido según las necesidades del edificio, como "Acceso no autorizado detectado".</li>
<li>Además, el sistema ofrecerá opciones para modificar el formato de las alertas, incluyendo información relevante como el nombre del edificio o la puerta afectada.</li>
<li>Los mensajes se enviarán en el idioma seleccionado por cada usuario, asegurando una comunicación clara y efectiva.</li>
<li>Asimismo, el sistema permitirá configurar el canal de envío de alertas, ya sea a través del sistema de notificaciones de la web o al correo.</li>
<li>Cualquier cambio realizado en los mensajes de alerta se aplicará en tiempo real, garantizando una actualización inmediata.</li>
</ul>
</td>
</tr>
<tr>
<th>Mockups</th>
<td></td>
</tr>
<tr>
<th>Autor</th>
<td>Juan José Burbano</td>
</tr>
</table>

HU016: Acceso a Áreas Restringidas

<table border="1">
<tr>
<th>IDENTIFICADOR</th>
<td>HU016</td>
</tr>
<tr>
<th>Nombre</th>
<td>Acceso a Áreas Restringidas</td>
</tr>
<tr>
<th>Descripción</th>
<td>Como usuario autorizado, quiero poder acceder a áreas restringidas (laboratorios, salas de servidores, etc.) utilizando mi credencial, para realizar mis tareas laborales.</td>
</tr>
<tr>
<th>Criterios de aceptación</th>
<td>
<ul>
<li>El sistema permitirá asignar permisos de acceso a áreas restringidas a usuarios específicos según su rol y responsabilidades.</li>
<li>Al intentar acceder a un área restringida, el sistema verificará la validez de la credencial y los permisos del usuario.</li>
<li>Si el usuario tiene los permisos necesarios, se le permitirá el acceso. De lo contrario, se le denegará el acceso y se registrará el intento.</li>
</ul>
</td>
</tr>
<tr>
<th>Mockups</th>
<td></td>
</tr>
<tr>
<th>Autor</th>
<td>Juan José Burbano</td>
</tr>
</table>

HU017: Monitoreo de Alarmas

<table border="1">
<tr>
<th>IDENTIFICADOR</th>
<td>HU017</td>
</tr>
<tr>
<th>Nombre</th>
<td>Monitoreo de Alarmas</td>
</tr>
<tr>
<th>Descripción</th>
<td>Como administrador del sistema y personal de seguridad, quiero poder monitorear el estado de las alarmas (incendio, robo, etc.) en tiempo real, para garantizar la seguridad del edificio y tomar acciones inmediatas en caso de emergencia.</td>
</tr>
<tr>
<th>Criterios de aceptación</th>
<td>
<ul>
<li>El sistema mostrará un panel de control con el estado de todas las alarmas (activadas, desactivadas, en alerta).</li>
<li>El administrador podrá ver la ubicación de cada alarma en un mapa del edificio.</li>
<li>El sistema registrará todos los eventos relacionados con las alarmas (activación, desactivación, alertas).</li>
<li>El administrador recibirá notificaciones en tiempo real sobre cualquier cambio en el estado de las alarmas.</li>
</ul>
</td>
</tr>
<tr>
<th>Mockups</th>
<td></td>
</tr>
<tr>
<th>Autor</th>
<td>Juan José Burbano</td>
</tr>
</table>

HU018: Acceso Diferenciado por Horario

<table border="1">
<tr>
<th>IDENTIFICADOR</th>
<td>HU018</td>
</tr>
<tr>
<th>Nombre</th>
<td>Acceso Diferenciado por Horario</td>
</tr>
<tr>
<th>Descripción</th>
<td>Como administrador del sistema, quiero poder configurar diferentes horarios de acceso para cada usuario o grupo de usuarios, para restringir el acceso a ciertas áreas fuera del horario laboral o en días específicos.</td>
</tr>
<tr>
<th>Criterios de aceptación</th>
<td>
<ul>
<li>El sistema permitirá definir horarios de acceso diferentes para cada usuario o grupo de usuarios.</li>
<li>Se podrán configurar restricciones de acceso por día de la semana y hora del día.</li>
<li>El sistema denegará el acceso a los usuarios que intenten ingresar fuera de su horario permitido.</li>
<li>El administrador podrá ver los horarios de acceso configurados para cada usuario o grupo en el panel de control.</li>
</ul>
</td>
</tr>
<tr>
<th>Mockups</th>
<td></td>
</tr>
<tr>
<th>Autor</th>
<td>Juan José Burbano</td>
</tr>
</table>
