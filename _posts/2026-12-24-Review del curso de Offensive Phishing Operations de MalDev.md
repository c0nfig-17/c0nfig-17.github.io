---
title: Review del curso de Offensive Phishing Operations de MalDev
description: Experiencia sobre el cuso de phishing de MalDev
date: 2026-12-24
categories: [Email]
tags: [domain, email, redteam, passwords, evasion]     # Los tags deben estar siempre en minúsculas.
image:
  path: /assets/img/maldev_phishing/portada.png

---
## 1. Que es MalDev Academy
No me voy a explayar mucho sobre [**MalDev Academy**](https://maldevacademy.com/) y sus cursos de manera general porque este tema ya lo abordé en mi [**Artículo sobre Desarrollo de Malware**](https://c0nfig17.com/posts/Review-curso-Malware-Development-MaldevA-academy/). En general deciros que son unos cursos técnicos bastante avanzados sobre desarrollo, malware y lo que le rodea. En mi opinión son cursos que merecen bastante la pena y son base de muchas mejoras que vas a abordar cuando haces Red Teaming y tareas avanzadas de verdad. No son cursos para empezar ni aunque tengas muchas ganas. Un tema a aclarar es que no hacen examenes de certificación pese a que den una al completar el curso, por lo que depende de ti aprender, creo que eso también implica que no son cursos para realizar cuando estas empezando y quieres tener en el CV algo con lo que midan cuanto sabes. <br>


## 2. Curso de Phishing Operations de MalDev 
El curso como tal es una pasada, pero no es para todo el mundo (como todo lo de MalDev). Si estas buscando algo con lo que no solo mejorar tus ejercicios de phishing sino dar un paso hacia mantener infra, mejorar el funcionamiento, hacer ejercicios más actualizados.... En el [**syllabus**](https://maldevacademy.com/phishing-course/syllabus) del curso puedes ver bastante del contenido que abordarías, como ves no va sobre montarse un phishlet de [**Evilginx**](https://evilginx.com/) y ya, de hecho aunque toca Evilginx y lo tiene en cuenta en diferentes módulos no es el "core" del curso para nada. <br>

Verás difernetes posibilidades entre phishings, robos de token 2FA, Clickfix... con diferentes TTPs. Una de las cosas importantes a tener en cuenta, y por eso creo que es relevante el syllabus, tienes que montar algunas partes de infra o realizar algunas implementaciones que no son comunes. Es decir, en el curso de desarrollo e Malware muchas las cosas las puedes hacer o probar en tu ordenador y ya esta, si bien esto lo puedes hacer aquí también creo que la gracia es montar muchas de estas cosas comprando tus propios dominios y teniendo en cuenta que controles existirán. <br>


![Desktop View](/assets/img/maldev_phishing/1.png)


Una cuestión interesante del curso es que vas a tocar bastantes cuestiones relativas a redirectores y protección del phishing. Si bien es desarrollo web y es bastante sencillo, la parte de trabajo de redirectores no esperaba que tuviese tanto peso en los materiales. Esto es positivo vaya. <br>

Dicho esto creo que hay una particularidad del curso que no se aborda que es el delivery. Es decir te vas a preparar un phishing super chulo en el cual caeria cualquier mortal peeeeero no vas a tener manera sencilla de que llegue al usuario. Es verdad que vas a ver técnicas que permiten que te ayudan a que el dominio este bien categorizado o vas a ver maneras de que algunos escaneres no te detecten, pero claro si no eres capaz de montar infraestructura para el envio de correos estás fastidiado. En ese sentido he estado consultando por el Discord oficial y parece que es una actualización que puede que se vea próximamente, pero creo que todo ese punto tendrás que hacerlo por tu lado. <br>

Un tema importante! Creo que para un analista de SOC que vaya un paso más allá puede ser bastante interesante! Es decir, se ve por debajo muchas protecciones que ponemos desde el Red Team e incluso como aletorizar elementos que muchas veces para el Blue son indicadores 100% certeros. Puede ser interesante trabajar este curso desde este enfoque y aportar un valor adicional en tus analisis. <br>


## 3. ¿Merece la pena? Precio y conclusiones
Como todo, depende. A mi me ha merecido mucho la pena, creo que es contenido que o estaba buscando especificamente o tenia bastante desordenado en mis apuntes. Creo que me ha sido de utilidad para algunos proyectos y que puede serlo para mucha gente. Ahora creo que no sería mi recomendación para todo el mundo, ya que creo que hay que jugar un poco con el desarrollo de phishing y algunas cosas antes de tener respuesta a muchas preguntas. De hecho creo que tampoc termina de cubrir las necesidades principales de alguien que está empezando a desarrollar phishings como es el envio propio y evadir filtros de SPAM y similares. <br>

Creo que por 499$ (y si está de oferta un 25% menos) merece la pena si quieres dar un paso adelante en operaciones avanzadas de phishing. Ahora voy a ser claro, si lo que haces son simples phishing de cultura y concienciación está completamente sobredimensionado. Si necesitas estructurar técnicas, no solo mejorar tus phishlet sino mejorar tu build de Evilginx, desarrollar algunso clickfix, establecer cntroles a tus phishing.... creo que puede ser muy positivo, yo por ejemplo estoy desarrollando mi propio phish-kit, ya que el contenido como esta organizado me está ayudando a organizar, priorizar y ordenar muchas de las tareas que tenia pendientes! <br>

En general como todo lo de MalDev, muy recomendado para el público al que va dirigido.


![Desktop View](/assets/img/maldev_phishing/cert.jpg)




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
