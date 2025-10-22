.. _configuration:
Configurar

Antes de poder enviar mensajes, es fundamental configurar correctamente la conexión con su proveedor de SMS.
Navegue a SMS Marketing > Ajustes SMS España.
La pantalla de configuración está dividida en varias secciones:
Configuración de la API
Estos son los datos de autenticación para conectar con su proveedor.
API Username: Su nombre de usuario de la API, proporcionado por el proveedor de SMS.
API Password: La contraseña o clave secreta asociada a su cuenta de API.
URL del Endpoint de Envío: La URL específica a la que Odoo enviará las peticiones para enviar SMS.
Remitente por Defecto: El nombre o número que aparecerá como remitente.
Configuración de Entrega (DLR)
Esta sección es crucial para que Odoo pueda recibir actualizaciones sobre el estado de los mensajes enviados.
URL del Webhook DLR: Esta es la URL que debe copiar y pegar en el panel de configuración de su proveedor de SMS.
Máscara DLR: Un valor numérico que le dice al proveedor qué tipos de notificaciones de estado desea recibir. El valor por defecto (19) es el recomendado.
Seguridad del Webhook DLR
Para proteger su sistema de peticiones no autorizadas:
Webhook Secret Token: Un token único generado por Odoo que se añade a la URL del webhook.
Webhook HMAC Secret: (Opcional, pero recomendado) Una clave secreta adicional para generar una firma digital en cada petición de DLR y verificar su autenticidad.
Opciones Avanzadas y Worker
Aquí puede ajustar el comportamiento de los envíos:
Activar Mensajes Flash: Si se marca, los SMS aparecen directamente en la pantalla del destinatario.
Activar Periodo de Validez: Define un tiempo máximo (en minutos) durante el cual la red intentará entregar el mensaje.
Codificación de Datos (DCS): Permite elegir entre GSM (texto estándar) y UCS-2 (caracteres especiales y emojis).
Frecuencia del Worker: Define cada cuántos minutos se procesará la cola de envíos.