
# 🚨Introducción a EDR (Endpoint Detection and Response)

**EDR** es una categoría de herramientas de seguridad que vigila de forma continua los *endpoints* (computadores, servidores, notebooks y, en algunos casos, dispositivos móviles) para detectar actividad maliciosa y permitir responder a ella rápidamente.

Surgió porque los antivirus tradicionales, basados en firmas de malware conocido, no alcanzan a detectar ataques modernos como el malware sin archivos, el abuso de herramientas legítimas del sistema o las intrusiones manuales.

## Cómo funciona

Un EDR instala un agente liviano en cada equipo. Ese agente registra de forma permanente lo que ocurre en el sistema:

- Procesos que se ejecutan y quién los lanzó
- Comandos ejecutados
- Archivos creados o modificados
- Conexiones de red
- Cambios en el registro
- Sesiones de usuario

Esa telemetría se envía a una plataforma central, donde se analiza con reglas, inteligencia de amenazas y análisis de comportamiento. Por ejemplo, un documento de Word que lanza PowerShell, que a su vez descarga algo de internet, es una secuencia sospechosa aunque ningún archivo esté catalogado como malicioso.

## Qué hace

| Función | Descripción |
|---|---|
| **Detecta** | Identifica amenazas conocidas y comportamientos anómalos, y genera alertas con contexto (línea de comandos, ruta del archivo, equipo afectado). |
| **Investiga** | Conserva el historial de actividad para reconstruir cómo entró el atacante y qué hizo (*threat hunting* y análisis forense). |
| **Responde** | Aísla un equipo de la red, termina procesos, pone archivos en cuarentena, elimina persistencias o ejecuta acciones remotas. |
| **Se integra** | Se conecta con SIEM, plataformas SOAR (como Tines), sistemas de tickets o mensajería (como Slack) para automatizar la respuesta. |

## Por qué importa

Un EDR reduce el tiempo entre que un atacante entra y que el equipo de seguridad se entera, y limita el daño al contener rápido el equipo comprometido. Por eso es hoy una pieza base en cualquier estrategia de defensa.

Ejemplos de soluciones de esta categoría: LimaCharlie, CrowdStrike Falcon, SentinelOne y Microsoft Defender for Endpoint.

En este caso se implementará la solución EDR basada en la nube llamada "LimaCharlie", la cual se puede utilizar com EDR o SIEM.

# 🔀Diagrama de flujo de trabajo
La figura 1 ilustra el diagrama de flujo que seguirá la solución al detectar una alerta.

<div align="center">
  <img src="images/flujo-aislamiento-edr.png" alt="Flujo de respuesta automatizada ante detección de HackTool" width="700">
  <br>
  <em>Figura 1. Flujo de aislamiento automatizado con LimaCharlie y Tines</em>
</div>


Como se observa en el diagrama de flujo de la Figura 1, al detectar el uso de una herramienta ofensiva en el *endpoint* —en este caso, LaZagne—, la plataforma genera una alerta de detección y la envía a **Tines**, una herramienta de orquestación y automatización de flujos de trabajo (SOAR). A través de este flujo, el sistema notifica la alerta por correo electrónico y mediante **Slack** (plataforma de mensajería corporativa), solicitando al analista o usuario responsable que confirme si desea aislar el equipo de la red.

* **Respuesta afirmativa ("sí"):** Se ejecuta el aislamiento de red del *endpoint* afectado y se envía una notificación confirmando que el equipo ha sido aislado.
* **Respuesta negativa ("no"):** Se omite el aislamiento de red y se envía un aviso indicando que el equipo permanece conectado, con la recomendación de realizar una investigación a la brevedad.

