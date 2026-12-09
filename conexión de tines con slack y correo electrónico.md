# Conexión de tines con slack
Tines es una plataforma de SOAR (Security Orchestration, Automation, and Response) y automatización de flujos de trabajo centrada en seguridad y operaciones. Su propósito principal es conectar distintas herramientas (como plataformas de telemetría/EDR, SIEM, correo, mensajería o ticketing) para que los procesos repetitivos o de respuesta a incidentes se ejecuten de forma coordinada, rápida y trazable. En este caso tines se utilizará para el recibimiento de alertas de detección del EDR y conexión con otros servicios como slack y correo electrónico para que dicha alerta llegue en forma de notificación. Para la conexión con slack (la cual es una plataforma de mensajería orientada principalmente a equiipos de trabajo) se debe crear primero una cuenta en slack. Luego de eso, se crea un nuevo canal llamado "alertas". Una vez hecho esto, se deben seguir los siguientes pasos.

1. Entrar a https://api.slack.com/apps y pulsar **Create New App**, luego **From scratch**.
2. Ponerle nombre (**Alertas LimaCharlie**) y elegir tu workspace.
3. En **OAuth & Permissions**, sección **Bot Token Scopes**, agregar `chat:write`.
4. Pulsar **Install to Workspace** y aceptar los permisos.
5. Copiar el **Bot User OAuth Token** (`xoxb-...`).
6. En tines, crear el conector de Slack desde **Crear conector** y pegar ese token. 
7. En Slack, invitar el bot al canal: en `#alertas`, escribir `/invite @Alertas LimaCharlie`. Sin esto, Slack responde `not_in_channel`.
8. Copiar el ID del canal (en `#alertas`: clic en el nombre del canal, el ID aparece al final).

De esta forma la alerta de detección llegará a slack al canal de "alertas" como se muestra en la figura 2.

<div style="text-align:center">
  <img src="images/slack_alerta_lazagne_resaltado.png" alt="Canal #alertas de Slack con la alerta MyDFIR-Hacktool_LAZagne generada por LimaCharlie y sus datos resaltados en rojo" width="900"><br>
  <em>Figura X. Alerta de LimaCharlie en Slack al detectar la herramienta LaZagne.</em>
</div>

