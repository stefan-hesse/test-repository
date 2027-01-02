# Avatour User and Best Practices Guide

## 1. Para todos los usuarios de Avatour {#for-all-avatour-users}

Si eres nuevo en Avatour, los siguientes recursos te ofrecen una introducción útil a la plataforma y sus funcionalidades:

1. [Vídeo «Cómo funciona Avatour»](https://avatour.com/how-it-works)  
Una breve descripción general de las principales funciones de Avatour y de cómo la plataforma permite una colaboración a distancia inmersiva.
2. [Preguntas frecuentes](https://avatour.com/faqs)  
Respuestas a las preguntas más habituales.
3. [Glosario](https://avatour.com/glossary)  
Definiciones de los términos y conceptos clave de Avatour que se utilizan con frecuencia.
4. Página web  
Echa un vistazo especialmente a [las características de Avatour](https://avatour.com/features), junto con las secciones dedicadas a casos de uso y sectores, para descubrir cómo Avatour puede satisfacer tus necesidades específicas.

> **Vídeos de 360° y 2D:** Avatour está diseñado para vídeos de 360°, pero también es totalmente compatible con vídeos 2D, tanto en directo como grabados. Puedes celebrar reuniones con una cámara estándar, como la de un smartphone, subir vídeos en 2D desde cualquier cámara y utilizar las funciones de colaboración e inteligencia artificial con ellos. Solo algunas funciones específicas del vídeo en 360°, como los indicadores de punto de vista (POV), no son aplicables al vídeo en 2D.

## 2. Tipos de usuarios de Avatour  {#avatour-user-types}

### 2.1 Asistentes a la reunión (no se requiere cuenta)
Los usuarios pueden unirse a la reunión sin necesidad de registrarse para obtener una cuenta de Avatour. Excepción: Si el anfitrión ha marcado la opción de configuración de la reunión «Se requiere autenticación» (véase también 4.2.1 Configuración de espacios de trabajo y reuniones) —por ejemplo, para permitir que solo los empleados internos se unan mediante el inicio de sesión único (SSO)—, la invitación del calendario indicará que los participantes deben iniciar sesión para autenticarse.

Los usuarios acceden a la reunión de la siguiente manera:

- Reciben un enlace a la reunión del anfitrión.
- Introducen una contraseña de la reunión si el anfitrión ha habilitado una.
- Los participantes pueden unirse sin una cuenta de Avatour, a menos que la reunión esté restringida y requiera iniciar sesión para autenticarse.

#### 2.1.1 Participante 

- Puede unirse e interactuar plenamente (cámara web, micrófono, chat y función de presentación).
- Máximo de 20 participantes interactivos por reunión.

#### 2.1.2 Espectador

- Puede ver la reunión y participar únicamente a través del chat.
- No puede compartir vídeo, utilizar el micrófono, realizar presentaciones, reproducir o pausar recursos, ni capturar instantáneas.
- Máximo de 10 espectadores por reunión.
- Junto con los participantes, una reunión puede acoger hasta 30 asistentes.
- Los espectadores necesitan un enlace de reunión para espectadores (véase también 4.2.1 Configuración de espacios de trabajo y reuniones)

### 2.2 Usuarios registrados

Los usuarios registrados tienen una cuenta de Avatour. Las cuentas se crean de una de las siguientes formas:

- **Invitados por el administrador:** Durante el proceso de incorporación, Avatour configura un **tenant dedicado** para la organización y crea una o más **cuentas de administrador**. A continuación, los administradores pueden **invitar a usuarios** dentro de la organización y asignarlos a **grupos**, que definen su rol en la plataforma (invitado, anfitrión o administrador). Los usuarios invitados reciben un **enlace de registro** para completar la configuración de la cuenta y establecer una contraseña.  
- **Invitados por el anfitrión:** Los anfitriones pueden añadir usuarios como **colaboradores con derechos de editor** a un espacio de trabajo. Esto consume una **licencia de anfitrión** y garantiza que el usuario tenga acceso de nivel de anfitrión.  
- **Aprovisionamiento automático mediante SSO (solo en los planes Enterprise y Business):** El IdP puede crear cuentas automáticamente. Por defecto, las cuentas aprovisionadas mediante SSO se añaden al **grupo «Invitado»**, a menos que se anule esta configuración mediante **asignaciones de grupos SAML**. Los administradores pueden seguir invitando a usuarios y asignándoles la pertenencia a grupos directamente, incluso cuando el SSO está habilitado.

**Resumen:**  

Los usuarios registrados y su pertenencia a grupos se pueden gestionar de varias formas:

- **Gestión por parte del administrador:** un administrador en la consola de Avatour puede crear usuarios y asignarlos a grupos, lo que define su rol en la plataforma (Invitado, Anfitrión o Administrador).  
- **Aprovisionamiento mediante SSO:** Para los clientes de los planes «Enterprise» o «Business» con SSO habilitado, el IdP puede aprovisionar automáticamente cuentas y asignar la pertenencia a grupos, lo que define el rol del usuario en la plataforma.  
- **Usuarios invitados por un anfitrión:** Los anfitriones pueden invitar a otros usuarios como colaboradores con rol de editor a espacios de trabajo específicos. La asignación del rol de colaborador con función de editor consume una licencia de anfitrión.

**Práctica recomendada (clientes Enterprise):**  
Para las organizaciones que prevén un gran número de usuarios que necesiten acceder a Avatour, se recomienda **integrar el inicio de sesión único (SSO)** y gestionar los usuarios y las pertenencias a grupos desde el **IdP**. Este enfoque agiliza el aprovisionamiento de cuentas, la asignación a grupos y la gestión de licencias, lo que reduce la carga administrativa y garantiza un control de acceso coherente.

#### 2.2.1 Usuarios invitados

- Se añaden al **grupo «Invitados»**.  
- Pueden **ver recursos** dentro de los espacios de trabajo en los que se les haya añadido como **colaboradores «Visores»**.  
- No pueden crear espacios de trabajo, organizar reuniones ni subir contenido.  
- Las cuentas de invitado aprovisionadas mediante SSO **se autentican a través del IdP**; no se requiere ninguna contraseña gestionada por Avatour.

- Pueden crear y gestionar espacios de trabajo, invitar a colaboradores a un espacio de trabajo, **organizar reuniones en directo** y subir **capturas rápidas**.  
- Tienen acceso al **panel de control del anfitrión** y a la **Avatour 360° Camera App** en las cámaras de 360° compatibles.  
- Pueden utilizar la **Avatour Camera Control App** para iOS y Android para controlar una Pano X V2 de forma remota, o para capturar y subir contenido con una Insta360 (véase la sección 5.4).  

##### Usuarios administradores (Grupo: Admin)

- Incluye todas las funciones de «Anfitrión», además de la administración completa de la cuenta.

**Los privilegios adicionales de administrador incluyen:**

**Gestión de cuentas**  

- Crear nuevos usuarios y asignarlos a grupos.
- Restablecer contraseñas cuando la gestión la realiza Avatour (no aplicable cuando el SSO está habilitado). 
- Ascender a los usuarios «Invitados» a «Anfitrión».  
- Desactivar usuarios (las cuentas de «Administrador» deben convertirse primero en «Anfitrión» antes de su eliminación).  
- Transferir activos de un usuario «Anfitrión» a otro durante la eliminación.

**Configuración**  

- Configurar **los ajustes de seguridad para toda la organización** relativos a los activos, los espacios de trabajo y las reuniones alojadas en la plataforma (por ejemplo, si un «Host» debe estar presente para iniciar una reunión o si se deben difuminar los rostros en todos los vídeos subidos a la plataforma).  
- Activar o desactivar **las funciones de IA** o **la grabación**.  
- Aplicar la imagen de marca de la empresa de forma coherente en toda la plataforma si se ha configurado un **dominio personalizado**.
  

**Recursos y análisis** 
 
- Ver todos los recursos subidos por cualquier usuario de la organización.  
- Revisar el uso de la plataforma en toda la organización.

---

#### 2.2.3 Permisos de los colaboradores del espacio de trabajo

Los permisos del espacio de trabajo definen lo que un usuario puede hacer **dentro de un espacio de trabajo específico**. Estos son independientes de la pertenencia a grupos a nivel de la plataforma (Invitado, Anfitrión, Administrador).

- **Colaborador editor:** Los usuarios con este permiso pueden:
    - Gestionar recursos (subir, eliminar, difuminar rostros, generar resúmenes)  
    - Gestionar la configuración de las reuniones (activar/desactivar la grabación, admitir o eliminar participantes) 
 - Programar y organizar reuniones en directo 
 - Generar informes basados en plantillas predefinidas 
 - Añadir o eliminar colaboradores del espacio de trabajo  

- **Colaborador «visor»:** Los usuarios con este permiso tienen acceso de solo lectura a los activos del espacio de trabajo. **No pueden modificar activos, gestionar reuniones ni gestionar colaboradores**, pero **pueden crear notas sobre los activos**. 
  
## 3. Para los participantes en reuniones a distancia y los visitantes del espacio de trabajo {#for-remote-meeting-participants-and-workspace-visitors}

Avatour permite a los usuarios colaborar de dos formas principales:

- **Unirse a una reunión de Avatour (colaboración sincrónica):**  
  Es posible que recibas una **invitación de calendario** para unirte a una reunión de Avatour. Durante la reunión, los participantes pueden realizar una **visita remota en directo** o revisar activos de forma sincrónica entre todos.

- **Visitar un espacio de trabajo (colaboración asíncrona):**  
  También puedes recibir una invitación como **colaborador de un espacio de trabajo** para revisar activos **de forma asíncrona** (según tu propio horario).

### 3.1 Cómo unirse a una reunión de Avatour y visitar un espacio de trabajo de Avatour {#cómo-unirse-a-una-reunión-de-avatour-y-visitar-un-espacio-de-trabajo-de-avatour}
#### 3.1.1 Cualquier dispositivo de «pantalla plana» con un navegador web {#any-flat-screen}
Puedes unirte a una reunión de Avatour desde **cualquier ordenador de sobremesa o portátil, smartphone o tableta** utilizando un navegador web.  

##### Unirse a una reunión de Avatour

> **Nota:** Para unirte a una reunión de Avatour es necesario que **concedas permisos al micrófono**. Acepta cualquier solicitud de permiso que te muestre el navegador.

1. **A través de una invitación de calendario (recomendado):** 
 - Normalmente recibirás una **invitación de calendario** con un **enlace directo para unirte** (por ejemplo: `https://avatour.live/join?s=xxxxx`).  
    - Al hacer clic en el enlace, se completará automáticamente el **código de reunión de 5 caracteres** y se le redirigirá a la reunión.
    - **Se requiere autenticación:** Algunas reuniones están restringidas a usuarios registrados. En este caso, la invitación indicará que debe **iniciar sesión para acceder a la reunión**.  
    - **Reuniones protegidas con contraseña:** Algunas reuniones pueden requerir una contraseña. En ese caso, la invitación incluirá la contraseña que debes introducir para unirte.

2. **A través del código de reunión:**  
    - Si el anfitrión te facilita por separado un **código de reunión de 5 caracteres**, ve a [https://avatour.live/join](https://avatour.live/join), introduce tu **nombre** y el **código de reunión**, y únete a la reunión.  
    - Si la reunión está **protegida con contraseña**, introduce la contraseña facilitada por el anfitrión. 
 - Si la reunión requiere **autenticación**, tendrás que **iniciar sesión con tu cuenta de Avatour** antes de unirte.

> **Consejo 1:** Si tu cámara o micrófono no funcionan, es posible que otra aplicación los esté utilizando (por ejemplo, Microsoft Teams o Zoom). Cierra cualquier aplicación que pueda estar utilizando tu cámara o micrófono y, a continuación, sal y vuelve a unirte a la reunión de Avatour.  

> **Consejo 2:** Si sigues sin poder unirte a la reunión, realiza esta prueba: [https://avatour.live/test](https://avatour.live/test).  
> La prueba permite determinar si tu **cortafuegos corporativo o tu red** están bloqueando el acceso, y te proporcionará información útil para hablar con tu equipo de TI.  

> **Consejo 3:** No necesitas una aplicación para unirte a una reunión de Avatour; puedes hacerlo directamente desde tu navegador web. La **Avatour Camera Control App** para iOS y Android está destinada a los operadores de cámara: utilízala para controlar una Pano X V2 de forma remota, o para grabar y subir contenido con una Insta360 (consulta la sección 5.4).

##### Visitar un espacio de trabajo de Avatour (sin unirte a una reunión de Avatour)

Puedes acceder a un espacio de trabajo de las siguientes formas:

- **Espacio de trabajo público:**  
  Si el espacio de trabajo es público, se puede acceder directamente al enlace, sin necesidad de iniciar sesión.

- **Espacio de trabajo restringido:**  
  Si el espacio de trabajo es restringido, debes ser añadido como **colaborador** con permisos de **editor** o de **visor**.

    1. Cuando te añadan como colaborador, recibirás una **notificación por correo electrónico** con un enlace al espacio de trabajo.
    2. Haz clic en el enlace del correo electrónico para abrir el espacio de trabajo. Si aún no has iniciado sesión, se te pedirá que **inicies sesión o completes el registro**.
    3. Una vez que hayas iniciado sesión, el espacio de trabajo se abrirá automáticamente.

  También puedes iniciar sesión en [https://avatour.live/login](https://avatour.live/login) y acceder al espacio de trabajo desde tu **lista de espacios de trabajo**.

#### 3.1.2 Casco de realidad virtual {#vr-headset}
Puedes unirte a una reunión y visitar un espacio de trabajo desde una amplia gama de cascos compatibles de Meta y Pico. Para ello: 

1. Instala nuestra aplicación Avatour desde la tienda de aplicaciones de realidad virtual correspondiente: [Cómo instalar la aplicación Avatour VR](https://avatour.com/support/which-vr-headsets-can-i-use-with-avatour)
2. Abre nuestra aplicación e introduce el código de la reunión o selecciona un espacio de trabajo para unirte a una reunión. Para obtener más información sobre cómo utilizar nuestra aplicación de realidad virtual, consulta nuestro artículo de la base de conocimientos [aquí](https://avatour.com/support/what-features-are-available-to-vr-guests).

### 3.2 Herramientas de colaboración en reuniones y espacios de trabajo {#meeting-tools}

Avatour permite la colaboración en dos contextos principales:

1. **Reuniones (sincrónicas):** Colabora en tiempo real con otros participantes, lo que incluye visitas in situ en directo o la revisión conjunta de contenidos grabados.  
2. **Espacios de trabajo (asincrónicos):** Revisa e interactúa con los contenidos según tu propio horario, las 24 horas del día, los 7 días de la semana.

Las **herramientas de colaboración son en su mayoría similares** entre las reuniones y los espacios de trabajo, con algunas diferencias debidas al contexto sincrónico frente al asincrónico.

#### 3.2.1 Diseño de la interfaz

La interfaz de Avatour se organiza en torno a tres áreas principales:

- **Panel izquierdo** – Recursos del espacio de trabajo y herramientas de apoyo  
- **Área central** – Área principal de visualización para el vídeo en directo, los recursos y el panel de control del espacio de trabajo  
- **Panel derecho** – Información contextual, como participantes, reuniones o chat  

La mayoría de las interacciones se inician desde el **menú inferior**.  
Al hacer clic en una opción del menú, se abre un **panel lateral** a la izquierda o a la derecha de la pantalla, mientras que el **lienzo central** sigue siendo el área de visualización principal.

---
#### 3.2.2 Ejemplo de vista de una reunión

A continuación se muestra un ejemplo de una vista en una reunión de Avatour:

![Interfaz de usuario de una reunión de Avatour con panel de recursos, lienzo en blanco y panel de participantes](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-meeting-assets-blank-participants.png)  
*Reunión de Avatour con el panel de recursos (izquierda), el lienzo (centro) y el panel de participantes (derecha)*

---

#### 3.2.3 Ejemplo de vista del espacio de trabajo

A continuación se muestra un ejemplo de una vista del espacio de trabajo:

![Espacio de trabajo de Avatour con panel de recursos, lienzo en blanco y panel de reuniones](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-workspace-assets-blank-meetings.png)  
*Espacio de trabajo de Avatour con panel de recursos (izquierda), lienzo (centro) y panel de reuniones (derecha)*

---

#### 3.2.4 Descripción general del menú inferior

El menú inferior permite acceder a los controles y paneles principales de la interfaz:

**Menú inferior de la reunión**  

![Menú inferior de la reunión de Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-meeting-bottom-menu.png)  
*Menú inferior de la reunión de Avatour*

- **Recursos**: revisa los archivos del espacio de trabajo, incluidos vídeos grabados, imágenes, capturas de pantalla y archivos PDF. 
- **Chat**: envía mensajes a todos los participantes de la reunión.  
- **Cámara**: activa o desactiva tu cámara web.  
- **Micrófono** – Silenciar o activar el sonido de tu micrófono.  
- **Presentar** – Presentar un recurso, el escritorio o la imagen de la cámara web (consulta la sección «Presentar» más abajo).  
- **Herramientas del anfitrión** (solo para anfitriones): 
 - **Bloquear enfoque** – Bloquear la vista para todos los participantes.  
    - **Silenciar a todos**: silencia a todos los participantes.  
- **Activar pantalla completa**: muestra la pestaña de la reunión a pantalla completa.  
- **Salir de la reunión**: abandona la reunión.  
- **Iniciar grabación**: utiliza este botón para iniciar y detener la grabación manualmente durante una reunión. Como alternativa, las reuniones se pueden grabar automáticamente si se activa la opción **«Iniciar grabación automáticamente»** en la configuración del espacio de trabajo. En ambos casos, las grabaciones se guardan en los recursos del espacio de trabajo.
- **Mapa**: abre o cierra el panel del mapa para ver el movimiento de la cámara en los recursos con un registro GPS. Al hacer clic en una ubicación, se salta al punto exacto del vídeo. El mapa se actualiza en tiempo real a medida que se reproduce el vídeo. Las notas también se muestran en el mapa.
- **Participantes** – Abre o cierra el panel de participantes.  
- **Información de la reunión** – Consulta el código de la reunión, el enlace a la reunión y accede a tutoriales relacionados.  

![Información de la reunión de Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-meeting-info-side-pane.png)  
*Panel lateral de información de la reunión de Avatour*

- **Configuración**: ajusta la configuración de idioma, audio y vídeo. Para reuniones con vídeo en directo de 360°, utiliza **Mostrar velocidad de bits** para supervisar las estadísticas de conectividad.

> Consejo: Envía el enlace de la reunión o añádelo a una entrada del calendario para invitar a los participantes.

---

##### Menú «Presentar»

La opción **Presentar** del menú inferior de la reunión te permite compartir contenido con todos los participantes.

- **Cámara**: comparte la cámara de tu dispositivo (portátil, smartphone, etc.). Esto también se puede utilizar durante una videoconferencia en directo a 360° para superponer una vista secundaria con primeros planos o detalles específicos. Al compartir la cámara de un smartphone (delantera o trasera), los participantes remotos pueden utilizar el zoom del smartphone y también activar y desactivar la linterna.
- **Escritorio**: comparte la pantalla de tu escritorio con todos los participantes.  
- **Recurso**: presenta un recurso desde el espacio de trabajo. Al seleccionar un recurso, se abre la **barra de herramientas de recursos**, que ofrece controles de reproducción y herramientas de colaboración específicas para el recurso que se está presentando.

##### Barras de herramientas de recursos y de 360° en directo en las reuniones

Al presentar un recurso en una reunión, la **barra de herramientas de recursos** aparece sobre el lienzo. Estas son las herramientas y los elementos del menú disponibles al <u>presentar un recurso en una reunión</u> —explicados de izquierda a derecha—.

![Menú de Avatour al presentar un activo en una reunión](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting.png) *Menú de Avatour al presentar un activo en una reunión*

Cuando se transmite un vídeo en directo de 360° en una reunión, este menú aparece en la parte inferior del lienzo.

<img src="https://res.cloudinary.com/avatour/image/upload/c_fill,g_auto,w_600,h_120/avatour-screenshot-live360video-menu-meeting_cguwzb.png" alt="Menú de Avatour con vídeo en directo de 360° en una reunión" style="width:50%; display:block; border:1px solid #DDE5EA; border-radius:6px; margin:20px 0 4px;"> *Menú de Avatour con vídeo en directo de 360° en una reunión*

A continuación se describen todos los elementos que aparecen en los menús anteriores.

- **Línea de tiempo del vídeo / Barra de progreso**: muestra el progreso del vídeo con notas y temas clave extraídos del audio. Haz clic en una nota o en un tema para saltar a ese momento y abrir la nota. Incluye controles de **Reproducir / Pausar**.   
- **Instantánea**: captura una imagen de 360° o en 2D a partir del recurso o de una retransmisión en directo. Durante una reunión con vídeo en directo de 360°, existe la opción de tomar una instantánea de 360° «SuperFreeze». Se trata de una instantánea de mayor resolución (6k) para la que se pausa la retransmisión en directo con el fin de utilizar la cámara durante unos segundos para tomar dicha instantánea. El operador de cámara también debe autorizar la toma de una instantánea «SuperFreeze».  
- **Spotlight**: resalta un área específica para todos los participantes durante las sesiones en directo.  
- **Mostrar/ocultar punto de vista (POV)**: muestra hacia dónde mira cada participante en el vídeo de 360°.  
- **Notas**: crea notas vinculadas a momentos y posiciones específicos en un recurso o durante una retransmisión de vídeo en directo. (Nota: Durante una retransmisión en directo, se creará automáticamente un recurso = instantánea para capturar la nota) 

>**Las notas** son, en esencia, conversaciones que permiten la colaboración directamente en un recurso, proporcionando el contexto visual completo. Cada nota tiene un autor y puede clasificarse (Observación, Problema, Acción, Recomendación), seguirse por estado (Abierto → En curso → Resuelto), asignarse a un responsable y compartirse mediante enlaces directos. Si el activo cuenta con un registro GPS, las notas también muestran las coordenadas GPS. Las notas también pueden desplazarse a otra posición (arrastra el icono de la nota para cambiar la posición) y moverse en la línea de tiempo (avanza o retrocede en la línea de tiempo). También puedes adjuntar un archivo a una respuesta en una nota. Las notas se pueden crear (1) haciendo clic en el icono de nota del menú situado en la parte inferior de la pantalla (el cursor cambiará y ya podrás crear la nota en el activo o en la retransmisión en directo) y (2) con la ayuda de la IA a partir de la información hablada en un activo.

  ![Nota de Avatour y filtro de notas](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting-showing-notes-and-filters.png) *Notas de Avatour y filtros de notas*

>**Notas generadas por IA: comandos de voz** – Se generan automáticamente con comandos de voz explícitos como «insertar nota», «tomar una nota» o «crear una nota» al grabar el recurso. A continuación, estas notas aparecen en la línea de tiempo y el usuario debe **colocarlas en su sitio y finalizarlas**. La IA también ayudará a colocar la nota intentando encontrar los objetos mencionados.

  ![Notas de Avatour: generadas por comando de voz](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-notes-voice-command-generated.png) *Notas de Avatour: generadas por comando de voz*

>**Notas generadas por IA: Evidencia verbal implícita** – Se generan automáticamente cuando la grabación detecta menciones en la pista de audio del vídeo que parecen indicar cuestiones que deben registrarse para su seguimiento. Las notas generadas por IA deben ser aprobadas primero por el propietario de la nota (véase el panel de control del espacio de trabajo más abajo). Una vez aprobadas, son similares a las notas de comando de voz, ya que aparecen en la línea de tiempo y el usuario debe **colocarlas en su posición y darlas por finalizadas**. La IA también ayudará a colocar la nota intentando encontrar el objetomencionados.

- **Panel de notas y resumen**: abre un panel lateral que muestra todas las notas, los temas clave y un resumen ejecutivo del activo. Al hacer clic en un elemento, se accede a ese momento del vídeo.  

  ![Resumen ejecutivo del activo de Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting-showing-exec-summary.png) *Resumen ejecutivo de Avatour al presentar un activo en una reunión*

  ![Temas de Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-meeting-showing-topics.png) *Temas de Avatour durante la presentación de un activo en una reunión*

  Desde el **panel lateral**, puedes **imprimir un informe de activos** o **descargarlo como archivo TXT o CSV**. Los informes pueden incluir varios elementos que puedes **seleccionar antes de exportarlos**. 

  ![Menús de impresión del informe de activos de Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-asset-report-print-menus.png)  
    *Menús de impresión y descarga del informe de recursos de Avatour* 

 ![Selección de elementos para imprimir el informe de recursos de Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-asset-report-element-selection.png)  
    *Menú de selección de elementos del informe de activos de Avatour*

- **Compartir enlace**: comparte un enlace a una nota o escena específica del activo.  
- **Subtítulos (CC)**: muestra la transcripción del texto en pantalla durante la reproducción del vídeo.

##### Barra de herramientas del recurso (espacio de trabajo)

Al revisar un recurso en un espacio de trabajo, la barra de herramientas es similar, pero está optimizada para el uso individual:

![Menú de Avatour al presentar un recurso fuera de una reunión, p. ej., al visitar un espacio de trabajo](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-present-asset-menu-workspace.png) *Menú de Avatour al presentar un recurso en un espacio de trabajo*

- **Línea de tiempo del vídeo / Barra de progreso** – Muestra el progreso del vídeo con notas y temas clave extraídos de la pista de audio. Haz clic en cualquier punto de la línea de tiempo para desplazarte por el vídeo. Haz clic en una nota o en un tema para saltar a ese momento y abrir la nota. Incluye controles de **Reproducir / Pausar**.  
- **Instantánea, Notas, Panel de notas y resumen, Compartir enlace, Subtítulos**  
- No disponible: **Spotlight, POV** (estas funciones requieren participantes en directo)  
- Controles adicionales:
    - **Intervalos de 10 segundos**: avanzar o retroceder 
 - **Velocidad de reproducción**: ajustar la velocidad (0,5×–2×) 
 - **Recortar vídeo**: recortar el principio o el final del archivo


## 4. Para usuarios «Host» y «Admin»: consola web de Avatour {#for-host-and-admin-users-avatour-web-console}

Al iniciar sesión en tu cuenta de usuario de Avatour, accederás a la **Consola web**.  

### 4.1 Consola web: descripción general del menú principal {#web-console-overview-main-menu}

En la parte izquierda, verás los siguientes elementos del menú:

![Consola web de Avatour - Menú principal](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu.png) *Consola web de Avatour - Menú principal*

- **Espacios de trabajo**: organiza tu contenido de forma eficiente. Cada espacio de trabajo contiene **Recursos**, **Colaboradores**, **Reuniones** y **Configuración**.  
- **Recursos**: accede y gestiona todos tus recursos (vídeos, imágenes, archivos PDF). Los administradores pueden ver todos los recursos de la cuenta, y los recursos compartidos son visibles para todos los usuarios.  
- **Perfil**: gestiona tu idioma, contraseña y autenticación de dos factores (2FA).  
- **Análisis**: realiza un seguimiento de la actividad de las sesiones, el uso de los espacios de trabajo y las métricas de ROI.  
- **Configuración** *(solo para administradores)*: configura los valores predeterminados de los espacios de trabajo, las reuniones y los recursos en toda la organización. Los administradores también pueden personalizar la imagen de marca (logotipo, colores, fondos).  
- **Cuenta** *(solo para administradores)*: gestiona los usuarios registrados y las cámaras de 360°.  
- **Inicio de sesión en el dispositivo**: introduce el código que aparece en tu cámara de 360° para emparejarla con tu cuenta. Consulta también el apartado 5.3 «Cuenta» más abajo.
- **Tutoriales**: acceda a tutoriales guiados y a esta Guía del usuario y de buenas prácticas. 
- **Cerrar sesión**: cierre la sesión en la consola.

> Secciones como «Perfil», «Inicio de sesión en el dispositivo», «Tutoriales» y «Cerrar sesión» se explican por sí mismas y no tienen subsecciones detalladas.

---

### 4.2 Consola web: detalles por elemento del menú (con imágenes) {#web-console-details-by-menu-item}

#### 4.2.1 Espacios de trabajo

Los espacios de trabajo son unidades organizativas flexibles que te permiten gestionar activos, colaboradores y reuniones en un solo lugar. Puedes crear un nuevo espacio de trabajo con el botón **Nuevo espacio de trabajo** situado en la esquina superior derecha.

![Consola web de Avatour: elemento del menú principal «Espacios de trabajo»](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-workspaces.png) *Consola web de Avatour: elemento del menú principal «Espacios de trabajo»*

Haz clic en el icono de la campana para ver un resumen de la actividad del espacio de trabajo durante los últimos 7 días.

![Consola web de Avatour - Actividades recientes del espacio de trabajo](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-workspace-recent-activities.png) *Actividades recientes del espacio de trabajo*

Dentro de un espacio de trabajo:

![Espacio de trabajo de Avatour con el panel de activos, el panel de control y el panel de reuniones](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-workspace-dashboard.png) *Espacio de trabajo con activos (izquierda), panel de control del espacio de trabajo (centro) y reuniones (derecha)*

En el centro se encuentra el panel de control del espacio de trabajo, que ofrece una visión general de todas las notas de los recursos asignados a ese espacio de trabajo, con varios menús desplegables para filtrar según distintos atributos de las notas. Aquí también puedes aceptar o eliminar las notas sugeridas por la IA. Además, puedes exportar todas las notas desde esta vista.

En los menús inferiores encontrarás:

- **Recursos**: gestiona los archivos asignados a este espacio de trabajo y añade otros nuevos.  
- **Colaboradores**: 
  controla el acceso a los espacios de trabajo mediante 
 - **Visor**: puede ver los recursos. La invitación crea un usuario «Invitado» si es necesario. 
 - **Editor**: control total del espacio de trabajo, con los mismos derechos que el «Anfitrión». La invitación eleva al usuario a «Anfitrión» si es necesario.  
> Varios usuarios pueden acceder a un espacio de trabajo simultáneamente sin necesidad de una reunión. Los espacios de trabajo públicos y la configuración de acceso a las reuniones ofrecen opciones de acceso alternativas.  
- **Informe**: genera un informe utilizando una plantilla de inspección sobre los recursos seleccionados del espacio de trabajo. Las respuestas las genera la IA a partir de las pistas de audio de los vídeos seleccionados y se pueden editar.  

![Informe del espacio de trabajo de Avatour y selección de activos](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-asset-selection-and-workspace-report.png) *Informe del espacio de trabajo y selección de activos*

- **Mapa** – Muestra en un mapa la ubicación de los activos con GPS, tal y como se ha descrito anteriormente para las reuniones. 
- **Reuniones** – Organiza reuniones en el espacio de trabajo con las siguientes opciones: 
 - **Iniciar reunión** – Inicia una reunión improvisada. El botón mostrará **Unirse a la reunión** cuando ya haya una reunión en curso.
    - **Copiar enlace de la reunión**: copia el enlace de la reunión en tu portapapeles interno y añádelo donde sea necesario (por ejemplo, en una invitación del sistema de calendario que elijas o en un correo electrónico).
    - **Invitar con calendario externo**: utiliza los sistemas de calendario de Microsoft Teams, Microsoft 365, Outlook, Google o Apple para enviar tus invitaciones.
    - **Añadir**: genera una invitación con Avatour. Sin embargo, es posible que los cambios en la entrada del calendario no se actualicen correctamente. Es mejor invitar utilizando las opciones anteriores **Copiar enlace de la reunión** e **Invitar con calendario externo**.
- **Configuración** – Configura los valores predeterminados del espacio de trabajo y de las reuniones:

![Configuración de Avatour - Vista del espacio de trabajo](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-workspace-settings.png) *Configuración del espacio de trabajo*

**Configuración del espacio de trabajo**

- **Plantilla de informe** – Selecciona una plantilla de inspección para los informes generados por IA. Puedes subirlas en la cuenta (véase más abajo).  
- **Habilitar notificaciones** – Correos electrónicos diarios con un resumen de los cambios en el estado de las notas.  

![Notificaciones por correo electrónico - Ejemplo](https://res.cloudinary.com/avatour/image/upload/c_crop,h_600,w_600,x_170,y_60/avatour-screenshot-email-notification.png) *Ejemplo de notificaciones por correo electrónico*

- **Espacio de trabajo público**: cualquier persona que tenga el enlace puede ver los recursos directamente.

**Configuración de la reunión**
  
* **Autenticación requerida**: los participantes deben iniciar sesión.  
* **Permitir acceso de invitados**: permite a los usuarios no registrados ver los recursos. 
* **Inicio automático de la grabación / Inicio manual**: elige si las reuniones se graban automáticamente o se inician manualmente. 
* **Requerir anfitrión**: el anfitrión debe admitir a los participantes; la reunión finaliza cuando el anfitrión se marcha.
* **Permitir acceso como espectador**: participar sin micrófono ni cámara; comunicarse a través del chat. Cuando está activada esta opción, se muestra un enlace de reunión para espectadores.
* **Reuniones protegidas con contraseña**: se requiere una contraseña para participar.
* **Mostrar pregunta sobre ahorro en desplazamientos**: pregunta a los participantes si la reunión ha reducido los desplazamientos.

> Las opciones de configuración se pueden combinar (por ejemplo, no se requiere anfitrión pero sí protección con contraseña).

---

#### 4.2.2 Recursos

Gestiona todos los vídeos de 360°/2D (MP4, MOV e Insta360 INSV), imágenes (PNG, JPEG/JPG, HEIC, GIF, BMP, TIFF e Insta360 INSP) y archivos PDF. Subir/descargar recursos, asignarlos a espacios de trabajo, compartirlos con otros usuarios, renombrarlos, imprimir/descargar informes, activar el desenfoque facial y el resumen mediante IA. Los archivos de Insta360 se unen automáticamente en la nube y también se pueden subir directamente desde la Avatour Camera Control App (véase la sección 5.4.4).

![Consola web de Avatour - Elemento del menú principal «Recursos»](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-assets.png) *Elemento del menú principal «Recursos»*

También puedes generar el código HTML para habilitar la incrustación pública de un activo, por ejemplo, en tu sitio web. Solo tienes que marcar la casilla «Habilitar incrustación pública» y, a continuación, hacer clic en «Guardar» para obtener el código.

![Consola web de Avatour - Elemento del menú principal «Activos»](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-assets-embed-code.png) *Elemento del menú principal «Activos»*

#### 4.2.3 Configuración

Los usuarios administradores tienen acceso a este menú para gestionar **la configuración de forma centralizada para toda la plataforma Avatour y para TODOS los espacios de trabajo. Los cambios en dicha configuración se aplicarán a partir del momento en que se realicen (por ejemplo, a los espacios de trabajo de nueva creación, pero no a los ya existentes)**. Cada opción de configuración se puede marcar o desmarcar para que se convierta en la configuración predeterminada en toda la plataforma. Cada opción también se puede bloquear, lo que significa que otros usuarios de la plataforma no podrán modificar la configuración predeterminada. También ofrecemos dominios personalizados y personalización de la marca.

![Consola web de Avatour - Opción de menú principal «Configuración»](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-settings-1-of-2?_v_2026-10-31.png)

![Consola web de Avatour - Menú principal: Configuración](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-settings-2-of-2.png) *Sección de configuración*

#### 4.2.4 Cuenta

Aquí puedes consultar los detalles de tu cuenta y gestionar las cuentas de usuario registradas (Anfitrión, Administrador, Invitado), incluido su acceso al espacio de trabajo, así como cargar plantillas de inspección para generar informes del espacio de trabajo (véase más arriba).

![Consola web de Avatour - Opción del menú principal «Cuenta»](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-account-1-of-3.png) *Resumen de la cuenta - Secciones superiores*

![Consola web de Avatour - Opción del menú principal «Cuenta»](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-account-2-of-3.png) *Resumen de la cuenta - Gestión del acceso al espacio de trabajo*

![Consola web de Avatour - Elemento del menú principal «Cuenta»](https://res.cloudinary.com/avatour/image/upload/avatour-screenshot-main-menu-account-3-of-3.png) *Resumen de la cuenta - Secciones inferiores*

#### 4.2.5 Análisis

Ofrece información detallada sobre las reuniones, el uso del espacio de trabajo y las métricas de ROI.

![Consola web de Avatour - Elemento del menú principal «Análisis» (1 de 3)](https://res.cloudinary.com/avatour/image/upload/v1794224327/avatour-screenshot-main-menu-analytics-1-of-3.png) *Análisis: reuniones en directo y participación en el espacio de trabajo*

![Consola web de Avatour - Elemento del menú principal «Análisis» (2 de 3)](https://res.cloudinary.com/avatour/image/upload/v1794402103/avatour-screenshot-main-menu-analytics-2-of-3.png) *Actividad en el espacio de trabajo y recursos visualizados*

![Consola web de Avatour - Elemento del menú principal «Análisis» (3 de 3)](https://res.cloudinary.com/avatour/image/upload/v1794384113/avatour-screenshot-main-menu-analytics-3-of-3.png) *Ahorros y uso de licencias de dispositivos* 

## 5. In situ: cómo utilizar el kit «llave en mano» de Avatour {#onsite-how-to-use-the-avatour-turnkey-kit}

### 5.1 Primeros pasos
Aquí encontrarás una guía en línea muy completa para dar tus primeros pasos con el kit llave en mano de Avatour: [Guía de inicio rápido – Kit llave en mano Avatour 3.1 (configuración del Pilot PanoX V2)](https://avatour.com/quickstart-panox-v2)

Y aquí también tienes la imagen con las instrucciones que encontrarás en el interior de la tapa del estuche del kit 3.1.
![Imagen del interior de la tapa del estuche del kit Avatour](https://res.cloudinary.com/avatour/image/upload/avatour-turnkey-kit-3.1-inside-lid-picture.png) *Imagen del interior de la tapa del estuche del kit Avatour* 

Sigue la guía y las instrucciones para desembalar, montar y encender tu cámara.

---

### 5.2 Consejos útiles

#### Batería externa: reuniones en directo más largas y mejor gestión térmica 

La batería interna de la cámara dura entre 30 y 45 minutos. Se activará una alerta cuando la batería se esté agotando. Con una batería externa puedes prolongar el tiempo de funcionamiento e incluso hacerlo infinito, ya que puedes cambiar de batería durante el uso.

- **Si tu kit incluye una batería Ulanzi:** Colócala entre la base del trípode y el palo extensible y, a continuación, conecta la batería a la cámara mediante USB-C.  

- **Si tu kit incluye un palo con batería Telesin:** monta la cámara directamente en el palo extensible con batería Telesin y conéctala mediante USB-C.  

Uso de la batería externa:

1. Aumenta la duración total de la batería de 30 a 45 minutos (solo con la batería de la cámara) a 2-3 horas.  
2. Aporta estabilidad a la configuración de la cámara.  
3. Ayuda a evitar un posible sobrecalentamiento.  

**Notas importantes:** 
> Recomendamos utilizar siempre la batería externa desde el principio, especialmente para reuniones en directo. 
> 
> Puedes utilizar cualquier batería externa, pero las soluciones mencionadas anteriormente se integran perfectamente con la cámara de 360°. 
> 
> También puedes conectar la cámara de 360° directamente a la red eléctrica, pero esto limitará la movilidad.

#### Consideraciones sobre el audio para reuniones en directo y grabaciones

- **Entornos ruidosos:** 
  Utiliza los auriculares Shokz incluidos en el kit para obtener una captura de audio nítida. 
 - **Encendido/apagado:** Mantén pulsado el botón «+» durante 3 segundos (LED azul = encendido, LED rojo = apagado).  
    - **Modo de emparejamiento Bluetooth:** Con los auriculares apagados, mantén pulsado el botón «+» durante 5 segundos (el LED parpadea en azul/rojo). 
 - **Volumen:** Utiliza los botones «+» y «-».  

- **Entornos más silenciosos / varios participantes cerca de la cámara:** 
  Utiliza el altavoz con clip NoxGear. No ofrece la misma fidelidad que los altavoces para conferencias (por ejemplo, el Jabra Speak), pero es fácil de sujetar a la camisa y capta eficazmente las voces cercanas. 
 - **Encendido/apagado:** Mantén pulsado el botón Reproducir/Pausa durante 2 segundos.  
    - **Modo de emparejamiento por Bluetooth:** Entra automáticamente en modo de emparejamiento al encenderse (el LED parpadea en azul/rojo; permanece fijo en azul cuando está emparejado). 
 - **Volumen:** Utiliza los botones «+» y «-».  

- **Uso de tu propio dispositivo:** Si prefieres una alternativa (por ejemplo, un altavoz de conferencia o unos auriculares personales), puedes emparejarlo a través de la cámara: Ajustes → Bluetooth.

**Notas importantes:** 
> Cuando un dispositivo de audio se haya conectado correctamente, oirás un mensaje de confirmación y verás en la parte superior de la pantalla de la cámara un icono de unos auriculares.
> 
> Mantente dentro del alcance de la conexión Bluetooth; de lo contrario, corres el riesgo de perder la conexión de audio. 

#### Conectividad
**Antes de empezar:** Asegúrate de tener conexión a Internet a través de:

- **WiFi local** (preferible)
- **Red móvil** (si estás fuera del alcance de la red Wi-Fi)

**Ancho de banda recomendado:** 10 Mbps de subida/descarga para una transmisión completa en 360° (~5 Mbps). Un ancho de banda inferior (1–2 Mbps) solo funciona si te mantienes quieto.

##### Comprobar la velocidad de la red
- **Prueba en una única ubicación:** Utiliza cualquier herramienta de comprobación de velocidad que utilices habitualmente (por ejemplo, [Speedtest](https://www.speedtest.net)) para verificar tanto el ancho de banda de subida como el de bajada.   
- **Prueba caminando por las instalaciones:** Desde la cámara: Ajustes → Red → Prueba de conexión. Recorre todo el espacio para confirmar la cobertura y el ancho de banda.

##### Wi-Fi local
- Muy recomendable para conexiones estables.  
- Si el departamento de TI exige incluirlo en la lista blanca, busca la dirección MAC: Ajustes → Acerca de → Dirección Wi-Fi.

##### Red móvil
**Opción A: punto de acceso y tarjeta SIM incluidos en el kit**  

- Conecta el punto de acceso GlocalMe al stick de batería Telesin (imán).  
- Garantiza que no haya interferencias y mantiene la conexión si te alejas de la cámara.  
- Solución de problemas:
    - Comprueba que la tarjeta SIM esté preinstalada (no es una SIM en la nube). 
 - Activa el 5G en el gestor de tarjetas SIM.  
    - Comprueba que el APN sea el correcto para tu región ([Guía de configuración del APN](https://avatour.com/support/how-do-i-change-the-apn-on-my-glocalme-hotspot)).

**Opción B: Punto de acceso personal / tarjeta SIM**
- Utiliza tu propio smartphone o un punto de acceso dedicado.  

**Notas importantes:**  
> Mantén el punto de acceso desactivado mientras estés conectado a una red Wi-Fi; actívalo solo cuando estés fuera de cobertura. El sistema operativo de la cámara cambia dinámicamente entre redes Wi-Fi en función de la intensidad de la señal y puede conectarse inadvertidamente al punto de acceso incluso cuando hay Wi-Fi disponible.

> Mantén siempre el punto de acceso en línea directa con la cámara de 360°, por ejemplo, no lo guardes en el , ya que tu propio cuerpo se interpondrá en el camino.

> Las redes móviles pueden limitar el ancho de banda de forma inesperada. Consulta con tu operador los límites de tu plan de datos o ponte en contacto con el servicio de asistencia de Avatour si utilizas nuestro punto de acceso y nuestra tarjeta SIM.
 
> En algunos casos, las redes 4G/LTE pueden ofrecer una mejor señal que las redes 5G. Prueba siempre ambas.

##### Situaciones de bajo ancho de banda
- Graba previamente vídeos de la ubicación para reproducirlos más tarde ([guía de grabación](https://avatour.com/support/how-do-you-record-and-upload-360-videos-with-the-avatour-app)).  
- Comparte la transmisión de la cámara de un smartphone para complementar las zonas con bajo ancho de banda (0,1-0,3 Mbps de subida).

##### Sin conexión
- Solo se pueden utilizar vídeos pregrabados ([guía de grabación](https://avatour.com/support/how-do-you-record-and-upload-360-videos-with-the-avatour-app)).

#### Otros participantes presenciales: prácticas recomendadas

Cuando varios participantes se unen a una reunión en directo de Avatour desde la misma ubicación que la cámara de 360°, es fundamental gestionar cuidadosamente el **audio y el ancho de banda**:  

- Cada smartphone, tableta u ordenador portátil conectado in situ consume ancho de banda de la red y puede afectar negativamente a la transmisión de la cámara de 360°.  
- La presencia de varios micrófonos y altavoces en el mismo espacio puede provocar **retroalimentación de audio**, lo que hace que la experiencia de la reunión resulte desagradable para todos los participantes.

Para hacer frente a estos retos, sigue estas **buenas prácticas**:

- **Utiliza auriculares con cable o inalámbricos:** preferiblemente con cancelación de ruido para evitar el eco y la retroalimentación.  
- **Modo «In situ»:** únete a la reunión en modo «In situ» cuando estés físicamente cerca de la cámara de 360°, ya que este modo está optimizado para su uso in situ:
    - Silencia el micrófono y el altavoz del participante de forma predeterminada.
    - **No** envía la señal de la cámara del participante.
    - **No** muestra la señal de la cámara de 360° en el navegador del participante.
    - Ahorra ancho de banda de red, lo que garantiza que la cámara de 360° disponga del máximo ancho de banda de subida disponible para la retransmisión en directo.
    - Resulta útil cuando un usuario desea compartir detalles específicos; **puedes compartir a tu vez la imagen de tu cámara** para ofrecer vistas específicas.
- **Silenciar cuando no se esté hablando activamente:** Evita la retroalimentación de audio no deseada y las distracciones.
- **Utiliza una red independiente si es posible:** conecta tu smartphone a una red diferente a la de la cámara para reducir las interferencias.

Seguir estas directrices garantiza un recorrido en directo fluido y de alta calidad tanto para los participantes presenciales como para los remotos.

### 5.3 Avatour 360° Camera App {#avatour-360-camera-app}

La aplicación Avatour 360° Camera se ejecuta en el propio Pano X V2. También puedes controlar la cámara desde tu teléfono con la aplicación Avatour Camera Control App (véase la sección 5.4.2), aunque las subidas se siguen realizando aquí, en la Galería de la cámara.

Aquí se muestran (1) el menú principal, (2) el menú de ajustes y (3) el menú de configuración de red.

![Avatour 360° Camera App: tres menús](https://res.cloudinary.com/avatour/image/upload/v1795447938/avatour-screenshot-cam-app-3-menu-screens.png) *Avatour 360° Camera App: tres menús*

**Captura rápida**: para grabar cómodamente vídeos en 360° sin conexión en la tarjeta SD de la cámara 360. Para obtener una descripción detallada, consulta [¿Cómo se graban y se suben vídeos en 360° con la aplicación Avatour?](https://avatour.com/support/how-do-you-record-and-upload-360-videos-with-the-avatour-app). Recomendamos utilizar un dispositivo de audio externo (conectado por Bluetooth). Nota: También puedes cambiar el ángulo de vídeo de 360° a 270°, 180° y a vídeos e imágenes 2D estándar, por ejemplo, para enfocar o ocultar zonas confidenciales; basta con cambiar los modos en la esquina inferior derecha una vez en la pantalla de captura rápida (*aunque esto solo es posible si se ha seleccionado una resolución 4K en los ajustes de «Captura rápida»; véase más abajo*)

**Reunión en directo**: para videoconferencias en directo a 360°. Verás tus espacios de trabajo y, al hacer clic en uno de ellos, se iniciará la transmisión de vídeo en directo desde la cámara de 360°. Antes de poder unirte a la reunión con tu cámara de 360°, debes conectar un dispositivo de audio mediante Bluetooth. Para obtener una descripción detallada, consulta [¿Cómo iniciar una reunión de captura en directo con tu cámara Pilot?](https://avatour.com/support/cómo-iniciar-una-reunión-de-Live-Capture-con-tu-cámara-Pilot)

Al organizar una reunión de Live Capture con tu cámara de 360°, dispondrás de herramientas de reunión similares a las que tienes cuando participas en la reunión a través de un navegador. A continuación te ofrecemos una descripción general de las diferentes pantallas a las que tendrás acceso durante una reunión en directo. Solo tienes que deslizar el dedo hacia un lado para cambiar de vista.

![Avatour 360° Camera App: tres menús](https://res.cloudinary.com/avatour/image/upload/v1792394922/avatour-screenshot-cam-app-5-live-meeting-screens.png) *Avatour 360° Camera App: 5 pantallas durante una reunión en directo*

Al tocar la pantalla, tendrás acceso a algunos ajustes, la mayoría de los cuales ya se han descrito anteriormente. Aquí tienes otro resumen.

![Avatour 360° Camera App - Ajustes durante las reuniones en directo](https://res.cloudinary.com/avatour/image/upload/v1792394922/avatour-screenshot-cam-app-5-live-meeting-settings-screens.png) *Avatour 360° Camera App: ajustes durante las reuniones en directo*

La opción «Optimizar movimiento» está pensada principalmente para cuando los espectadores utilizan cascos de realidad virtual, con el fin de reducir el riesgo potencial de mareo y vibraciones visuales. El «bloqueo de dirección» y el cambio del ángulo de vídeo se describen más arriba.

**Galería**: aquí encontrarás todos tus vídeos e imágenes de 360°, listos para subirlos a la consola web de Avatour; no se necesitan pasos manuales adicionales, como el ensamblaje o la conversión de formatos de archivo. Puedes subir y eliminar recursos de forma masiva: toca «Seleccionar» en la parte superior de la pantalla. Antes de subirlos, puedes elegir varios pasos de procesamiento, como «Desenfocar rostros», generar un «Resumen con IA» y optimizar la señal de audio con «Mejorar el habla». Incluso puedes elegir un espacio de trabajo al que asignar el recurso; por supuesto, también aparecerá en la sección general de recursos de la consola web.

**Configuración**: en «Configuración» dispones de las siguientes opciones:

- **Red**: esta opción te permite cambiar la red Wi-Fi a la que está conectada la cámara o realizar una prueba de conexión de red para ver el rendimiento de la transmisión
- **Audio Bluetooth**: Conecta aquí cualquier dispositivo de audio Bluetooth para las reuniones en directo (obligatorio) y la captura rápida (muy recomendable). El micrófono y el altavoz integrados en la cámara no son muy potentes.
- **Captura en directo**: Ajusta la configuración de «Captura en directo» en función del ancho de banda disponible, la sensibilidad a la realidad virtual del invitado o si tienes instaladas las lentes protectoras de la cámara:

    - **Frecuencia de fotogramas objetivo (opcional)**: Ajusta la frecuencia de fotogramas de tu vídeo de «Captura en directo» entre 15 fps, 24 fps y 30 fps. Las frecuencias de fotogramas más altas producen un vídeo más fluido, pero requerirán más ancho de banda de subida. Por defecto: 15 fps
    - **Velocidad de bits objetivo**: te permite aumentar o reducir la velocidad de bits máxima de transmisión para tu «Live Capture». Puedes establecer la velocidad de bits objetivo entre 1 Mbps y 10 Mbps. Las velocidades de bits más altas darán lugar a una mayor resolución de vídeo, pero requerirán más ancho de banda de subida. Por defecto: 5 Mbps
    - **Optimizar movimiento**: Esto reducirá la velocidad de fotogramas del vídeo, lo que generará menos carga en el ancho de banda de subida de tu red y aumentará tu velocidad de bits de transmisión. Además, esta opción ayuda a reducir el mareo por movimiento en los participantes de realidad virtual. Valor predeterminado: Desactivado
    - **Bloqueo de dirección**: Esta opción «bloqueará» la visión de 360°, independientemente de cómo muevas la cámara de 360°. Si quieres que el vídeo de 360° se mueva con el movimiento de la cámara —por ejemplo, si quieres «apuntar» con la lente frontal hacia algo—, configura el bloqueo de dirección en «No». De este modo, la cámara se comportará como una cámara tradicional, lo que puede resultar más útil para visitas guiadas. Por defecto: Sí
    - **Orientación inicial**: Cuando configures el bloqueo de dirección en «No», podrás elegir qué lente (delantera o trasera) debe ser la orientación inicial al iniciar el vídeo en directo. Por defecto: mirando al operador, ya que es la forma más natural de iniciar una reunión en directo (= lente trasera). La captura rápida es diferente (la lente delantera es la orientación inicial por defecto; ver más abajo).

- **Captura rápida**: Ajusta la configuración de la «Captura rápida» en función de la frecuencia de fotogramas de vídeo que prefieras, el ancho de banda disponible para la subida de vídeos grabados y otras preferencias. Las funciones relacionadas con los mapas, tal y como se ha explicado anteriormente (p. ej., vista de mapa, notas en un mapa) son posibles cuando se recibe una señal GPS y la configuración de ubicación en los ajustes nativos de la cámara está activada (debería estarlo por defecto). El icono de ubicación/GPS situado en la esquina superior derecha de la pantalla de «Captura rápida» debería estar en verde. Puede tardar unos instantes en recibirse la señal GPS y establecerse la conexión.
    - **Resolución**: Aquí puedes cambiar la resolución. *(Las resoluciones de 6k son experimentales y requieren un paso de unión manual en la Galería antes de subirlas a la consola web de Avatour.)*
 - **4k** - Es la resolución estándar y ofrece un buen equilibrio entre calidad de vídeo y tamaño de archivo.
 - **6k a 30 fps** *(requiere un paso adicional de unión de imágenes en la Galería)*
 - **6k a 10 fps** *(requiere un paso adicional de unión de imágenes en la Galería)* - Resulta útil si deseas mantener un tamaño de archivo menor que con los 30 fps, cuando la fluidez del movimiento es menos importante.
 - Para otras resoluciones, también puedes utilizar las aplicaciones nativas de la cámara, incluso en la PanoX V2; para más detalles, consulta [¿Cómo se graban y se suben vídeos de 360° con la aplicación Avatour?](https://avatour.com/support/how-do-you-record-and-upload-360-videos-with-the-avatour-app)
    - **Frecuencia de fotogramas objetivo** *(disponible solo para la resolución 4K)*: ajusta la frecuencia de fotogramas de tus grabaciones de vídeo con «Captura rápida» entre 15 fps, 24 fps y 30 fps. Las frecuencias de fotogramas más altas producen un vídeo más fluido, pero aumentan el tamaño del archivo de vídeo y el tiempo de subida. Recomendado: 30 fps
    - **Velocidad de bits objetivo** *(disponible solo para resolución 4K)* Establece la velocidad de bits objetivo para las subidas de «Captura rápida» entre 5 Mbps y 20 Mbps. Las velocidades de bits más bajas aumentan la velocidad de subida, pero reducen la calidad del vídeo. Recomendado: 20 Mbps
    - **Bloqueo de dirección**: Igual que en el apartado anterior sobre «Captura en directo». La orientación inicial predeterminada es siempre la lente frontal para «Captura rápida».

  > Consulta también nuestra [Calculadora de tamaño de archivos de vídeo de 360° de Avatour](https://avatour.com/support/avatour-360deg-calculadora-de-tamaño-de-archivos-de-vídeo) para obtener más consejos sobre los ajustes anteriores y los tamaños de los archivos de vídeo. Para evitar quedarte sin espacio de almacenamiento, aparecerá una alerta para que puedas detener la grabación y liberar espacio (por ejemplo, subiendo vídeos desde la Galería a los activos de la consola web de Avatour).

- **Tutorial**: Accede al breve tutorial para operadores de cámara.

- **Inicio / Pantalla de inicio**: Aquí puedes configurar Avatour como tu pantalla de inicio predeterminada al encender la cámara. (Nota: elige únicamente Avatour o Launcher2 de entre las opciones mostradas).

![Avatour 360° Camera App - Inicio de sesión en la cuenta](https://res.cloudinary.com/avatour/image/upload/v1795508708/avatour-screenshot-cam-app-3-startup-screens) *Avatour 360° Camera App - Inicio / Selección de pantalla de inicio*

- **Acerca de**: consulta el número de serie del dispositivo y la versión del software. Aquí también puedes comprobar si hay actualizaciones de software. Si se te solicita una actualización de software, autorízala en los ajustes.

**Cuenta / Inicio de sesión**: para iniciar sesión con tu cuenta de administrador o de anfitrión de Avatour. Cuando hayas cerrado sesión, las opciones del menú «Reunión en directo» e «Inicio de sesión» aparecerán desactivadas. Haz clic en «Inicio de sesión» para mostrar el código de 6 dígitos, luego ve a la sección «Dispositivo» en la consola web de tu ordenador portátil e introduce allí el código (véase también más arriba «Inicio de sesión en el dispositivo» en el apartado 4.1). También puedes escanear el código de barras con tu smartphone, lo que te llevará a la sección «Dispositivo» del smartphone, donde podrás añadir el código de 6 dígitos (para ello, debes haber iniciado sesión en tu smartphone).

![Avatour 360° Camera App - Inicio de sesión en la cuenta](https://res.cloudinary.com/avatour/image/upload/v1795448535/avatour-screenshot-cam-app-3-login-screens) *Avatour 360° Camera App - Inicio de sesión en la cuenta*

**Modo manos libres**: aquí puedes conectar tu smartphone por Bluetooth a la cámara de 360° para realizar capturas rápidas e iniciar o detener una reunión en directo desde tu smartphone. Actualmente, solo admitimos Chrome en teléfonos Android para la página de conexión (Avatour.live/remote...). Introduce el PIN de emparejamiento en tu smartphone y haz clic en «Conectar». Sigue las instrucciones de tu teléfono para emparejar la cámara. 

![Avatour 360° Camera App - Inicio de sesión en la cuenta](https://res.cloudinary.com/avatour/image/upload/v1795452577/avatour-screenshot-cam-app-1-plus-3-handsfree-screens.png) *Avatour 360° Camera App: pantallas manos libres en la cámara y el smartphone*

Una vez que hayas emparejado correctamente la cámara de 360° con tu smartphone, verás las dos pantallas anteriores a la derecha en tu smartphone, que te permiten utilizar la «Captura rápida» e iniciar o detener una «Reunión en directo» desde tu smartphone.

Esto sirve para casos en los que, p.por ejemplo, quieras manejar la cámara de 360° de forma remota cuando esté montada en un casco. Para conocer las diferentes opciones de montaje, consulta también [¿Cuáles son las distintas opciones de montaje para la cámara de 360°?](https://avatour.com/support/what-are-the-various-mounting-options-for-the-avatour-hardware)

> **Consejo:** También puedes utilizar la Avatour Camera Control App en iOS y Android como mando a distancia para la Pano X V2 (véase la sección 5.4.2).

### 5.4 Avatour Camera Control App (iOS y Android) {#avatour-camera-control-app}
 
La Avatour Camera Control App conecta tu teléfono o tableta a una cámara de 360°. Las funciones disponibles dependen de la cámara:
 
|  | Pano X V2 | Insta360 X4, X4 Air, X5, X6 |
| --- | --- | --- |
| Para qué sirve la aplicación | Control remoto (manos libres) | Captura rápida y subida |
| Captura rápida | Iniciar y detener grabaciones de vídeo | Fotos y vídeo |
| Reuniones en directo | Iniciar y finalizar reuniones en directo | No disponible |
| Subir a Avatour | Desde la **Galería** de la Avatour 360° Camera App en la propia cámara (véase la sección 5.3) | Desde la Avatour Camera Control App (véase la sección 5.4.4) |
| Conexión con tu teléfono | Bluetooth | Bluetooth para localizar la cámara y, a continuación, la red Wi-Fi de la cámara |

#### 5.4.1 Primeros pasos {#camera-control-app-getting-started}
 
**Necesitas:**
 
- Una cuenta de Avatour
- Un teléfono o una tableta con la Avatour Camera Control App instalada
- Una cámara de 360° compatible: Pano X V2, o Insta360 X4, X4 Air, X5 o X6
 
**Iniciar sesión:**
 
1. Abre la aplicación e introduce tu correo electrónico y contraseña de Avatour.
2. Si se requiere la autenticación de dos factores (2FA), introduce el código de 6 dígitos de tu aplicación de autenticación.
 
**La pantalla de inicio tiene tres mosaicos:**
 
- **Cámara:** controla una Pano X V2 de forma remota o conecta una Insta360 para la captura rápida. El mosaico muestra si hay una cámara conectada.
- **Galería:** visualiza, renombra, sube y elimina archivos de tu Insta360 o de tu teléfono (consulta la sección 5.4.4).
- **Cuenta:** consulta tu nombre, correo electrónico, empresa, nivel de suscripción y versión de la aplicación, o cierra sesión.
 
![Avatour Camera Control App: pantalla de inicio, selección de cámara, Galería y Cuenta](https://res.cloudinary.com/avatour/image/upload/v1798818759/avatour-screenshot-mobile-app-home-camera-gallery-and-account-screens_cydlnn.png) *De izquierda a derecha: la pantalla de inicio, la pantalla de selección de cámara, la Galería y la pantalla de Cuenta*

#### 5.4.2 Pano X V2: Mando a distancia para capturas rápidas y reuniones en directo {#camera-control-app-pano-x-v2}
 
Con una Pano X V2, tu teléfono funciona como mando a distancia para la cámara, por ejemplo, cuando la cámara está montada en un casco o en un trípode (véase [¿Cuáles son las distintas opciones de montaje para la cámara de 360°?](https://avatour.com/support/what-are-the-various-mounting-options-for-the-Avatour-hardware)). Puedes iniciar y detener grabaciones de vídeo con la función de captura rápida, así como iniciar y finalizar reuniones en directo. La función de hacer fotos desde la aplicación estará disponible en una versión posterior.
 
> **Importante:** Tus grabaciones se guardan en la cámara. Súbelas desde la **Galería** de la Avatour 360° Camera App en la propia cámara (véase la sección 5.3).
 
**Conecta la Pano X V2**

La aplicación se conecta al Pano X V2 a través de Bluetooth. Activa el Bluetooth en tu teléfono y mantente a unos pocos metros de la cámara.

1. Enciende la cámara.
2. En la aplicación, pulsa **Cámara** y, a continuación, **Pano X V2**.
3. Pulsa **Escanear código QR** y escanea el código QR que aparece en la cámara, o introduce el PIN de 6 dígitos y pulsa **Conectar**.
 
Cuando la cámara se conecta, aparece brevemente una ficha de detalles. En ella se muestran el nombre y el ID del dispositivo, el nivel de batería y el dispositivo de audio conectado. Para volver a ver la ficha, pulsa el icono de la cámara. Para finalizar la conexión, pulsa **Desconectar** en la tarjeta.
 
**Grabar (Captura rápida)**
 
1. Pulsa **CAPTURA**.
2. Elige un modo de lente: **360**, **270**, **180** o **2D**. Los modos más estrechos te permiten centrarte en una zona concreta o mantener fuera de la imagen las zonas confidenciales. Solo funcionan si la resolución de Captura rápida de la cámara está configurada en **4k** (véase la sección 5.3).
3. Pulsa el botón de grabación. Un temporizador muestra cuánto tiempo llevas grabando. Para silenciar o activar el micrófono de las gafas, pulsa el icono de Bluetooth.
4. Para detener la grabación, vuelve a pulsar el botón. El mensaje **Archivo guardado en la galería** confirma que la grabación se ha guardado en la Galería de la cámara.
 
![Avatour Camera Control App: emparejamiento del Pano X V2 y «Captura rápida»](https://res.cloudinary.com/avatour/image/upload/v1798818779/avatour-screenshot-mobile-app-pano-x-v2-pairing-and-quick-capture_z9ipx0.png) *De izquierda a derecha: emparejamiento del Pano X V2, la ficha de detalles una vez conectado, selección del modo de objetivo y una grabación en curso*
 
**Organizar una reunión en directo**

Antes de empezar, asegúrate de que:

- la cámara haya iniciado sesión en tu cuenta de Avatour (consulta la sección 5.3, Cuenta / Inicio de sesión)
- haya unos auriculares o un altavoz Bluetooth conectados a la cámara (consulta la sección 5.2, Consideraciones sobre el audio)
- dispones del código de reunión del espacio de trabajo al que deseas transmitir
 
1. Pulsa **EN VIVO**.
2. Introduce el código de reunión de 5 caracteres del espacio de trabajo al que deseas transmitir. Lo encontrarás en el enlace de la reunión (`https://avatour.live/join?s=xxxxx`) o en **Información de la reunión** dentro de la propia reunión (véase la sección 3.2.4).
3. Pulsa **Iniciar reunión**. Mientras la reunión está en curso, la aplicación muestra **Reunión en directo** y el nombre del espacio de trabajo.
4. Para finalizar la reunión, pulsa **Finalizar reunión**. El mensaje **Reunión en directo finalizada** confirma que la reunión ha finalizado.
 
![Avatour Camera Control App - Reunión en directo de Pano X V2](https://res.cloudinary.com/Avatour/image/upload/v1798818799/Avatour-screenshot-mobile-app-pano-x-v2-live-meeting_fza7z8.png) *De izquierda a derecha: el campo del código de la reunión, un código de reunión introducido y listo para comenzar, una reunión en directo en curso y la reunión finalizada*

> **Nota:** Si una reunión no puede iniciarse, la aplicación muestra un mensaje explicando el motivo.

#### 5.4.3 Insta360: Captura rápida {#camera-control-app-insta360-quick-capture}
 
Con una Insta360, puedes grabar fotos y vídeos de 360° con la aplicación y, a continuación, subirlos a Avatour (consulta la sección 5.4.4). Las reuniones en directo no están disponibles con las cámaras Insta360 en la aplicación.
 
**Antes de empezar**
 
> **Ajustes de la cámara:** En la aplicación de Insta360 o en la propia cámara, configura el modo de vídeo en 4K, 5,7K, 5,7K+ o superior. No utilices los modos de bucle, que dividen la grabación en varios segmentos.
 
- Carga la cámara y comprueba que haya una tarjeta de memoria insertada.
- Recomendamos utilizar un micrófono externo, especialmente si deseas utilizar el **resumen con IA**. Un audio nítido ofrece mejores resultados (véase la sección 6.5).
 
**Conecta la Insta360**

La aplicación detecta la Insta360 a través de Bluetooth y, a continuación, se conecta a la red WiFi de la propia cámara. Activa el Bluetooth y el WiFi en tu teléfono. Mientras tu teléfono esté conectado a la red WiFi de la cámara, no tendrá conexión a Internet; la aplicación te pedirá que cambies de red cuando subas el vídeo (véase la sección 5.4.4).
 
1. Enciende la cámara y mantenla cerca de tu teléfono.
2. En la aplicación, pulsa **Cámara** y, a continuación, **Insta360**.
3. Espera a que la aplicación active la red Wi-Fi de la cámara y se conecte a ella. No es necesario que cambies ningún ajuste de Wi-Fi por tu cuenta.
 
Cuando la cámara se conecte, aparecerá brevemente una tarjeta de información. En ella se muestran el estado de la batería y la carga, el espacio disponible en la tarjeta SD, el modelo, el número de serie y el firmware; compruébala antes de iniciar una grabación larga. Para volver a ver la tarjeta, pulsa el icono de la cámara en la pantalla de grabación. Para finalizar la conexión, pulsa **Desconectar** en la tarjeta.
 
**Hacer fotos y grabar vídeos**
 
1. Arrastra la vista previa en directo con el dedo para mirar a tu alrededor en 360°.
2. Elige **FOTO** o **VÍDEO**.
3. Toca el botón del obturador. En el caso de los vídeos, un temporizador muestra cuánto tiempo llevas grabando.
4. Para detener un vídeo, pulsa el botón de nuevo.
 
Aparece una confirmación después de cada foto.
 
![Avatour Camera Control App - Captura rápida de Insta360](https://res.cloudinary.com/avatour/image/upload/v1798818740/avatour-screenshot-mobile-app-insta360-quick-capture_tgkbkk.png) *De izquierda a derecha: conexión a la red de la cámara, la ficha de detalles una vez conectada, la vista previa en directo y una grabación en curso*
 
> **Nota:** Actualmente, las grabaciones de Insta360 son siempre a 360° completos. Los ángulos de visión más estrechos (270°, 180° o 2D), como en la Pano X V2, aún no están disponibles para las cámaras Insta360.
 
> **Consejo:** La aplicación te avisa cuando la tarjeta SD de la cámara está llena al menos en un 75 %. Sube tus archivos y elimina los que ya no necesites antes de continuar.

#### 5.4.4 Insta360: Galería y subida {#camera-control-app-insta360-gallery-and-upload}
 
Mientras una Insta360 está conectada, la **Galería** muestra los archivos de la tarjeta SD de la cámara. También puedes subir fotos y vídeos desde la propia galería de tu teléfono: pulsa **Incluir fotos y vídeos de este dispositivo** y, a continuación, selecciónalos y súbelos de la misma manera.
 
- **Un solo archivo:** pulsa sobre él y, a continuación, elige **Subir** o **Eliminar**, o pulsa el icono del lápiz para cambiarle el nombre.
- **Varios archivos:** pulsa **Seleccionar**, elige los archivos y, a continuación, pulsa el icono de subir o eliminar.
- **Actualizar la lista:** desliza el dedo hacia abajo.
 
> **Nota:** Al cambiar el nombre se establece el título del recurso en Avatour. El nombre original del archivo permanece igual.
 
> **Importante:** **Eliminar** borra el archivo de la Insta360 o del teléfono que estés viendo. Asegúrate primero de que el archivo se haya subido.
 
**Después de pulsar «Subir»:**
 
1. Elige tus opciones de procesamiento. La configuración de tu organización determina cuáles ves.
    - **Desenfocar rostros** oculta los rostros.
    - **Mejorar el sonido** hace que las voces del vídeo se oigan con mayor claridad.
    - **Resumen con IA** crea un resumen y destaca los temas clave a partir del audio del vídeo.
2. Pulsa **Siguiente** y, a continuación, añade los archivos a cualquier espacio de trabajo del que seas propietario o que puedas editar, o bien omite este paso.
3. Pulsa **Subir**. Si la aplicación te pide que cambies de red, conéctate a una red Wi-Fi que tenga cobertura para Avatour o utiliza datos móviles.
4. La aplicación copia cada archivo de la cámara a tu teléfono y, a continuación, lo sube. Mantén la aplicación abierta hasta que aparezca una marca de verificación junto a cada archivo.
 
![Avatour Camera Control App: galería de Insta360 y subida](https://res.cloudinary.com/avatour/image/upload/v1798818819/avatour-screenshot-mobile-app-insta360-gallery-and-upload_k9dghf.png) *De izquierda a derecha: selección de archivos en la Galería, opciones de procesamiento, adición de archivos a los espacios de trabajo y copia de un archivo desde la cámara antes de su subida*
 
> **Nota:** Una vez completada la subida, la copia de tu teléfono se elimina automáticamente. El archivo original permanece en la tarjeta SD de la Insta360 hasta que lo elimines.
 
> **Importante:** Los archivos de 360° pueden ser muy grandes, así que utiliza una buena conexión Wi-Fi. La subida a través de LTE o 5G puede agotar tu paquete de datos.
 
> **Nota:** Los archivos de Insta360 (.insv y .insp) se unen en la nube y se exportan con la máxima resolución. A continuación, podrás encontrarlos en **Recursos** en la consola web (consulta la sección 4.2.2).

## 6. Consejos sobre buenas prácticas {#best-practice-advice}

### 6.1 Primeros usos (informales) y familiarización

Para tus primeros usos y para familiarizarte con la consola web de Avatour y el kit llave en mano de Avatour, te recomendamos seguir los siguientes pasos:

1. Llévate el kit a casa y pruébalo con tu familia y amigos utilizando tu conexión a Internet doméstica.
2. Llévate el kit a la oficina y conéctate a la red corporativa (pueden surgir cuestiones relacionadas con la empresa, como los cortafuegos corporativos, pero ya sabes por el primer paso que Avatour funciona y que este es un tema que debe resolver tu equipo de TI con la ayuda de Avatour).
3. Empieza a utilizar Avatour in situ (fuera de tu oficina), en el lugar de la reunión al que los participantes remotos tendrían que desplazarse normalmente. Es posible que surjan más cuestiones relacionadas con la conectividad; Avatour te ayudará en colaboración con tu equipo de TI.
4. Empieza a utilizarlo con participantes remotos, tanto internos como externos.

### 6.2 Antes de una reunión en directo con vídeo de 360°

- Recomendamos realizar un recorrido en vídeo de 360° grabado antes de cualquier recorrido en directo, si el tiempo lo permite, por tres razones: (1) Disponer de una solución alternativa para el recorrido en directo; (2) contar con material para la documentación y su revisión posterior (además del recorrido en directo grabado); y (3) empezar a crear una biblioteca de vídeos de 360° de todas sus instalaciones, lo cual puede resultar útil para muchos casos de uso. 
- Carga todos los componentes del kit durante al menos 90 minutos antes de la reunión en directo. Recomendamos mantener todos los dispositivos en carga continua cuando no se utilicen. De este modo, todos los dispositivos estarán siempre listos, incluso para reuniones improvisadas no planificadas.
- Asegúrate de que el kit esté completamente montado (1. base del trípode + 2. batería Ulanzi / palo extensible Telesin + 3. cámara de 360°).
- Confirma que se ha creado un espacio de trabajo para celebrar una reunión en directo e incluye todos los recursos pertinentes.
- Invita a todos los participantes a la reunión a través de tu espacio de trabajo. De este modo, se creará una invitación en los calendarios de todos los participantes, que incluirá el enlace de invitación a la reunión.
- Empareja y conecta a la cámara los auriculares o el altavoz Bluetooth que tengas previsto utilizar para la visita.
- Todos los usuarios de teléfonos inteligentes presentes en el lugar deben conectarse desde una red diferente a la de la cámara. Esto reducirá la carga sobre el ancho de banda de la red de la cámara.
- Si eres el único operador de cámara, llévate un smartphone por si quieres compartir la cámara del smartphone y mostrar detalles precisos.
- Comprueba que la cámara de 360° pueda conectarse a tu red Wi-Fi local.
- Antes de una reunión de Avatour, planifica la ruta que vas a seguir por las instalaciones. Realiza una reunión de prueba de Avatour con la cámara y comprueba que todas las zonas tengan velocidades de transmisión superiores a 1 Mbps. Esto se puede ver en la propia pantalla de la cámara o, si eres un participante remoto, accediendo a «Ajustes» y activando la opción «Mostrar velocidad de transmisión».
- Si observas que algunas zonas tienen poco o ningún ancho de banda, lo mejor es tomar imágenes o realizar una grabación. Estas se pueden presentar durante la reunión para que los participantes remotos las revisen. Puedes seguir la guía anterior que explica nuestra función «Captura rápida» para grabar sin conexión y subir vídeos o imágenes.
- Si hay participantes remotos que se unen a la reunión y que no han utilizado Avatour anteriormente, ofréceles un breve resumen de la plataforma, sus funcionalidades (vídeo en directo en 360°, recursos, instantáneas, anotaciones, foco de atención) y las herramientas de la reunión.
- Puedes comenzar en otra solución de videoconferencia (por ejemplo, Teams, Zoom o Google Meet), pero antes de pasar a Avatour, cierra completamente la otra aplicación de videoconferencia. En algunos casos, estas otras aplicaciones darán prioridad al micrófono, los altavoces o la cámara web de tu dispositivo, lo que provocará que queden desactivados para Avatour. Además, NO ejecutes Avatour Y otra videoconferencia al mismo tiempo, ya que esto reducirá el ancho de banda disponible.
- Si tiene previsto utilizar la cámara 360 en un entorno con temperaturas elevadas, se recomienda utilizar el módulo de refrigeración (solo Pilot Pano). Esto ayudará a reducir las posibilidades de que la cámara se sobrecaliente y se apague automáticamente.

### 6.3 Al manejar la cámara in situ para una reunión en directo con vídeo de 360°

- Al manejar la cámara, asegúrate de **caminar despacio** y de **detenerte con frecuencia para colocar la cámara sobre su trípode**. Esto contribuye a (1) mejorar la calidad del vídeo, ya que se generan menos datos de vídeo al no mover la cámara innecesariamente, y (2) reducir cualquier posible interrupción del vídeo cuando la conexión de red de la cámara cambia entre puntos de acceso (AP) Wi-Fi.
- Sostén la cámara delante de ti, por encima del nivel de los ojos. Esto permite que todos los participantes remotos vean la mayor parte del área que te rodea.
- En los casos en que la cámara deba permanecer estable, utiliza el trípode y ajusta la altura de la cámara a la altura adecuada, preferiblemente a la altura de los ojos.
- Conecta siempre la cámara a tu red Wi-Fi local siempre que sea posible. En zonas sin acceso a Wi-Fi, utiliza el punto de acceso proporcionado o el tuyo propio. Mantén siempre el punto de acceso apagado cuando no lo utilices en interiores, ya que, de lo contrario, la cámara de 360° podría conectarse a él, algo que no queremos que ocurra en interiores. Mantén siempre el punto de acceso en línea recta con la cámara de 360°, por ejemplo, no lo guardes en el bolsillo trasero de tus pantalones, ya que tu propio cuerpo se interpondrá en la señal.
- Cuando la velocidad de transmisión de la cámara empiece a caer por debajo de los 2 Mbps, camina más despacio o detente por completo hasta que la señal se estabilice de nuevo. Esto suele ocurrir al cambiar de un punto de acceso Wi-Fi a otro. 
- Si sabes que la conexión y el vídeo se interrumpirán al desplazarte a una ubicación concreta (por ejemplo, al pasar de una zona de producción interior a una zona exterior), avisa de ello con antelación a los participantes remotos.
- Si necesitas mostrar algo con gran detalle o con letra pequeña, puedes acercarte mucho con la cámara de 360° y también puedes utilizar tu propio smartphone o el de un participante presente en el lugar para unirte a la reunión y mostrar la cámara (trasera) de tu teléfono o del suyo.
- Si es posible, recomendamos que haya una persona más presente en el lugar para ayudar con el uso compartido de la cámara del smartphone descrito anteriormente, ya que a menudo resulta útil o necesario.
- Lo ideal es que los usuarios de smartphones presentes en el lugar se unan a la reunión (1) en modo presencial y (2) a través de una red diferente a la que utiliza la cámara, para no restar ancho de banda de subida esencial a la cámara de 360°.
- Todos los participantes presentes en el lugar que se unan desde su smartphone deben tener el micrófono silenciado, a menos que estén hablando activamente.

### 6.4 Al manejar la cámara in situ para una captura rápida (grabación de vídeo de 360° sin conexión)

- Los consejos anteriores no relacionados con la conectividad se aplican, en general, también a la grabación sin conexión (por ejemplo, ir despacio).
- Utiliza siempre unos auriculares Bluetooth externos.
- Comprueba que el GPS funcione cuando sea necesario.
- Anticipa lo que los espectadores querrán ver; por ejemplo, si se trata de detalles, acércate mucho con la cámara de 360° y espera unos instantes.
- Coloca la cámara en el suelo y apúntala hacia los elementos que quieras destacar. Si configuras el bloqueo de dirección en «No», incluso puedes enfocar algo con la cámara de 360° (por ejemplo, utilizando la lente frontal).  
- Si grabas para un informe generado por IA, consulta la siguiente sección.
- ¿Grabas con una Insta360? Utiliza la Avatour Camera Control App para capturar y subir el contenido (consulta las secciones 5.4.3 y 5.4.4).

### 6.5 Cómo obtener los mejores resultados de los informes de IA {#ai-best-practice}

Ten claro el objetivo final: tu informe. Piensa en tu recorrido como una indicación compuesta por audio y vídeo: cuanto más claro y mejor estructurado sea, mejor podrá la IA generar tu **informe de activos** (resumen ejecutivo, resumen por ubicaciones, notas, temas, transcripción) y, si utilizas una plantilla de inspección, tu **informe del espacio de trabajo**.

**Antes del recorrido**

- Utiliza siempre un dispositivo de audio Bluetooth externo: una señal de audio clara es fundamental para el procesamiento de la IA.
- Planifica la ruta que deseas recorrer.
- Si quieres un informe del espacio de trabajo, sube tu **plantilla de inspección** (en «Cuenta») y selecciónala como **Plantilla de informe** en la configuración del espacio de trabajo. Familiarízate con sus secciones y preguntas.

**Durante el recorrido**

- Menciona la información general (p. ej., nombre del emplazamiento, tamaño del emplazamiento, fecha de la inspección) al comienzo del recorrido.
- Nombra cada sección del emplazamiento (p. ej., sala, zona, planta) al entrar en ella y di cuándo sales de ella. Visita una sección tras otra. Si vuelves a una sección más tarde, di que has vuelto a ella; de lo contrario, la IA podría asignar tus comentarios a la sección equivocada.
- Comenta los elementos mientras te encuentres en la sección correcta y mientras estén a la vista, de modo que tus comentarios queden anclados en el momento adecuado de la línea temporal y, si la IA puede detectar el objeto, incluso en la posición correcta del vídeo.
- Describe los problemas y las acciones necesarias con claridad. La IA detecta estas menciones y crea a partir de ellas **notas generadas por la IA (pruebas verbales implícitas)**.
- Nombra el objeto concreto sobre el que estás comentando mientras esté a la vista; la IA utiliza esto para situar la nota en ese objeto dentro del vídeo.
- Para asegurarte de que se crea una nota en un punto específico, utiliza un comando de voz («crear una nota», «tomar una nota» o «insertar nota») para crear una **nota por comando de voz**.
- Si utilizas una plantilla de inspección, remítete a sus secciones y preguntas y utiliza la misma terminología, para que la IA pueda relacionar tus comentarios con ellas.
- No se pueden tomar medidas a partir del vídeo: mide con un dispositivo adecuado y lee los valores en voz alta, incluyendo las unidades.
- Habla alto y claro, haz una breve pausa entre cada elemento y evita las conversaciones paralelas: todo lo que se diga formará parte de la transcripción.

**Tras el recorrido**

- Al subir el contenido desde la Galería (en el Pano X V2 o en la Avatour Camera Control App), selecciona **Resumen de IA** y **Mejorar voz**.
- Aprueba las notas generadas por IA en el **panel de control del espacio de trabajo** y, a continuación, colócalas y finalízalas junto con tus notas de comandos de voz.
- Revisa los resúmenes y el informe del espacio de trabajo y edítalos si es necesario. Los resultados de la IA son borradores para que los revises.

Cuanta más ayuda le des a la IA durante el recorrido, menos edición necesitará tu informe final.



