---
layout: challenge
title: "Day 7 · Postales desde el Polo Norte (no abras la de «Tienes un regalo pendiente»)"
date: 2026-12-07
category: web
difficulty: medium
tags: [file-upload]
---

---

Vamos a ver la aplicación web:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia7/1.png)

Vemos que nos permiten subir una imagen, vamos a subir una imagen al azar para ver su flujo:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia7/2.png)

Solicitud realizada:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia7/3.png)

Vamos a probar a ver que ocurre si intentamos subir un archivo PHP:

*test.php*

```php
<?php system($_GET[0]); ?>
```

![](/assets/images/competitions/calendario-adviento-securo-2026/dia7/4.png)

Vemos que la aplicación bloquea subir archivo con extensión PHP. Podemos intentar probar variaciones que interpreten PHP pero no funcionará. Puede que a nivel de back-end emplee una lista blanca solo permitiendo los archivos esperados. 

Si nos fijamos vemos que en la cabecera devuelve que el servidor es `Server: Apache/2.4.71 (Debian)` . Puede que emplee el archivo `.htaccess` para configurar el comportamiento de la carpeta donde se suben los archivos. Vamos a ver si lo emplea:

Para ello intentaremos acceder a `/u/.htaccess` :

![](/assets/images/competitions/calendario-adviento-securo-2026/dia7/5.png)

Vemos que devuelve `403 Forbidden` confirmando la existencia del archivo, de lo contrario devolvería `404 Not Found` . Ahora mediante la solicitud de subida de archivo vamos a intentar sobrescribir el `.htaccess` con el siguiente contenido:

```php
AddType application/x-httpd-php .png
```

Esto lo que hará es que los archivos `.png` se interpreten como archivos PHP. Vamos a probar:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia7/6.png)

Vemos que nos ha permitido sobrescribirlo. Ahora con la misma solicitud de la imagen anterior vamos a meter nuestra web shell:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia7/7.png)

Ahora vamos a acceder a él e intentar ejecutar un comando:

![](/assets/images/competitions/calendario-adviento-securo-2026/dia7/8.png)

Ahora vamos a leer la `flag.txt` :

![](/assets/images/competitions/calendario-adviento-securo-2026/dia7/9.png)

---