# Eventual conectivity scenarios
**Register:** 
_Escenario:_
El usuario está registrándose, llena el formulario y hace clic en "Registrar", pero pierde la conexión justo antes de que se envíe la solicitud.
_Estrategia:_
1. Guardar localmente el formulario hasta que haya conexión.
2. Intento automático de reenvío cuando se detecta red nuevamente.
3. Feedback visual: "Guardando registro... Se enviará cuando haya conexión".
4. Timeout + Retry backoff si hay reconexión intermitente.

**Login**
_Escenario:_
El usuario trata de iniciar sesión sin conexión.
_Estrategia:_
1. Almacenar credenciales cifradas localmente (si el usuario ha iniciado sesión anteriormente).
2. Permitir modo offline limitado con acceso solo a funciones previamente cargadas (como ver home screen).
3. Mostrar un mensaje claro: “Sin conexión. Inicia sesión cuando recuperes la red”.

**Home Page**
_Escenario:_
La app intenta cargar la información del usuario (tutorías próximas, mensajes, sugerencias) pero no hay conexión.
_Estrategia:_
1. Mostrar datos cacheados (última información cargada).
2. Usar un componente de recarga pull-to-refresh para intentar nuevamente cuando haya red.
3. Indicadores visuales tipo "sincronizando" o "conexión perdida".

**Send notification**
_Escenario:_
Un tutor trata de enviar una notificación a un estudiante, pero no hay conexión.
Estrategia:
1. Guardar la notificación en cola localmente.
2. Implementar una cola de mensajes offline y enviar cuando se recupere la red.
3. Mostrar "Tu notificación se enviará en cuanto se recupere la conexión".

**Bookin a sesión**
_Escenario:_
Un estudiante intenta reservar una tutoría, pero se pierde conexión justo antes de confirmar.
_Estrategia:_
1. Bloquear el botón de confirmación si no hay red estable.
2. Almacenar el intento en caché e intentar confirmar automáticamente luego (si el slot aún está disponible).
3. Mostrar mensaje: "Intentando confirmar tu sesión...".

**Add tutoting sesión**
_Escenario:_
Un tutor agrega disponibilidad pero hay fallas de red.
_Estrategia:_
1. Guardar el cambio localmente y sincronizar luego.
2. Marcar visualmente los slots como “pendientes de sincronización”.
3. Mostrar advertencia suave: “Tus cambios se guardarán en cuanto estés en línea”.

**Leave a review**
_Escenario:_
El estudiante deja una reseña justo al finalizar una sesión pero no hay red.
_Estrategia:_
1. Almacenar la reseña localmente.
2. Mostrar mensaje de confirmación local: “Gracias por tu reseña, se publicará pronto”.
3. Enviar al servidor cuando vuelva la red.


**See notifications**
_Escenario:_
El usuario intenta ver notificaciones pero no hay conexión.
_Estrategia:_
1. Mostrar notificaciones cacheadas.
2. Mostrar mensaje como: “Conectando para buscar nuevas notificaciones…”.
3. Cuando se recupere la red, sincronizar automáticamente en segundo plano.

# Business Questions
*What universities and subjects have the highest demand for tutoring services? (Type 4)
* Which screens in the app do students spend the most time on? (Type 4)
* What's the subject with more subscriptions? (Type 2) 
* How much time does it take for a user to create a profile? (Type 1-Type 3) 
* How many users upload a profile picture? (Type 3)
* Wich are the best rated tutors similar (course) to a tutor ? (Type 2) 


## Features
Booking
## BQ
![image](https://github.com/user-attachments/assets/70051bb3-b302-4b3c-966b-5cc4350d204b)
![image](https://github.com/user-attachments/assets/7f879558-490d-4ff4-8bd9-b4fd34fc7a97)
![image](https://github.com/user-attachments/assets/d5bc52f4-6f2e-42bd-9bcf-c0d71a6cd4d7)
![image](https://github.com/user-attachments/assets/b1c09d61-37ad-46f2-9dd2-9a2d95dd45e6)
![image](https://github.com/user-attachments/assets/64249a5c-00cf-49bd-9462-9d97d5564f1a)
## Caching
Keep User Logged In
# Ethical video
https://www.youtube.com/watch?v=YGRavQRhq0E
