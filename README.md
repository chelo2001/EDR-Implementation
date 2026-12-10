# Implementación de EDR con LimaCharlie

Laboratorio en el que se implementa una solución **EDR** con **LimaCharlie** para monitorear los eventos de un equipo Windows, detectar el uso de una herramienta de hacking (**LaZagne**) y responder de forma semiautomática: la alerta llega a Slack y a Gmail, y desde ahí un analista decide si aísla el equipo de la red. Este documento es una introducción general; cada etapa se desarrolla en detalle por separado.

> ⚠️ Proyecto educativo ejecutado en un entorno de laboratorio aislado. La protección en tiempo real de Windows Defender se desactivó en la máquina virtual únicamente para poder ejecutar la herramienta de prueba.

## 🎯 Objetivo

Detectar la ejecución de una herramienta de extracción de credenciales en un endpoint y automatizar la notificación y la respuesta, dejando a una persona al mando de la decisión de aislar el equipo.

## 🧪 Entorno

| Componente | Detalle |
|---|---|
| **EDR** | LimaCharlie (sensor instalado con clave de instalación) |
| **Endpoint** | Máquina virtual Windows 10 en VirtualBox (2 vCPU, 8 GB de RAM, 50 GB de disco, adaptador puente) |
| **Herramienta simulada** | LaZagne (código abierto) |
| **Automatización** | Tines |
| **Notificaciones** | Slack y Gmail (SMTP) |

## 🛡️ Lo que se hizo

1. **Despliegue del EDR:** creación de la cuenta y la organización en LimaCharlie, e instalación del sensor en la máquina Windows para monitorear sus eventos.
2. **Regla de detección (D&R):** creación de la regla `MyDFIR-Lazagne-SOAR-EDR`, que detecta LaZagne por ruta del archivo, línea de comandos y hash, con acción *report* y severidad *medium*.
3. **Prueba de la detección:** ejecución de LaZagne en el equipo, que generó la alerta como se esperaba.
4. **Automatización con Tines:** envío de la alerta a **Slack** y a **Gmail** (mediante SMTP), con un enlace a una página web.
5. **Respuesta con decisión humana:** la página permite elegir si se **aísla** o no la máquina de la red al recibir la alerta.
6. **Verificación del aislamiento:** comprobación de que el equipo aislado pierde la conectividad.

## 🔄 Flujo de respuesta

```text
Equipo Windows (sensor LimaCharlie)
   → Regla D&R detecta LaZagne
   → Tines recibe la alerta
   → Notificación a Slack y a Gmail (SMTP)
   → Enlace a página web: ¿aislar la máquina de la red?
   → Aislamiento del equipo (si el analista lo decide)
```

## 📊 Resultados

| Etapa | Resultado |
|---|---|
| Detección de LaZagne | ✅ La regla coincidió y la alerta se generó al ejecutar la herramienta |
| Notificación | ✅ La alerta llegó a Slack y a Gmail |
| Decisión de aislamiento | ✅ Página web con las opciones *Sí, aislar* y *No aislar* |
| Aislamiento del equipo | ✅ `ping google.com` sin conexión: 4 enviados, 0 recibidos, 100 % perdidos |

## 👤 Autor

**Marcelo Ignacio Cerda Muñoz**
