---
layout: page
lang: es
ref: support
permalink: /es/support/
title: "Soporte"
description: "Cómo usar Caster Show: primeros pasos, reproducir en Apple TV, AirPlay y Chromecast, enlazar el Apple TV, solución de problemas, bloqueador de anuncios y contacto."
lead: "Cómo llevar un vídeo de la web a tu televisor, y qué hacer cuando no funciona."
---

<nav class="toc" aria-label="En esta página" markdown="1">
- [Primeros pasos](#start)
- [Reproducir en un Apple TV](#apple-tv)
- [Reproducir en un televisor con AirPlay](#airplay)
- [Reproducir en un Chromecast o Google TV](#chromecast)
- [No se encuentra el televisor](#not-found)
- [Un vídeo no se reproduce](#wont-play)
- [El bloqueador de anuncios](#blocker)
- [La privacidad en breve](#privacy)
- [Contacto](#contact)
</nav>

## Primeros pasos {#start}

1. Abre Caster Show y ve a una página con un vídeo. Escribe la dirección o toca **Pegar** para abrir un enlace que hayas copiado.
2. Toca el botón azul de vídeos de la barra inferior. Muestra todos los vídeos de la página, con el más probable arriba.
3. Toca un vídeo para abrir el reproductor y elige en **Reproducir en** dónde verlo: Este iPhone, Apple TV, AirPlay o Chromecast.

La primera vez, iOS pregunta si Caster Show puede buscar dispositivos en tu red local. Toca **Permitir**: sin ese permiso, la app no puede encontrar tu televisor.

Tu iPhone o iPad y el televisor tienen que estar en la misma red Wi-Fi.

## Reproducir en un Apple TV {#apple-tv}

Es la mejor forma. El Apple TV reproduce por sí solo la mayoría de los vídeos: puedes salir de la app, bloquear el iPhone o atender una llamada. Necesitas un Apple TV con tvOS 17 o posterior.

### Descargar la app en el Apple TV

En el Apple TV, abre el **App Store**, busca **Caster Show**, descarga la app y ábrela. Es gratuita.

### Enlazar tu iPhone, una sola vez

Con Caster Show abierta en el Apple TV, haz una de estas cosas en el iPhone:

- **Con el código.** En el reproductor, toca **Apple TV** y luego tu televisor en **Añadir Apple TV**. El televisor muestra un código de cuatro dígitos. Escríbelo en el iPhone.
- **Con el código QR.** En el reproductor, toca **Apple TV**, luego **Escanear código QR o escribir dirección** y después **Escanear el código QR del televisor**, y apunta la cámara al código de la pantalla del televisor. Escanea solo el código que muestra tu propio televisor.
- **Con la dirección.** En el Apple TV, elige **¿No encuentras este televisor?** para ver su dirección. En el iPhone, escríbela en **Por dirección**.

También puedes enlazar sin tener un vídeo abierto: en **Ajustes → Apple TV** o con **Conectar un televisor** en una página de inicio vacía.

A partir de ahí, el iPhone se conecta solo. Cuando una página tiene un vídeo y tu Apple TV está encendido, aparece al pie de la página una tarjeta **Reproducir en** con el nombre del televisor: un toque y empieza.

## Reproducir en un televisor con AirPlay {#airplay}

Muchos televisores inteligentes (Samsung, LG, Sony y otros) y todos los Apple TV tienen AirPlay. En el reproductor, toca el botón **AirPlay** y elige tu televisor.

- Si el televisor no aparece en la lista, comprueba en sus ajustes que AirPlay esté activado.
- Algunos vídeos llegan al televisor a través del iPhone (consulta [el relay](#relay)). En ese caso, deja Caster Show abierta y el iPhone conectado al Wi-Fi.
- AirPlay no reproduce vídeos DASH ni WebM. Para esos, usa un Chromecast.

## Reproducir en un Chromecast o Google TV {#chromecast}

En el reproductor, toca el botón **Cast** y elige tu dispositivo. En cuanto se conecta, el vídeo empieza allí. Los botones de volumen del iPhone cambian el volumen del televisor.

Si tu Chromecast no aparece, consulta [No se encuentra el televisor](#not-found).

## No se encuentra el televisor {#not-found}

- **La misma red Wi-Fi.** El iPhone y el televisor tienen que estar en la misma red. Una red de invitados suele aislar los dispositivos entre sí: usa la red principal para los dos. Una VPN en el iPhone también puede ocultar el televisor; desactívala y vuelve a intentarlo.
- **Acceso a la red local.** En el iPhone, abre **Ajustes → Privacidad y seguridad → Red local** y activa Caster Show. Permite también el acceso en el Apple TV cuando te lo pida.
- **Apple TV.** Abre Caster Show en el Apple TV: el iPhone solo lo encuentra mientras la app está abierta allí. Si sigue sin aparecer, enlázalo con el código QR o escribe la dirección en **Por dirección**. Funciona incluso en redes donde los dispositivos no se ven entre sí.
- **Chromecast.** Algunas redes (hoteles, oficinas, residencias de estudiantes, algunas redes en malla o de invitados) bloquean la búsqueda de Chromecast. Si Google Home, en el mismo iPhone, tampoco ve el Chromecast, es la red la que lo bloquea. Usa tu propio router o un punto de acceso personal, u otra forma de reproducción.
- **Sigue sin aparecer.** Reinicia el televisor y el router, y vuelve a abrir Caster Show.

## Un vídeo no se reproduce {#wont-play}

El reproductor te dice qué ha pasado y qué puedes hacer. Los casos más habituales:

- **DRM.** Caster Show no puede reproducir ni enviar a un televisor los vídeos protegidos con DRM, como los de los servicios de streaming de pago.
- **El sitio lo rechaza.** Algunos sitios solo entregan el vídeo al navegador que abrió la página. Caster Show lo envía entonces a través del iPhone. Si el televisor sigue sin poder reproducirlo, míralo en el iPhone.
- **El vídeo equivocado.** Una página suele tener varios vídeos, entre ellos anuncios. Abre la lista de vídeos y elige otro.
- **No se encuentra ningún vídeo.** Inicia primero el vídeo en la página: algunos sitios solo lo cargan entonces. Si la lista sigue vacía, prueba **Solicitar sitio web de escritorio** en el menú de la página (los tres puntos).
- **El enlace ha caducado.** Puede que un vídeo abierto desde el historial ya no exista en su antigua dirección. Caster Show vuelve a abrir la página para que lo inicies desde allí.
- **El formato.** AirPlay y el Apple TV reproducen HLS y MP4. DASH y WebM solo funcionan en un Chromecast.

### A través del iPhone (el relay) {#relay}

Algunos vídeos necesitan datos que solo tiene el navegador, como las cookies del sitio. En esos casos, el iPhone descarga el vídeo y lo pasa al televisor por tu Wi-Fi. El reproductor lo indica con **a través de este iPhone**. Mientras se reproduce, deja Caster Show abierta y el iPhone en la misma red Wi-Fi que el televisor. En un Apple TV también puedes elegir **Probar a través de este iPhone** después de un rechazo.

## El bloqueador de anuncios {#blocker}

Caster Show bloquea anuncios, ventanas emergentes y redirecciones. El escudo a la izquierda de la dirección muestra cuántos elementos se han bloqueado en la página. Tócalo para:

- activar o desactivar el bloqueo en todos los sitios (**Bloquear anuncios y ventanas**) o en el sitio en el que estás, si no funciona con el bloqueo;
- ocultar algo que se haya colado (**Ocultar un elemento…** y, después, tócalo);
- actualizar las listas de filtros (**Actualizar**).

Las listas de filtros son EasyList y EasyList Italy. La app las descarga y las renueva cada pocos días. Ningún bloqueador lo detiene todo.

## La privacidad en breve {#privacy}

- Sin cuenta, sin anuncios nuestros, sin analíticas nuestras, sin rastreo.
- El historial, los marcadores, las pestañas y las cookies se quedan en tu dispositivo. Las pestañas privadas no dejan rastro.
- Puedes desactivar **Guardar historial de vídeos** en Ajustes → Privacidad y borrar tu historial con **Historial → Borrar**.
- La cámara solo se usa cuando escaneas el código de tu televisor.

Los detalles están en la [política de privacidad]({% include prefix.html %}privacy/).

## Contacto {#contact}

Escribe a {% include email.html %}. Ayuda que indiques el sitio, el tipo de televisor y lo que decía el reproductor.

Si te pedimos un registro: activa **Ajustes → Ayuda → Modo de depuración**, repite el problema y comparte el archivo desde esa misma pantalla. El registro nombra los sitios, no las direcciones completas, y no se envía nada si no lo compartes tú.
