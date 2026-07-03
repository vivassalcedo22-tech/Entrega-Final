El formulario de registro que ahuyentaba a los usuarios. 
Contexto · Problema · Acciones · Aprendizajes · Control de versiones


Contexto
Trabajo en el área Web de una empresa que cuenta con diferentes refugios animales en la ciudad, este mes se empezó a implementar un formulario de registro para nuevos adoptantes, así se podrían agilizar los procesos de selección entre candidatos 


Problema
Durante la última semana, el equipo de atención al cliente reportó quejas de usuarios que no podían completar su registro en la plataforma. Al revisar las métricas del sitio, se detectó una pérdida masiva de usuarios en tiempo real. Los sistemas de medición del sitio encendieron una alerta al detectar que el 60% de las personas que iniciaban el registro abandonan la página a los pocos segundos de ingresar. 


Acciones — Paso 1: evidencia (post mortem constructivo)
El formulario presentaba 15 campos obligatorios en una sola pantalla sin división visual. Ante el menor error de tipeo del usuario, el sistema borraba automáticamente todos los datos ya ingresados, obligando a la persona a comenzar de cero.


Acciones — Paso 2: timeline del incidente (post mortem constructivo)
09:00 AM 
Se detecta una caída inusual en la tasa de conversión diaria: el 60% de los usuarios nuevos que entran a la página de registro abandonan el sitio sin completarlo. 
10:15 AM 
Reportan la recepción de múltiples mensajes de usuarios frustrados a través de canales de soporte, quejándose de que "el sistema no los deja avanzar" y "les borra todo". 
11:30 AM 
Se convoca a una reunión de emergencia breve entre Diseño UX/UI y Desarrollo Web para entender el origen del problema. 
12:30 AM 
Se descarta una caída técnica del servidor; la página funciona, el problema está en la interacción de la interfaz. 
02:00 PM 
Realizo pruebas de usabilidad simulando el flujo de un usuario real. Se descubren y registran dos fallas críticas de diseño.
 El formulario exige 15 campos obligatorios en una sola pantalla, abrumando al usuario.
Al cometer un error en cualquier campo, la validación del sistema limpia la pantalla por completo, borrando los datos correctos ya ingresados.
04:30 PM 
El informe se comparte con el equipo técnico para planificar la corrección urgente de las validaciones de datos y la reestructuración del formulario en pasos cortos. .


Acciones — Paso 3: hipótesis (post mortem constructivo)
Hipótesis
Probabilidad
Impacto
A —  El sistema solo valida los datos cuando el usuario hace clic en el botón final de "Enviar", en lugar de verificar campo por campo a medida que escribe. 
Alta
Alto
B — El formulario se diseñó pensando únicamente en los requisitos de datos que el negocio o el área legal necesitaban recolectar, sin pasar por una etapa de pruebas de usabilidad. 
Alta
Alta
C — Se entregó originalmente un prototipo visual segmentado en pasos o con instrucciones claras, pero debido a la falta de comunicación o a la prisa por cumplir con los tiempos de entrega, se implementó una solución estándar de una sola pantalla con validaciones genéricas del navegador. 
Media
Medio


Acciones — Paso 4: priorización
Hipótesis prioritaria: A y B, ya que aunque el formulario se creó respecto a los requisitos necesarios para el refugio, al no validarse con usuarios reales antes de lanzarse, no permitió ver que este no solo presentaba fallas sino que tambien no cumplia con requisitos suficientes para que fuera accesible


Acciones — Paso 5: plan de acción (post mortem constructivo)
Acción
Responsable
Estado
Mitigación y Rediseño del Formulario 
Equipo de desarrollo
Hecho
Reestructurar el formulario largo de 15 campos en un flujo dividido en 3 pantallas cortas y progresivas 
Equipo UX/UI
Hecho
Pruebas rápidas de usabilidad 
Equipo UX/UI
Pendiente
Programar y lanzar la nueva versión en pasos del formulario. 
Equipo de desarrollo
Pendiente



Acciones — Paso 6: cómo se avisó al equipo
Contexto- Detectamos un problema crítico en la pantalla de registro: el 60% de los nuevos usuarios abandona el sitio porque el formulario actual borra todos los datos ingresados ante el menor error de tipeo. Esto está frenando la entrada de nuevos usuarios a la plataforma. Acción- Necesitamos aplicar un parche de emergencia para corregir la validación del código y evitar que se limpien los campos. En paralelo, iniciaremos el rediseño del formulario para dividirlo en 3 pasos cortos y amigables. Deadline: El parche de emergencia en el código debe quedar implementado hoy antes de las 18:00 h. Las propuestas con el nuevo diseño en pasos se presentarán mañana viernes por la mañana. 


Aprendizajes
Lo que cambiaríamos: El no testear o validar el formulario con usuarios antes de lanzarlo, pudo generar que hubiera fallas críticas y de abandono en el sistema que nos enseña que para ayudar a crecer al equipo debemos combinar dos elementos: importarnos profundamente por la persona y desafiar directamente el problema 


Reflexión sobre feedback radicalmente sincero
Cuando se detectó el problema, entendí que el formulario no era adecuado y frustraba a nuestros usuarios. ocultar eso por miedo a ofender a alguien solo hace que sigamos perdiendo usuarios. Señalar este error de frente no es un ataque al trabajo de desarrollo ni de diseño; es cuidar nuestro producto y ayudarnos mutuamente a no repetir soluciones que no funcionan en la práctica. 



