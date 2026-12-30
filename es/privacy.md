---
layout: page
lang: es
ref: privacy
permalink: /es/privacy/
title: "Política de privacidad"
description: "Qué guarda Caster Show en tu dispositivo, qué sale de él y quién lo recibe. Sin cuenta, sin analíticas nuestras, sin rastreo."
lead: "Para las apps Caster Show en iPhone, iPad, Apple TV, Android y Google TV, y para este sitio web."
---

<div class="glance" markdown="1">

## En pocas palabras

- Sin cuenta, sin anuncios nuestros, sin analíticas nuestras, sin rastreo. No tenemos ningún servidor y no vemos lo que abres ni lo que ves.
- Tu historial, tus marcadores, tus pestañas, tus cookies y tus televisores enlazados se guardan solo en tu dispositivo.
- La app se conecta a los sitios web que abres, a tu televisor en tu propia red y a los servidores de las listas de bloqueo de anuncios.
- La app contiene el software Cast de Google, para Chromecast. Hemos desactivado su registro de analíticas. Según Google, sigue enviando a Google datos de diagnóstico, la ubicación aproximada y, cuando se utiliza la lista de dispositivos de Google, datos de uso.
- La cámara solo se usa para escanear el código de tu televisor. Nada de lo que ve se guarda ni se envía.
- Si nos escribes, usamos tu correo solo para responderte.
- En Android y Google TV hay algunas diferencias, sobre todo en lo que envía el software de Google: consulta la [sección 11](#android).

</div>

Fecha: {{ site.privacy_date[page.lang] }}

## 1. Quién es el responsable {#controller}

<address>
{{ site.developer_name }}<br>
{{ site.postal_address }}<br>
Correo electrónico: {% include email.html %}
</address>

El desarrollador es una persona física establecida en Suiza y es el responsable del tratamiento conforme a la Ley federal suiza de protección de datos (LPD) y, cuando se aplica, al Reglamento General de Protección de Datos de la UE (RGPD). Para cualquier cuestión sobre esta política, escribe a la dirección anterior.

## 2. Qué se queda en tu dispositivo {#on-device}

Caster Show es un navegador. Como cualquier navegador, guarda cosas para resultar útil, y las guarda en tu iPhone o iPad. Nada de esto se nos envía: no tenemos ningún servidor que pueda recibirlo.

- **Páginas visitadas:** dirección, título y hora, 5.000 visitas como máximo. Las pestañas privadas nunca se registran.
- **Vídeos reproducidos:** la dirección del vídeo, su página, el título, el punto en el que lo dejaste y dónde se reprodujo, 200 como máximo. Puedes desactivarlo en Ajustes → Privacidad → **Guardar historial de vídeos**. Las pestañas privadas nunca se registran.
- **Marcadores y favoritos:** 1.000 como máximo.
- **Pestañas abiertas:** dirección y título de hasta 30 pestañas, para recuperarlas tras un reinicio. Las pestañas privadas no se conservan.
- **Cookies y datos de sitios web:** lo que guardan los sitios que visitas, como en cualquier navegador. En las pestañas privadas solo están en memoria y desaparecen al cerrar la pestaña.
- **Ajustes y decisiones por sitio:** tu buscador, los subtítulos, los tiempos de salto; los sitios en los que desactivaste el bloqueo, pediste la versión de escritorio u ocultaste un elemento.
- **Apple TV enlazados:** el nombre del televisor, un identificador aleatorio y una clave secreta. La clave se guarda en el llavero del dispositivo y no se sincroniza con iCloud. La app guarda además un identificador aleatorio propio, con el que un televisor enlazado reconoce tu dispositivo, y el último televisor utilizado.
- **Listas de bloqueo de anuncios:** las listas descargadas y la fecha de su actualización.
- **Registro de actividad:** una lista de lo que la app ha hecho en las páginas abiertas, 300 líneas como máximo, solo en memoria. Desaparece al cerrar la app.
- **Registro de depuración:** desactivado por defecto. Si activas el modo de depuración, la app escribe un archivo de registro (2 MiB como máximo) que nombra sitios, pero no direcciones completas, cookies ni claves. Se queda en el dispositivo mientras no lo compartas tú y, con el modo de depuración desactivado, se elimina 7 días después de la última escritura.

**En el Apple TV**, la app Caster Show guarda los nombres de los iPhone y iPad enlazados con sus claves secretas (en el llavero), un identificador aleatorio propio y el número de intentos de enlace fallidos. No lleva ningún historial. Los datos de un vídeo que reproduce (consulta la sección 3) se mantienen en memoria y se descartan cuando el vídeo se detiene.

El historial, el historial de vídeos, el registro de depuración y las claves de los televisores quedan fuera de las copias de seguridad del dispositivo. Los demás datos de la app pueden formar parte de tu copia de seguridad en iCloud o en el ordenador, si usas alguna; eso queda entre Apple y tú.

## 3. Qué sale de tu dispositivo, y a quién llega {#recipients}

### Los sitios web y el buscador

Cuando abres una página, tu dispositivo se conecta a ese sitio web y a los servicios que integra, como con cualquier navegador. Reciben tu dirección IP, datos de tu dispositivo y navegador, y sus propias cookies. Lo que escribes como búsqueda en el campo de dirección va al buscador que elegiste en los ajustes (Google por defecto; Bing, DuckDuckGo, Ecosia o Yahoo). En esas páginas la app bloquea muchos anuncios y rastreadores, pero no todos. Cada sitio web y cada buscador es responsable de lo que hace con esos datos; se aplican sus políticas de privacidad.

Para comprobar si un vídeo se puede reproducir, y para mostrar imágenes pequeñas en el historial de vídeos, la app también solicita el vídeo y la imagen de la página al sitio que los aloja.

### Tu televisor, en tu propia red

- **Apple TV con la app Caster Show.** Al conectarse, tu iPhone indica al televisor su nombre, el identificador aleatorio y la versión de la app; este primer intercambio no va cifrado. Para un vídeo que reproduces, envía su dirección, título, sitio, la dirección de una imagen, tus preferencias de subtítulos y audio, y la posición. Cuando un sitio solo entrega el vídeo a la página que lo mostraba, se envían también la dirección de la página y las cookies del sitio para ese vídeo. Los datos del vídeo y las cookies viajan cifrados y solo a un televisor que hayas enlazado. Todo se queda dentro de tu red. Después, el televisor descarga el vídeo del sitio web por su cuenta.
- **AirPlay.** La app entrega el vídeo a iOS, que lo envía al dispositivo AirPlay que elijas. De ello se encarga el software de Apple.
- **Chromecast y Google TV.** La app envía al dispositivo que elijas la dirección, el título y el sitio del vídeo. El Chromecast ejecuta el reproductor de Google y descarga el vídeo por su cuenta. Consulta también «Google» más abajo.
- **A través del iPhone (el relay).** Con algunos vídeos, es el iPhone el que descarga el vídeo y lo pasa al televisor. Esta conexión se queda dentro de tu Wi-Fi y no está cifrada: otra persona en la misma red podría ver qué vídeo se está pasando.

Para buscar televisores se usa el permiso de red local. Los nombres de los dispositivos cercanos sirven para mostrar la lista y no se envían a ningún sitio.

### Google (el software Cast) {#google}

Para encontrar y controlar dispositivos Chromecast, la app para iPhone y iPad contiene el Cast SDK de Google. Se carga al iniciar la app. Hemos desactivado su registro de analíticas, la parte que según Google envía un identificador del dispositivo con cada envío de registros. Según Google, el software sigue recopilando automáticamente **datos de diagnóstico y de rendimiento, la ubicación aproximada y datos de uso cuando se utilizan la lista de dispositivos o los controles de Google Cast**. Google los usa para supervisar y mejorar la fiabilidad y el rendimiento de su software Cast. Estos datos van directamente de tu dispositivo a Google. Nosotros no los recibimos ni podemos verlos. La app para Apple TV no contiene este software.

Destinatario: Google LLC, 1600 Amphitheatre Parkway, Mountain View, CA 94043, EE. UU. (para los usuarios del Espacio Económico Europeo y de Suiza, Google indica que Google Ireland Limited, Gordon House, Barrow Street, Dublin 4, Irlanda, es la responsable de sus servicios). Política de privacidad de Google: [policies.google.com/privacy](https://policies.google.com/privacy?hl=es).

### Las listas de bloqueo de anuncios {#lists}

El bloqueador de anuncios funciona con las listas de filtros públicas EasyList y EasyList Italy. La app las descarga la primera vez que se inicia y de nuevo cuando tienen más de cuatro días, o cuando tocas «Actualizar». Como en cualquier descarga, el servidor recibe tu dirección IP y los datos técnicos de la solicitud. No se envía nada sobre lo que abres en la web.

- `easylist.to`, publicado por los autores de EasyList y distribuido a través de Cloudflare, Inc. y GitHub, Inc. (EE. UU.).
- `easylist-downloads.adblockplus.org`, gestionado por eyeo GmbH, Kunibertsgasse 10, 50668 Colonia, Alemania ([política de privacidad](https://adblockplus.org/privacy)).

### Apple

Obtienes las apps en el App Store de Apple, conforme a la política de privacidad de Apple. Si en tu dispositivo aceptaste compartir datos de análisis con los desarrolladores de apps, Apple nos facilita informes de fallos y estadísticas de uso de una forma que no te identifica. No usamos ningún otro servicio de informes de fallos ni de analíticas.

### Cuando nos escribes

Si nos envías un correo, recibimos tu dirección y todo lo que escribas o adjuntes, por ejemplo un registro de depuración que hayas decidido compartir. Lo usamos solo para responderte y resolver el problema. Nuestro proveedor de correo electrónico trata esos mensajes por nuestra cuenta.

### Este sitio web

Este sitio web está alojado en GitHub Pages (GitHub, Inc., EE. UU.). GitHub registra la dirección IP de quienes lo visitan por motivos de seguridad. El sitio no instala cookies, no carga nada de otros servidores y no tiene analíticas.

## 4. Para qué, y con qué base jurídica {#basis}

- **Para hacer lo que le pides a la app:** abrir páginas, encontrar y reproducir vídeos, enviarlos a tu televisor, bloquear anuncios. Según el RGPD, se trata de la ejecución del contrato de uso contigo (art. 6, apdo. 1, letra b).
- **Para que la app funcione y sea segura:** la descarga de las listas de filtros, los diagnósticos de Google para su software Cast, los registros de seguridad de GitHub para este sitio web. Según el RGPD, se trata de nuestro interés legítimo en ofrecer un producto seguro y que funcione (art. 6, apdo. 1, letra f).
- **Para responderte:** tus correos, sobre la base de tu solicitud (art. 6, apdo. 1, letra b) y de nuestro interés legítimo en dar soporte (art. 6, apdo. 1, letra f).

Los datos se guardan en tu dispositivo, y se leen allí, solo en la medida necesaria para las funciones que usas. Según el derecho suizo, tratamos los datos personales conforme a los principios de la LPD: solo para los fines indicados aquí y sin ir más allá de lo que requieren.

No vendemos datos, no mostramos publicidad, no elaboramos perfiles ni tomamos decisiones automatizadas sobre ti.

## 5. Otros países {#transfers}

Nosotros no enviamos tus datos a ningún sitio. Los destinatarios indicados en la sección 3 están en estos países:

- **EE. UU.:** Google LLC, GitHub, Inc. y Cloudflare, Inc. Google y GitHub declaran estar certificadas conforme a los marcos de privacidad de datos Suiza-EE. UU. y UE-EE. UU. (Data Privacy Framework), que Suiza y la UE reconocen como protección adecuada para las empresas certificadas. Cuando eso no se aplica, los datos se envían porque son necesarios para una función que has pedido (art. 17, apdo. 1, letra b LPD; art. 49, apdo. 1, letra b RGPD).
- **Alemania** (eyeo GmbH) e **Irlanda** (Google Ireland Limited), que según el derecho suizo ofrecen una protección adecuada y aplican el RGPD.
- **Los sitios web que abres** pueden estar en cualquier lugar del mundo. Los eliges tú.

## 6. Cuánto tiempo se conservan los datos {#retention}

- **En tu dispositivo:** hasta que los borres, dentro de los límites de la sección 2. **Historial → Borrar** borra páginas y vídeos; también puedes borrar entradas sueltas. Al cerrar una pestaña privada se borran sus datos. Al eliminar la app se elimina todo lo que guardó, incluidas las cookies. En el Apple TV, eliminar la app borra los enlaces.
- **Tus correos:** hasta que tu solicitud quede resuelta y, como máximo, 12 meses después de nuestra última respuesta.
- **Google, los servidores de las listas, GitHub y los sitios web que visitas** conservan sus datos el tiempo que indiquen sus propias políticas. eyeo indica 30 días para los registros de descargas.

## 7. Tus derechos {#rights}

Puedes preguntarnos si tratamos datos sobre ti y pedir una copia; pedir que se rectifiquen o se supriman; pedir que se limite su tratamiento u oponerte a él; y recibir en un formato de uso común los datos que nos hayas facilitado. Según el RGPD, también puedes retirar tu consentimiento cuando un tratamiento se base en él. Escribe a la dirección de la sección 1. Respondemos de forma gratuita, por lo general en un plazo de 30 días.

Ten en cuenta lo que podemos y no podemos hacer: los únicos datos personales que tenemos nosotros son tus correos. Tus datos de navegación están en tu dispositivo, donde los controlas tú (sección 6). Para los datos que tengan Google, los servidores de las listas o un sitio web, dirígete a ellos.

## 8. Autoridades de control {#authorities}

- **Suiza:** Comisionado Federal de Protección de Datos y Transparencia (PFPDT), Feldeggweg 1, 3003 Berna, [edoeb.admin.ch](https://www.edoeb.admin.ch/en). Puedes comunicarle una presunta infracción.
- **UE y EEE:** tienes derecho a presentar una reclamación ante la autoridad de protección de datos del país donde vives o trabajas. Las autoridades figuran en [edpb.europa.eu](https://www.edpb.europa.eu/about-edpb/about-edpb/members_es).

## 9. Menores {#children}

Caster Show es un navegador web general y no está dirigida a niños. Da acceso libre a la web, y por eso tiene una clasificación por edades alta en el App Store. No recopilamos datos de menores a sabiendas.

## 10. Seguridad {#security}

El enlace entre el iPhone y el Apple TV se establece con un código de un solo uso o un código QR y, a partir de ahí, está cifrado. Las claves se guardan en el llavero. Los archivos del historial están protegidos por el cifrado del dispositivo. Los registros nunca contienen cookies, claves ni direcciones completas.

## 11. Android y Google TV {#android}

Todo lo anterior vale también para las apps para teléfonos Android, tabletas Android y Google TV. Donde se habla del iPhone, se entiende tu teléfono o tableta; donde se habla de la app del Apple TV, la app de Google TV. Esto es lo que cambia:

- **El software Cast de Google.** La app para teléfonos y tabletas Android contiene el Cast SDK de Google para Android. Según Google, recopila datos sobre las interacciones con dispositivos Cast, sobre el dispositivo y sobre la app, para supervisar el uso y el rendimiento del SDK y detectar fallos. Google indica que estos datos son anónimos, se cifran durante la transmisión y se conservan poco tiempo, y que ni el desarrollador ni el usuario pueden desactivar la recopilación ni hacer que se eliminen los datos. El ajuste que desactiva el registro de analíticas, mencionado en la sección 3, solo existe en iPhone y iPad. El software solo se inicia en dispositivos con los Servicios de Google Play. La app para Google TV no lo contiene.
- **Escanear el código.** La app no tiene acceso a la cámara. Cuando eliges escanear el código de tu televisor, se abre el escáner de códigos de Google, que forma parte de los Servicios de Google Play y entrega a la app solo el texto del código. Según Google, el escáner procesa la imagen en el dispositivo y envía a Google datos técnicos con fines de diagnóstico y estadísticas de uso, que pueden incluir un identificador de esta instalación de la app.
- **Las páginas.** Las páginas web las muestra Android System WebView. Para avisar de sitios peligrosos puede usar Navegación segura de Google (Safe Browsing), que compara las direcciones con listas de amenazas conocidas. Hemos pedido a WebView que no envíe a Google sus propias estadísticas de uso.
- **Smart TV sin nuestra app (DLNA).** Mientras la lista de televisores está abierta, la app pregunta en tu red Wi-Fi qué televisores hay. El que elijas recibe el título del vídeo y una dirección en tu teléfono, y tu teléfono le pasa el vídeo. Esta conexión se queda en tu red y no está cifrada.
- **Televisores enlazados.** Al conectarse, la app comunica al televisor el nombre de tu teléfono configurado en Android, un identificador aleatorio y la versión de la app; este primer intercambio no está cifrado. Todo lo relativo al vídeo viaja después cifrado, como se describe en la sección 3.
- **La hora.** Con algunas emisiones en directo, el reproductor pide la hora exacta al servidor de Google (`time.android.com`). El servidor recibe tu dirección IP.
- **Dónde se guardan los datos.** Las claves de los televisores y teléfonos enlazados se cifran con una clave del Android Keystore. Los datos de la app no forman parte de la copia de seguridad de Android ni se copian a un dispositivo nuevo. Al desinstalar la app se eliminan.
- **Google Play.** Obtienes las apps en Google Play, conforme a la política de privacidad de Google. Si en tu dispositivo aceptaste compartir datos de uso y diagnóstico, Google nos facilita informes de fallos y estadísticas de una forma que no te identifica. No usamos ningún otro servicio de informes de fallos ni de analíticas.

## 12. Cambios {#changes}

Cuando cambien la app o la ley, actualizaremos esta política y la fecha que aparece arriba. La versión vigente está siempre en esta página.
