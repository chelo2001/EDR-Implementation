## Conexión de tines con slack
Tines es una plataforma de SOAR (Security Orchestration, Automation, and Response) y automatización de flujos de trabajo centrada en seguridad y operaciones. Su propósito principal es conectar distintas herramientas (como plataformas de telemetría/EDR, SIEM, correo, mensajería o ticketing) para que los procesos repetitivos o de respuesta a incidentes se ejecuten de forma coordinada, rápida y trazable. En este caso tines se utilizará para el recibimiento de alertas de detección del EDR y conexión con otros servicios como slack y correo electrónico para que dicha alerta llegue en forma de notificación. Para la conexión con slack (la cual es una plataforma de mensajería orientada principalmente a equiipos de trabajo) se debe crear primero una cuenta en slack. Luego de eso, se crea un nuevo canal llamado "alertas". Una vez hecho esto, se deben seguir los siguientes pasos.

1. Entrar a https://api.slack.com/apps y pulsar **Create New App**, luego **From scratch**.
2. Ponerle nombre (**Alertas LimaCharlie**) y elegir el workspace.
3. En **OAuth & Permissions**, sección **Bot Token Scopes**, agregar `chat:write`.
4. Pulsar **Install to Workspace** y aceptar los permisos.
5. Copiar el **Bot User OAuth Token** (`xoxb-...`).
6. En tines, crear el conector de Slack desde **Crear conector** y pegar ese token. 
7. En Slack, invitar el bot al canal: en `#alertas`, escribir `/invite @Alertas LimaCharlie`. Sin esto, Slack responde `not_in_channel`.
8. Copiar el ID del canal (en `#alertas`: clic en el nombre del canal, el ID aparece al final).

De esta forma la alerta de detección llegará a slack al canal de "alertas" como se muestra en la figura 2.

<p align="center">
  <img src="images/slack_alerta_lazagne_resaltado.png" alt="Canal #alertas de Slack con la alerta MyDFIR-Hacktool_LAZagne generada por LimaCharlie y sus datos resaltados en rojo" width="900">
  <br>
  <em>Figura X. Alerta de LimaCharlie en Slack al detectar la herramienta LaZagne.</em>
</p>



## Conexión de tines con correo electrónico 
Para la conexión de tines con el correo electrónico se realizó una conexión SMTP mediante los siguientes pasos.

### Paso 1: Activar la verificación en 2 pasos en Google

1. Entrar a https://myaccount.google.com/security.
2. Activar **Verificación en 2 pasos**. Google solo permite crear contraseñas de aplicación si está activa.

### Paso 2: Crear una contraseña de aplicación

1. Entrar a https://myaccount.google.com/apppasswords.
2. Crear una contraseña con un nombre descriptivo (por ejemplo, `"3B LimaCharlie"`).
3. Copiar la contraseña de 16 caracteres. Google la muestra una sola vez.
4. No compartirla por chat ni correo. Solo se pega en el conector.

### Paso 3: Crear el conector Gmail (SMTP) en 3B

1. En 3B, ir a **Conectores → Crear**, tipo **Gmail (SMTP)**.
2. Completar:
   * **Usuario:** la dirección de Gmail.
   * **Contraseña:** la contraseña de aplicación del paso 2.
   * **Nombre:** `Gmail`.
   * **Nota:** `Envio de alertas limacharlie`.
3. Guardar y ejecutar **Probar conexión**.

El conector entrega estos valores al paso como variables de entorno:

| Variable | Valor |
| :--- | :--- |
| `SMTP_HOST` | `smtp.gmail.com` |
| `SMTP_PORT` | `587` |
| `SMTP_TLS` | `starttls` |
| `SMTP_USERNAME` | dirección de Gmail |
| `SMTP_PASSWORD` | contraseña de aplicación |

### Paso 4: Compartir el conector con el espacio General

1. Abrir el conector, pestaña **Acceso**.
2. Agregar el espacio **General** con un rol que permita usarlo (por ejemplo, `Connector user`).

> Sin este paso, el conector no se puede adjuntar a los pasos del workflow.

### Paso 5: Adjuntar el conector a los pasos del workflow

* **Notify Gmail:** envía el correo de cada alerta.
* **Execute decision:** envía el correo con el resultado del aislamiento.

### Paso 6: Configurar el envío en el paso Notify Gmail

* Se agregó la dependencia `nodemailer` en `package.json`.
* El script `Notify Gmail/script.ts`:
  1. Recibe la respuesta del paso **LimaCharlie webhook**, que lo dispara mediante `links = ["Notify Slack", "Notify Gmail"]`.
  2. Lee la alerta guardada en `/storage/limacharlie-events`.
  3. Arma el correo:
     * **Asunto:** `[LimaCharlie] <alerta> - <host>`
     * **Cuerpo:** descripción, host, sensor, severidad, tipo de evento, fuente, hora, enlace a LimaCharlie, enlace a la consola de aislamiento e ID del evento.
  4. Se conecta a `smtp.gmail.com:587` con `STARTTLS` usando las variables del conector y envía el correo.

### Paso 7: Prueba

* Se ejecutó **Notify Gmail** con un evento real de LimaCharlie (`eceefc24-c657-4687-8df6-e2228f947c52`).
* **Resultado:** `emailed: true`. Gmail aceptó el mensaje y llegó al correo configurado en el conector. Si no aparece en la bandeja de entrada, revisar **Spam**.

### Paso 8: Publicación

* Se publicó con **Push live** (versión `"Gmail alert workflow"`, 3 de diciembre de 2026).
* Luego se incorporó en la versión `"Human-approval-isolation"`, que también usa el conector desde **Execute decision**.

### Flujo resultante

```text
LimaCharlie (Output webhook)
   → 3B /limacharlie-webhook (guarda la alerta)
   → Notify Gmail (nodemailer + conector Gmail SMTP)
   → smtp.gmail.com:587 (STARTTLS)
   → envío a correo configurado
```
De esta forma, al ejecutar la herramienta "LAZagne", la herramienta tines envía un correo con el nombre de la alerta e información de esta misma tal como se muestra en la figura 3.

<p align="center">
  <img src="images/gmail_alerta_lazagne_resaltado.png" alt="Correo de Gmail con la alerta MyDFIR-Hacktool_LAZagne enviada desde LimaCharlie, con los datos del evento resaltados en rojo" width="900">
  <br>
  <em>Figura X. Notificación por correo de la alerta de LimaCharlie al detectar LaZagne.</em>
</p>

## Procedimiento para ejecución de orden de aislamiento desde enlace en gmail
Como se aprecia en la figura anterior, el correo viene con un enlace que dirige a un sitio web que permite aislar o no la máquina afectada por la herramienta simplemente presionando un botón, tal como se muestra en la figura 3. 

<p align="center">
  <img src="consola_alertas_resaltado.png" alt="Consola Alertas LimaCharlie con la alerta MyDFIR-Hacktool_LAZagne pendiente y los botones para decidir si aislar la máquina" width="900">
  <br>
  <em>Figura X. Consola de alertas para decidir el aislamiento del equipo.</em>
</p>

Para que esto fuera posible, los pasos a seguir fueron los siguientes;

1. **Generar una clave de API en LimaCharlie**
   * Se crea en LimaCharlie, en **Gestión de acceso → REST API**, otorgando el permiso para enviar tareas a los sensores (`sensor.task`). Los permisos deben configurarse como se muestra en la Figura 4, lo cual permite que la página se comunique con LimaCharlie y se ejecuten acciones desde la aplicación web (como aislar la máquina)

<p align="center">
  <img src="images/lc_api_key_permisos_resaltado.png" alt="Pantalla Crear clave de API con la lista de permisos de lectura y escritura resaltada en rojo" width="900">
  <br>
  <em>Figura 4. Creación de la clave de API y selección de permisos de lectura y escritura.</em>
</p>

   * Constituye la única configuración realizada en LimaCharlie para el aislamiento; no se crearon *Outputs*, reglas ni *webhooks* adicionales.

2. **Registrar la credencial en 3B mediante el conector `LimaCharlie-alert-isolate`**
   * Se configuró utilizando el *OID* de la organización y la clave de API, verificándose con una prueba de conexión exitosa.
   * Su uso está restringido a URL que comiencen con `https://api.limacharlie.io/`.
   * Se encuentra compartido con el espacio **General** y adjunto al paso **Execute decision**.

3. **Implementar los componentes del flujo de trabajo (versión `"Human-approval-isolation"`)**
   * **Notify Slack y Notify Gmail:** Se incorporó el enlace `"¿Aislar la máquina? Decidir aquí"`.
   * **Alert console (`/limacharlie-alerts`):** Interfaz web con los controles **Sí, aislar** y **No aislar**.
   * **Alerts API (`/limacharlie-alerts/api`):** Provee a la consola las alertas almacenadas.
   * **Decide alert (`/limacharlie-alerts/decide`):** Registra la decisión adoptada y se vincula con **Execute decision**.
   * **Execute decision:** Transmite la instrucción a LimaCharlie y notifica el resultado de la operación.

Una vez realizado todos los pasos anteriores, se tiene el siguiente flujo de comunicación.
```text
Tu navegador (consola /limacharlie-alerts)
   |
   | 1. POST /limacharlie-alerts/decide  { id, isolate: true }
   ▼
3B: Decide alert — 2. guarda la decisión
   |
   | (enlace interno)
   ▼
3B: Execute decision — 3. POST [https://api.limacharlie.io/v1/](https://api.limacharlie.io/v1/)<sid>/isolation
   |
   | (el proxy de 3B agrega la API key del conector)
   ▼
LimaCharlie — 4. envía la orden al sensor ──▶ Endpoint aislado

```

Ahora, al hacer click en el botón de aislar la máquina, se puede verificar si realmente la máquina se desconectó de la red haciendo ping al sitio de "google.com". Lo cual da error y verifica que realmente la máquina se encuentra desconectada de la red.
<p align="center">
  <img src="images/ping_google_ipv6.png" alt="Consola de PowerShell con el comando ping google.com que falla con Error general y 100% de paquetes perdidos" width="700">
  <br>
  <em>Figura X. Prueba de conectividad con ping a google.com.</em>
</p>
