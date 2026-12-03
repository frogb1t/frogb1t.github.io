---
layout: challenge
title: "Day 2 · Oferta para trabajar con Santa Claus. Media jornada 12 horas"
date: 2026-12-02
category: web
difficulty: medium
tags: [ldap]
---

---

Vamos a ver la aplicación:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia2/1.png)

Probando credenciales predeterminadas no lograremos nada con éxito. Vamos a ver la solicitud que se tramita:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia2/2.png)

Vemos que cuando son credenciales inválidas devuelve un código de estado `401 UNAUTHORIZED` , esto podría ser clave para fuerza bruta si no existen rate limits. Pero no lograremos nada con éxito. Probando cosas como `SQL Injection`, `NoSQL Injection`... tampoco lograremos nada con éxito para bypassear la autenticación.

Algo que nos queda por probar es un `LDAP Injection`:

*Payload*:

```jsx
usuario=a*&clave=*
```

![](/assets/images/competitions/calendario-adviento-securo-2026/dia2/3.png)

Vemos que funcionó, nos inicio sesión como un usuario que empieza por la letra `a`, vamos a ver el panel:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia2/4.png)


Vemos que accedimos como `Álvaro` que no tiene privilegios administrativos. Navegando por la aplicación encuentro lo siguiente:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia2/5.png)

Vemos que existen 2 administradores. Vamos a probar con `Diana`:

*Payload*:

```jsx
usuario=di*&clave=*
```

![](/assets/images/competitions/calendario-adviento-securo-2026/dia2/6.png)

Vamos a acceder al panel:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia2/7.png)

---