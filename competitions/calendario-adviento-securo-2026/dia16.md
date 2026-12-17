---
layout: challenge
title: "Day 16 · Interferencias en la comunicación con el polo norte"
date: 2026-12-16
category: web
difficulty: easy
tags: [nosqli]
---

---

Vamos a ver la aplicación web:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia16/1.png)

Vamos a probar credenciales determinadas como `admin:admin` :

![](/assets/images/competitions/calendario-adviento-securo-2026/dia16/2.png)

Vamos a ver la solicitud realizada:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia16/3.png)

Vemos que se envía por JSON. Puede que a nivel de back-end esté usando una base de datos no relacional como **MongoDB**. Algo que podríamos probar es un **NoSQLi.** En este caso vamos al no conocer ningún nombre de usuario válido podemos probar a usar la condición **not equal** en ambos campos para que nos inicie sesión como el primer registro de la colección.

Vamos a probarlo:

*Payload:*

```json
{"usuario":{"$ne":""},"clave":{"$ne":""}}
```

En este caso estamos indicando que para el usuario no sea igual/not equal a `""` *(nada)* y lo mismo para el campo clave. Vamos a enviar la solicitud:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia16/4.png)


Vemos que funciona!! Vamos a ver el panel:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia16/5.png)

--- 
