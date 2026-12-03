---
layout: challenge
title: "Day 3 · Los elfos montan un bug bounty de 0 €"
date: 2026-12-03
category: web
difficulty: easy
tags: []
---

---

Vamos a ver la aplicación web:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia3/1.png)

Vemos que se trata de una tienda, vamos a crearnos una cuenta:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia3/2.png)

![](/assets/images/competitions/calendario-adviento-securo-2026/dia3/3.png)

Vemos nuestra propia cesta, vamos a probar a añadir un producto a nuestro carrito:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia3/4.png)

Vamos a ver que petición se realiza:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia3/5.png)

Vemos que en el cuerpo de la solicitud `POST` no se está enviando las unidades del producto. Algo que hubiera sido interesante de intentar explotar un `Business Vulnerability Logic` . En la cesta nos da la opción de aumentar las unidades del producto, vamos a probarlo y ver si ahí viaja el valor:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia3/6.png)

![](/assets/images/competitions/calendario-adviento-securo-2026/dia3/7.png)

Vemos que tampoco. Viendo la cesta nos podemos percatar de lo siguiente:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia3/8.png)

<div style="width:100%;height:0;padding-bottom:138%;position:relative;"><iframe src="https://file.notion.com/f/f/08703782-0aa3-40ab-b80b-4e14f5cc5dd3/84a86781-0506-49c1-8962-690435ae30a7/giphy.gif?table=block&id=42bea34f-1b5e-80f6-840b-e290a643d548&spaceId=08703782-0aa3-40ab-b80b-4e14f5cc5dd3&expirationTimestamp=1796428800000&signature=wFrlxUfxMXcH-tNCLwJyZSW7hsc6dapj8qdAqMGTrcU" width="100%" height="100%" style="position:absolute" frameBorder="0"allowFullScreen></iframe></div>
Vemos un punto bastante jugoso. Vamos a interceptar la solicitud que se genera con un código de descuento no válido:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia3/9.png)

Bien, vamos a poner el cupón valido y meter la solicitud en un grupo:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia3/10.png)

Vamos a clonar esta solicitud unas cuantas veces:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia3/11.png)

Bien ahora lanzaremos todas las solicitudes en paralelo, en este caso al ser `HTTP 1.1` su sincronización será por el último byte. Vamos a lanzarlas:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia3/12.png)

Ahora si vamos a la cesta y recargamos:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia3/13.png)

Podemos comprar el peluche gratis gracias a explotar el `Race Condition` para canjear más veces el cupón de descuento. Vamos a comprarlo:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia3/14.png)

---