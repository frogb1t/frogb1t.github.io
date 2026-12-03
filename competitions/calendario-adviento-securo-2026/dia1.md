---
layout: challenge
title: "Day 1 · Apagón en el taller de Santa: ¿DDoS o los elfos con la tostadora?"
date: 2026-12-01
category: web
difficulty: easy
tags: [information-disclosure]
---

---

Vamos a acceder a la aplicación:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia1/1.png)

Vemos que se trata de una compañía de la luz. Analizando la aplicación encuentro la siguiente función:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia1/2.png)

Pero vemos que nos lleva a un inicio de sesión:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia1/3.png)

Pero si intentamos iniciar con cualquier credencial veremos el siguiente mensaje;

![](/assets/images/competitions/calendario-adviento-securo-2026/dia1/4.png)


Vemos que no está disponible. Si seguimos analizando la aplicación vemos que se carga el siguiente archivo JavaScript:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia1/5.png)

Analizando el código JavaScript podemos percatarnos de que se declaran las siguientes variables:

```js
const API = '/api/bff';
const PREVIEW_DOCUMENT_ID = "4b1f9c2e-7a3d-4c6b-9e21-0f5a8d7c1234";
const PREVIEW_VERSION = "1.0";
```

Vemos que está desvelando un ID de un documento. Analizando el código JavaScript podemos ver la siguiente función asíncrona:

```js
async function verFacturaEjemplo() {
  const url = API + '/document/' + PREVIEW_DOCUMENT_ID + '?documentVersion=' + PREVIEW_VERSION;
  const r = await fetch(url);
  if (!r.ok) { toast('No se pudo cargar la previsualización.'); return; }
  const blob = await r.blob();
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = 'solicitud_contrato.pdf';
  a.click();
  toast('Descargando factura de ejemplo (PDF)…');
}
```

Vemos que se declara la siguiente variable:

```js
  const url = API + '/document/' + PREVIEW_DOCUMENT_ID + '?documentVersion=' + PREVIEW_VERSION;
```

Si la montamos y la imprimimos podemos ver que devuelve le siguiente resultado:

```js
>> const url = API + '/document/' + PREVIEW_DOCUMENT_ID + '?documentVersion=' + PREVIEW_VERSION;
> undefined

>> url
> "/api/bff/document/4b1f9c2e-7a3d-4c6b-9e21-0f5a8d7c1234?documentVersion=1.0"
```

Vamos a acceder al endpoint:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia1/6.png)

Nos descarga una solicitud de contrato, si la leemos podremos encontrar la flag:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia1/7.png)

---