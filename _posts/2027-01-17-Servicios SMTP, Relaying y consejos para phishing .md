---
title: Servicios SMTP, Relaying y consejos para phishing 
description: En este articulo veremos diferentes implicaciones del uso de servicios SMTP en phishing
date: 2027-01-217
categories: [Email]
tags: [domain, email, redteam, passwords, evasion]     # Los tags deben estar siempre en minúsculas.
image:
  path: /assets/img/smtp_relay/portada.png

---
## 1. Introducción al problema
Si estás realizando ejercicios de phishing, o en una fase incial de un Red Team, en multitud de ocasiones te vas a encontrar frente a la necesidad de hacer llegar tus correos maliciosos a usuarios. Con ello te vas a encontrar con controles más básicos, controles que requieren de algo más de customización y algunos problemas recurrentes. Desde la perspectiva de quien no ha realizado estos ejercicios nunca puede pensar que simplemente es enviar el correo y que alguien caiga, pero si quieres hacer las cosas bien y generar un contexto bueno para que el usuario caiga sabrás que pueden existir algunas dificultades para que ese correo llegue al usuario. <br>

![Desktop View](/assets/img/smtp_relay/1.png)

Por ser más claro, puede que a tu correo personal (sobre todo si no tienes los controles necesarios) llegue mucha basura, pero los correos de empresa funcionan de manera diferente y tienen controles diferentes los cuales debes abordar de manera diferentes. Como poco tendrás como operador un servidor SMTP que pretende enviar por correo un correo a otro servidor SMTP, aunque esto se puede complicar mucho más. <br>

Pongamonos en situación, el correo viajará desde nuestro servicio SMTP al servicio SMTP de la empresa. Como base de todo se comprobará SPF, DKIM y DMARC (si no sabes de que estoy hablando deja este artículo y consulta [**este artículo**](https://c0nfig17.com/posts/Email-Spoofing-DKIM,-SPF,-DMARC-&-Fails/) ). Pero pasará por diferentes controles adicionales, por ejemplo un control que tienen algunos proveedores de EDRs es un proxy de entrada de correo el cual verifica todo el contenido antes de llegar a tu servidor SMTP. Una vez llegado puede que te encuentres con controles adicionales con proveedores especializados como [**Mimecast**](https://www.mimecast.com/) o cualquier otro, así como otras implementaciones de su proveedor de EDR o el servicio que sea. Además te encontrarás con que el propio OWA que usa el usuario tendrá controles y analisis a diferentes aspectos del mail, así como dependiendo de la licencia de Microsoft que tengan estarán implementados controles mayores o menores de Microsoft Defender. Porsupuesto para cuando el usuario pinche el link o descargue lo que sea tendrá su control a nivel de endpoint. Es decir, te vas a enfrentar a diferentes capas, en este caso vamos a trabajar sobre las primeras capas del problema y algunos de los remedios que puedes poner.


![Desktop View](/assets/img/smtp_relay/2.png)


## 2. Mi servidor SMTP como atacante
En muchos ejercicios la aproximación que hacemos al envio de mails parte de enviar correos desde un servidor que utilicemos como servidor SMTP. Existen muchas guias para hacer estoy para hacer mejoras sobre la implementación, ahora creo que es relevante comentar algunas de las mejoras que vas a necesitar para que puedas siquiera hacer que llegue a SPAM el correo. En otras ocasiones he utilizado este método para enviar correos maliciosos como podeís ver en [**este artículo**](https://c0nfig17.com/posts/Phishing-OPS/) . <br>

1- Tu proveedor: En muchas ocasiones tu proveedor de servicios bloqueará los puertos asociados al servicio SMTP o incluso filtrará a nivel de Firewall el tráfico relaccionado. Esto se debe a que comunmente han sido utilizados para generar servidores SMTP con los que poder enviar phishing. Esto te obligará a ponerte en contacto con tu proveedor o proporcionar info adicional. Aquí está tu decisión sobre como organizarte y cuanto uso vas a querer hacer del servidor! En ocasiones lo necesitarás! <br>

2- Postman y enviar desde tu máquina: Ten en cuenta que si no conoces con profundidad como funciona SMTP puede ser una buena idea jugar con herramientas como [**swaks**](https://github.com/jetmore/swaks) o [**mailsend**](https://github.com/muquit/mailsend), pero es una mala idea utilizar como servidor SMTP tu propia máquina Kali para enviar los correos. Vas a enviar más información de la que crees e IOCs que ayudarán a que seas detectado! <br>


## 3. Elementos relevantes y cosas a revisar en general
Si estás enviando tus primeros correos estarás pensando en que ojalá la IA hiciese todo por tí. Como nos va a sustituir quizás puedes simplemente delegar en que lo hará todo por tí. <br>

![Desktop View](/assets/img/smtp_relay/3.jpeg)

Como quizás te vienen bien algunas consejos para mejorar la capacidad de que tus correos lleguen te doy algunos elementos relevantes y recursos para abordar los problemas. 

- Mejorar la reputación de tu email: Es habitual que sea la primera vez que esa empresa ficticia que has generado envie correos, por lo que es importante "calentar" el correo y normalizar que envia mails. Esto lo puedes automatizar de manera sencilla. Para esto puedes usar [**Warmer**](https://github.com/WKL-Sec/Warmer) . <br>

- Reputación de tu servidor SMTP: Ten en cuenta que tu IP como servidor SMTP tendrá un comportamiento y reputación asociada como servidor SMTP. Esto es bastante relevante para evitar que seas detectado. 

- Firmas de correo y webs Decoy: Ten en cuenta como se trabaja en un entorno empresarial y trabaja como se hace en una empresa. Dependiendo de que actividad vayas a hacer puede que necesites diseñar firmas de correo custom y apropiadas o webs Decoy que justifiquen la actividad que estas haciendo. <br>

- Reputación del dominio: No me voy a explayar en este apartado porque ya he hecho un [**artículo**](https://c0nfig17.com/posts/Reputaci%C3%B3n-de-dominios-para-Red-Teaming/) centrado en la importancia de la reputación y categorización de dominios en Red Teaming. <br>

- Certificados gratuitos e implicaciones: Es poco conocida las implicaciones que tiene utilizar certificados gratuitos como Let´s Encrypt y el programa de  [**Certificate Transparency**](https://certificate.transparency.dev/) . Es verdad que es sencillo y gratuito pero sobre todo por ello son muy utilizados por atacantes y pueden suponer problemas en el trabajo que realicamos. Para ello te recomiendo revisar [**phishing catcher**](https://github.com/x0rz/phishing_catcher) y [**Cert Stream**](https://certstream.calidog.io/) , es un tema que no se trata de normal pero que detallo algo en el artículo [**Evilginx OPSEC 1**](https://c0nfig17.com/posts/Evilginx-OPSEC-1/) .  <br>

- Protege el link: Una vez envies un solo link, y sobre todo en un primer correo a un usuario, este será revisado por todos los motores de análisis que tenga el objetivo. Es por ello primordial pasar ese control. No solo tendrás que trabajar aspectos como la categorización del dominio, sino también la lectura que hacen de él los diferentes scaneres... En este punto existen muchos acercamientos a este problema, muchos de estos están relaccionados con el uso de redirectores, ofuscación de contenido, delays en carga de la web o utilizar servicios legitimos para enmascarar tu phishing. Ten en cuenta que este apartado puede llevarte más trabajo del que esperas y puede que tengas que combinar varias técnicas, ya que los motores de analisis van mejorando poco a poco. Existen algunos elemenots de la [**charla que dí en Bit UP en 2026**](https://github.com/c0nfig-17/Conferences-presentations/tree/main/2026-Bit-Up-Desarrollo-mejora-e-infraestructura-para-Red-Teaming) que te pueden ayudar para estas tareas. 



## 4. SMTP relayig
Como hemos venido comentando uno de los problemas que vas a encontrar en la realización de tu ejercicio es como enviar un email y que la reputación de tu máquina no se cargue el ejercicio. Como comenté en el punto 2 existen guias para montar tu propio servidor SMTP y en muchos casos puede ser una solución, pero en mi caso no lo es, además en ocasiones tengo que desplegar este servidor SMTP con poco tiempo por lo que estuve investigando sobre como solucionar este problema. <br>

![Desktop View](/assets/img/smtp_relay/4.jpeg)

En este punto tras muchos quebraderos de cabeza es cuando me acordé de los cientos de anuncios de email-marketers prometiendome hacerme rico con una newsletter. Y por una vez, un vendehumos me dió una solución válida ¿porque usar mi servidor SMTP cuando puedo usar el de otro? Existen miles de soluciones que cumplen la misma función y que cuentan con una documentación exacta como para que un vendehumos pueda usarlo. Algunos ejemplos son [**mailgun**](https://www.mailgun.com/) , [**Sendgrid**](https://www.twilio.com/en-us/sendgrid) o [**Mailchimp**](https://mailchimp.com/) . Son servicios que también son muy usados por desarrolladores, por lo que no vas a contar con la categorización de SPAM por defecto. El sentido es el siguiente, básicamente mediante una API contactas con tu servicio de SMTP Relay que configuras previamente. La configuración suele ser estabelcer unos registros y en el peor de los casos una cuota de entrada. Una vez envias la petición el correo se envia desde los servidores SMTP del Relay del proveedor, estos servidores por el propio interés del proveedor tienen buena reputación y trabajan constantemente sobre ella, con lo que consigues pasar los problemas relativos a la categorización del servidor SMTP con facilidad. <br>


![Desktop View](/assets/img/smtp_relay/5.png)

Ten en cuenta que esta técnica la puedes usar con multitud de proveedores pero que cada proveedor es completamente diferente y requieren diferentes cosas para permitirte acceder a sus servicios. Otro punto positivo es que puedes generar herramientas sencillas con IA para realizar tus envios de correo o puedes integrar todo de manera sencilla con [**Gophish**](https://getgophish.com/) u otras herramientas que necesites. <br>



![Desktop View](/assets/img/smtp_relay/final.jpeg)





---
## Apoya el contenido de ciberseguridad en castellano

Si esta publicación te ha sido útil y quieres apoyar mi trabajo para que continúe creando más contenido, aquí te dejo algunas formas de apoyar:

1. **Compartir el contenido**  📲
   Si crees que esta guía puede ser útil para otras personas, compartirla en tus redes sociales es una gran ayuda. 

2. **Donar en Ko-fi**  💖
   Puedes hacer una donación rápida a través de Ko-fi para ayudarme a seguir publicando guías y tutoriales. ¡Cada aportación cuenta y es muy apreciada! 
   <script type='text/javascript' src='https://storage.ko-fi.com/cdn/widget/Widget_2.js'></script><script type='text/javascript'>kofiwidget2.init('Apoya este contenido!', '#455d85', 'A0A41BO608');kofiwidget2.draw();</script> 
   
3. **Usa mi enlace de afiliado de NordVPN y NordPass para mejorar tu seguridad y apoyar la creación de contenido**  🛡️
   Puedes suscribirte a [**NordVPN**](https://go.nordvpn.net/aff_c?offer_id=15&aff_id=132246&url_id=902) con un 75% de descuento y 3 meses gratis o a [**NordPass**](https://nordpass.com/special/?utm_medium=affiliate&utm_term&utm_content&utm_campaign=off488&utm_source=aff132246&aff_free) con un 53% de descuento y 3 meses gratis y mejorar tu seguridad a la vez que apoyas el contenido de ciberseguridad en español. <br>


---

¡Gracias por tu apoyo! 🙏
![Desktop View](/assets/img/banner.png) <br>
