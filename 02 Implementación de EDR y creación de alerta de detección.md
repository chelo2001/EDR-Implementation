# 🛠️Implementación de EDR

## Inicialización del EDR
Para implementar la solución de EDR de LimaCharlie, primero se debe ir a la siguiente URL <https://limacharlie.io> y registrarse con cualquiera de las opciones de registro. Una vez creada una cuenta, se debe iniciar sesión y crear una compañía para obtener acceso al EDR. Una vez dentro, se debería ver algo así.

<div align="center">
  <img src="images/panel-limacharlie.png" alt="Panel de LimaCharlie: primeros pasos y detecciones" width="900">
  <br>
  <em>Figura 1. Panel principal de LimaCharlie</em>
</div>

## Configuración de la máquina Windows
El endpoint a monitorear corresponde a una máquina virtual con sistema operativo Windows 10, ejecutada sobre Oracle VM VirtualBox. A continuación, se detallan las características de hardware virtual asignadas a dicha máquina:

| Componente | Especificación |
|---|---|
| Sistema operativo | Windows 10 |
| Procesador (vCPU) | 2 núcleos |
| Memoria RAM | 8 GB |
| Almacenamiento | 50 GB (disco virtual, formato: VDI) |
| Adaptador de red | Adaptador puente |

## Implementación del agente
Para la recepción de eventos de la máquina Windows en el EDR se debe instalar un agente en la máquina. Para ello se debe ir a la opción de "claves de instalación", crear una nueva clave de instalación y posteriormente ir a la opción de "lista de sensores" para crear un nuevo sensor haciendo clic en la opción que se muestra en la Figura 2.

<div align="center">
  <img src="images/lista-sensores-agregar-sensor.png" alt="Lista de sensores de LimaCharlie con el botón Agregar sensor resaltado" width="900">
  <br>
  <em>Figura 2. Opción «Agregar sensor» en la lista de sensores</em>
</div>

Al hacer clic en dicha opción, se debe seleccionar el sistema operativo del endpoint (Windows en este caso) y seleccionar la clave de instalación creada anteriormente. Luego de eso se debe ejecutar en el endpoint el comando en PowerShell que se mostrará en el paso 3, como se muestra en la Figura 3.

<div align="center">
  <img src="images/instalar-sensor-copiar-comando.png" alt="Instalación de un sensor de Windows en LimaCharlie con el botón Copiar comando resaltado" width="900">
  <br>
  <em>Figura 3. Comando de instalación del sensor en PowerShell</em>
</div>

Una vez hecho esto, se tendría que poder ver el sensor en la lista de sensores y recibir correctamente los eventos generados en la máquina Windows.

# 🕵️Creación de regla de detección de uso de herramienta de hacking

## Visualización de eventos generados por la herramienta
En este caso, se utilizará una herramienta en el endpoint con el fin de simular un ciberataque. La herramienta seleccionada es [LaZagne](https://github.com/AlessandroZ/LaZagne), una aplicación de código abierto diseñada para recuperar credenciales almacenadas localmente en el sistema, cuyo código fuente y ejecutables pueden obtenerse desde su repositorio oficial en GitHub.

Para poder descargarla y ejecutarla, es necesario desactivar previamente la protección en tiempo real de Windows Defender en la máquina virtual, ya que el antivirus identifica esta herramienta como software potencialmente malicioso y bloquea su ejecución.

Una vez descargada la herramienta y ejecutada en PowerShell como administrador, es posible visualizar los eventos asociados en el EDR, como se muestra en la Figura 4.

<div align="center">
  <img src="images/cronologia-eventos-lazagne.png" alt="Cronología de LimaCharlie con los eventos de LaZagne.exe resaltados" width="900">
  <br>
  <em>Figura 4. Eventos de ejecución de LaZagne.exe registrados en la cronología del sensor</em>
</div>

En la imagen se observan los eventos generados durante la ejecución de la herramienta LaZagne. Además de los eventos asociados al propio proceso `LaZagne.exe`, se aprecian procesos `cmd.exe` que invocan `reg.exe` mediante el comando `reg save`. Este mecanismo es utilizado por la herramienta y permite exportar a archivos claves del registro de Windows almacenadas en disco, a partir de las cuales es posible extraer los hashes de las cuentas locales del equipo.

## Creación de regla de detección
Para crear una regla que detecte el uso de la herramienta LaZagne en el endpoint, se debe configurar una nueva regla seleccionando "añadir regla" en la sección de reglas D&R, como se muestra en la Figura 5.

<div align="center">
  <img src="images/reglas-dr-anadir-regla.png" alt="Reglas de Detección y Respuesta de LimaCharlie con el botón Añadir regla resaltado" width="900">
  <br>
  <em>Figura 5. Opción «Añadir regla» en las reglas de Detección y Respuesta</em>
</div>

Al hacer clic, se verá una pestaña como la que se muestra en la Figura 6.

<div align="center">
  <img src="images/regla-deteccion-respuesta.png" alt="Regla MyDFIR-Lazagne-SOAR-EDR en LimaCharlie con las secciones Detectar y Respuesta resaltadas" width="900">
  <br>
  <em>Figura 6. Secciones de detección y respuesta de la regla MyDFIR-Lazagne-SOAR-EDR</em>
</div>

En este apartado se deben configurar los bloques de detección y respuesta para crear la regla. En el bloque de detección se ingresan las condiciones para que la regla se active y en el bloque de respuesta lo que debe hacer el EDR al cumplirse las condiciones de detección. Para saber qué información ingresar en el bloque de detección, se puede ir al registro de eventos en el EDR y visualizar la información que genera el evento cuando se ejecuta la herramienta. La información del evento relacionado con la ejecución de la herramienta es la siguiente:

<div align="center">

<table>
<tr>
<td>

```json
{
  "event": {
    "BASE_ADDRESS": 140701676535808,
    "COMMAND_LINE": "\"C:\\Users\\marcelo\\Downloads\\LaZagne.exe\"",
    "FILE_IS_SIGNED": 0,
    "FILE_PATH": "C:\\Users\\marcelo\\Downloads\\LaZagne.exe",
    "HASH": "dc06d62ee95062e714f2566c95b8edaabfd387023b1bf98a09078b84007d5268",
    "MEMORY_USAGE": 22573056,
    "PARENT": {
      "BASE_ADDRESS": 140701676535808,
      "COMMAND_LINE": "\"C:\\Users\\marcelo\\Downloads\\LaZagne.exe\"",
      "FILE_IS_SIGNED": 0,
      "FILE_PATH": "C:\\Users\\marcelo\\Downloads\\LaZagne.exe",
      "HASH": "dc06d62ee95062e714f2566c95b8edaabfd387023b1bf98a09078b84007d5268",
      "MEMORY_USAGE": 5160960,
      "PARENT_ATOM": "892afac29e067c2678ffbc076b0dd34a",
      "PARENT_PROCESS_ID": 8404,
      "PROCESS_ID": 10496,
      "SECURITY_ID": "S-1-5-21-908584312-1124837520-1491705790-1000",
      "THIS_ATOM": "0e3989cb2a99fa92d3261c496b10841c",
      "THREADS": 3,
      "TIMESTAMP": 1796244507862,
      "USER_NAME": "WINDOWS10\\marcelo"
    },
    "PARENT_PROCESS_ID": 10496,
    "PROCESS_ID": 2760,
    "SECURITY_ID": "S-1-5-21-908584312-1124837520-1491705790-1000",
    "THREADS": 3,
    "USER_NAME": "WINDOWS10\\marcelo"
  },
  "routing": {
    "arch": 2,
    "did": "",
    "event_id": "2cd6bb20-f13b-4b4a-8ab1-ac6a9f80c223",
    "event_time": 1796244508108,
    "event_type": "NEW_PROCESS",
    "ext_ip": "186.189.97.178",
    "hostname": "windows10",
    "iid": "d588abc7-5efb-4aca-9f41-a8c672acae18",
    "int_ip": "192.168.100.147",
    "latency": 2788,
    "moduleid": 2,
    "oid": "955c7114-6eff-4a9c-895e-989a734d1b82",
    "parent": "0e3989cb2a99fa92d3261c496b10841c",
    "plat": 268435456,
    "sid": "74bedda8-ad07-44b6-a750-fc95b4835584",
    "tags": [],
    "this": "926d67ccac1f9fa2793187fc6b10841d"
  },
  "ts": "2026-12-02 20:48:28"
}
```

</td>
</tr>
</table>

<em>Evento NEW_PROCESS de LaZagne.exe (PID 2760) registrado por el sensor de LimaCharlie</em>

</div>

En este caso se puede configurar una regla que detecte cuando el `FILE_PATH` de un evento termine en `lazagne.exe` y, además, se puede añadir una condición de activación para cuando el `HASH` coincida (lo que hará que se detecte el evento de forma definitiva, pues el valor hash siempre será el mismo aunque se renombre el ejecutable de la herramienta). Por tanto, el bloque de detección quedaría de la siguiente manera:

<div align="center">

<table>
<tr>
<td>

```yaml
events:
  - NEW_PROCESS
  - EXISTING_PROCESS
op: and
rules:
  - op: is windows
  - op: or
    rules:
      - case sensitive: false
        op: ends with
        path: event/FILE_PATH
        value: lazagne.exe
      - case sensitive: false
        op: ends with
        path: event/COMMAND_LINE
        value: all
      - case sensitive: false
        op: contains
        path: event/COMMAND_LINE
        value: lazagne
      - case sensitive: false
        op: is
        path: event/HASH
        value: dc06d62ee95062e714f2566c95b8edaabfd387023b1bf98a09078b84007d5268
```

</td>
</tr>
</table>

<em>Lógica de detección de la regla MyDFIR-Lazagne-SOAR-EDR</em>

</div>

En este caso se agregaron las siguientes condiciones en la regla:

| N.º | Campo (`path`) | Operador (`op`) | Valor (`value`) | Distingue mayúsculas | Qué detecta |
|---|---|---|---|---|---|
| 1 | `event/FILE_PATH` | `ends with` | `lazagne.exe` | No | Ejecutable con el nombre original, desde cualquier carpeta |
| 2 | `event/COMMAND_LINE` | `ends with` | `all` | No | Ejecuciones con el argumento final `all`, que lanza todos los módulos de LaZagne |
| 3 | `event/COMMAND_LINE` | `contains` | `lazagne` | No | Ejecuciones donde el nombre aparece en la ruta o en los argumentos |
| 4 | `event/HASH` | `is` | `dc06d62ee95062e714f2566c95b8edaabfd387023b1bf98a09078b84007d5268` | No | Ese binario exacto, aunque lo renombren |

Y para el bloque de respuesta se configuró lo siguiente:

<div align="center">

<table>
<tr>
<td>

```yaml
- action: report
  metadata:
    author: MyDFIR
    description: Detects LAZagne tool
    false_positives:
      - Unlikely
    level: medium
    references:
      - https://github.com/AlessandroZ/LaZagne
    tags:
      - attack.credential_access
  name: MyDFIR-Hacktool_LAZagne
```

</td>
</tr>
</table>

<em>Acción de respuesta de la regla MyDFIR-Lazagne-SOAR-EDR</em>

</div>

Esta configuración hace que el EDR genere una alerta de detección.

## Prueba de la regla creada

Es posible probar antes si la regla creada funcionará correctamente haciendo clic en "probar regla", como se muestra en la Figura 7.

<div align="center">
  <img src="images/regla-probar-regla.png" alt="Editor de la regla MyDFIR-Lazagne-SOAR-EDR en LimaCharlie con el botón Probar regla resaltado" width="900">
  <br>
  <em>Figura 7. Opción «Probar regla» en el editor de reglas de Detección y Respuesta</em>
</div>

Al hacer clic en esa opción y pegar el evento asociado a la ejecución de la herramienta LaZagne, se verifica si existen coincidencias con las condiciones configuradas, tal como se ilustra en la Figura 8.

<div align="center">
  <img src="images/probar-regla-coincidencia.png" alt="Prueba de la regla en LimaCharlie con el resultado Coincide resaltado" width="900">
  <br>
  <em>Figura 8. Resultado de la prueba: el evento de LaZagne.exe coincide con la regla</em>
</div>

En el resultado se puede apreciar que existen coincidencias con las condiciones de la regla creada. Ahora resta ver si se genera la alerta al ejecutar la herramienta en la máquina Windows. Para ello se ejecuta de nuevo la herramienta y se visualizan las detecciones en el EDR del sensor de la máquina Windows, donde se puede apreciar en la Figura 9 que efectivamente se detectó la ejecución de la herramienta.

<div align="center">
  <img src="images/detecciones-lazagne.png" alt="Detecciones de LimaCharlie generadas por la ejecución de LaZagne resaltadas" width="900">
  <br>
  <em>Figura 9. Detecciones generadas por la ejecución de LaZagne.exe</em>
</div>







