# live-chat-thepulse
📌 Live Chat (Shortcode) v2.5 — README

Un plugin avanzado de Live Chat para WordPress, embebible mediante shortcode, con soporte para avatares personalizados, render optimista, adjuntos, moderación en vivo, reglas del chat, sistema de presencia, y limpieza automática de mensajes.
Desarrollado para sitios con alta interacción y estilo visual inspirado en Figma.

🚀 Características principales
✅ Chat en tiempo real vía REST API

El plugin utiliza rutas REST personalizadas para cargar, enviar y moderar mensajes sin recargar la página.

🎨 Avatares totalmente personalizados

Paletas de colores: rojo, verde, rosado, celeste, naranja y morado.

Cada paleta incluye múltiples iconos PNG.

Selector tipo “modal” con una grilla completa de avatares.

Elección persistente en localStorage.

💬 Render Optimista

Cuando el usuario envía un mensaje:

Se muestra inmediatamente en pantalla.

Al confirmarse desde el servidor, el mensaje temporal desaparece y se reemplaza por el real.

📎 Adjuntos

El chat permite:

📷 Imágenes (máx. 2MB)

📄 Archivos (máx. 5MB)

🎥 Videos (máx. 10MB)

Se suben a WordPress vía wp_handle_upload() y se muestran dentro de la burbuja.

👮 Moderación avanzada (solo administradores)

Eliminar mensajes.

Banear usuarios por 30 días (hash por IP).

Vista visual de mensajes eliminados.

Pop-ups de confirmación de acciones.

⚠️ Reglas del chat / Normas

Modal emergente con lista de normas.

SDK visual para activar la lectura obligatoria.

Join modal personalizado (nickname + aceptación de normas).

🧹 Auto-limpieza

Un cron job elimina mensajes antiguos cada 1 hora.
TTL por defecto: 3600 segundos.

👥 Contador de usuarios online

Basado en presencia por hashed IP cada 30 segundos.
Se muestra como pastilla verde flotante estilo Figma.

🛠️ Instalación

Sube la carpeta del plugin a:

/wp-content/plugins/live-chat-shortcode/


Activa el plugin en WordPress:
Plugins → Activar

Asegúrate de que WordPress pueda ejecutar WP-Cron.

Añade el shortcode en tu página o plantilla:

[live_chat room="global" max="120" require_join="1"]

⚙️ Shortcode — Opciones
Atributo	Descripción	Valor por defecto
room	Nombre del canal o sala	slc_global
max	Cantidad máxima de mensajes a mostrar	100
require_join	Forzar registro de nickname + aceptación de normas	0

Ejemplo:

[live_chat room="general" max="150" require_join="1"]

🗃️ Custom Post Type

Los mensajes se guardan en un CPT oculto:

post_type = slc_msg


Metadatos:

room

nick

text

color

avatar

figure_id

attachment

iphash

deleted

expires_at

🌐 REST API Endpoints
Método	Endpoint	Descripción
GET	/slc/v1/messages	Listado de mensajes
POST	/slc/v1/message	Crear mensaje
POST	/slc/v1/upload	Subir archivo
POST	/slc/v1/presence	Registrar presencia
GET	/slc/v1/status	Estado de ban
POST	/slc/v1/delete	Eliminar mensaje (admin)
POST	/slc/v1/ban	Banear IP (admin)
🎨 Interfaz Visual
🔹 Encabezado

Título “Live chat”

Pastilla verde centrada con contador de usuarios online.

🔹 Mensajes

Avatar circular (color + ícono PNG)

Nombre con color asociado al avatar

Texto, hora y adjuntos

Estilo Figma con fondo gris claro

🔹 Composer (Input)

Campo redondeado

Botón de enviar color verde neón

Adjuntos visibles si se habilitan

🔹 Modal de selección de avatar

Overlay centrado

Caja tipo “móvil”

Grilla completa de colores × iconos

Botón de cerrar flotante

🧱 Estructura de archivos
live-chat-shortcode/
│
├── live-chat-shortcode.php   # Plugin principal
├── assets/
│   ├── iconos_rojos/
│   ├── iconos_verdes/
│   ├── iconos_rosados/
│   ├── iconos_celestes/
│   ├── iconos_naranjas/
│   └── iconos_morados/
│
└── README.md

👨‍💻 Tecnologías utilizadas

WordPress REST API

JavaScript nativo (sin dependencias externas)

WP Cron

Custom Post Types

LocalStorage

Inline CSS/JS renderizado vía WordPress

Seguridad mediante Nonces

🔐 Seguridad

Nonce obligatorio para publicar mensajes cuando el usuario está logueado.

Sanitización rigurosa: textos, nicks, URLs, archivos.

Bloqueo de enlaces externos o palabras prohibidas (filtro anti-spam).

Baneo por IP (hash) con expiración automática.

🧪 Test y validación

Probado en PHP 7.4 – 8.2

Compatible con WordPress 5.8 – 6.7+

Funciona con cachés siempre que REST API no esté bloqueado

🗑️ Limpieza automática

El plugin limpia cualquier mensaje cuya meta expires_at sea menor al timestamp actual.

Tiempo de vida:

EXPIRE_TTL = 3600 segundos = 1 hora


Cron configurado para correr cada 5 minutos.

📝 Licencia

GPL-2.0-or-later

👤 Autor

Jose Arriaza
Versión: 0.2.5