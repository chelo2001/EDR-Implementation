# Implementación de EDR

## Inicialización de EDR
Para implementar la solución de EDR de LimaCharlie, primero se debe ir a la siguiente URL <https://limacharlie.io> y registrarse con cualquiera de las opciones de registro. una vez creada una cuenta, se debe iniciar sesión y crear una compañía para obtener acceso al EDR. Una vez dentro, se debería ver algo así.

<div align="center">
  <img src="images/panel-limacharlie.png" alt="Panel de LimaCharlie: primeros pasos y detecciones" width="900">
  <br>
  <em>Figura 1. Panel principal de LimaCharlie</em>
</div>

## Configuración de la máquina windows
El endpoint a monitorear corresponde a una máquina virtual con sistema operativo Windows 10, ejecutada sobre Oracle VM VirtualBox. A continuación, se detallan las características de hardware virtual asignadas a dicha máquina:

| Componente | Especificación |
|---|---|
| Sistema operativo | Windows 10 |
| Procesador (vCPU) | 2 núcleos |
| Memoria RAM | 8 GB |
| Almacenamiento | 50 GB (disco virtual, formato: VDI) |
| Adaptador de red | Adaptador puente |

## Implementación del agente
Para la recepción de eventos de la máquina windows en el EDR se debe instalar un agente en la máquina. para ello se debe ir a la opción de "claves de instalación", crear una nueva clave de instalación y posteriormente ir a la opción de "lista de sensores" para crear un nuevo sensor clickeando en la opción que se muestra en la Figura 2.

<div align="center">
  <img src="images/lista-sensores-agregar-sensor.png" alt="Lista de sensores de LimaCharlie con el botón Agregar sensor resaltado" width="900">
  <br>
  <em>Figura 2. Opción «Agregar sensor» en la lista de sensores</em>
</div>

Al hacer click en dicha opción, se debe seleccionar el sistema operativo del endpoint (windows en este caso) y seleccionar la clave de instalación creada anteriormente. Luego de eso se debe ejecutar el comando en powershell que se mostrará en el paso 3 en el endpoint.

<div align="center">
  <img src="images/instalar-sensor-copiar-comando.png" alt="Instalación de un sensor de Windows en LimaCharlie con el botón Copiar comando resaltado" width="900">
  <br>
  <em>Figura 3. Comando de instalación del sensor en PowerShell</em>
</div>

Una vez hecho esto, se tendría que poder ver el sensor en la lista de sensores y recibir correctamente los eventos generados en la máquina windows.

# Creación de regla de detección de uso de herramienta de hacking

## Visualización de eventos generados por la herramienta
En este caso, se utilizará una herramienta en el endpoint con el fin de simular un ciberataque. La herramienta seleccionada es [LaZagne](https://github.com/AlessandroZ/LaZagne), una aplicación de código abierto diseñada para recuperar credenciales almacenadas localmente en el sistema, cuyo código fuente y ejecutables pueden obtenerse desde su repositorio oficial en GitHub.

Para poder descargarla y ejecutarla, es necesario desactivar previamente la protección en tiempo real de Windows Defender en la máquina virtual, ya que el antivirus identifica esta herramienta como software potencialmente malicioso y bloquea su ejecución.

Una vez instalada la herramienta y ejecutada en powershell como administrador, es posible visualizar el siguiente evento en el EDR.

<div align="center">
  <img src="images/cronologia-eventos-lazagne.png" alt="Cronología de LimaCharlie con los eventos de LaZagne.exe resaltados" width="900">
  <br>
  <em>Figura 4. Eventos de ejecución de LaZagne.exe registrados en la cronología del sensor</em>
</div>

En la imagen se observan los eventos generados durante la ejecución de la herramienta LaZagne. Además de los eventos asociados al propio proceso `LaZagne.exe`, se aprecian procesos`cmd.exe` que invocan `reg.exe` mediante el comando `reg save`. Este mecanismo es generado por la herramienta y permite exportar a archivos claves del registro de Windows almacenadas en disco, a partir de las cuales es posible extraer los hashes de las cuentas locales del equipo.

## Creación de regla de detección
Para crear una regla que detecté el uso de la herramienta LAZagne en el endpoint, se debe configurar una nueva regla seleccionando "añadir regla" en la sección de reglas D&R como se muestra en la Figura 4.

<div align="center">
  <img src="images/reglas-dr-anadir-regla.png" alt="Reglas de Detección y Respuesta de LimaCharlie con el botón Añadir regla resaltado" width="900">
  <br>
  <em>Figura 4. Opción «Añadir regla» en las reglas de Detección y Respuesta</em>
</div>

Al hacer click, se verá una pestaña como la que se muestra en la figura 5. 

<div align="center">
  <img src="images/regla-deteccion-respuesta.png" alt="Regla MyDFIR-Lazagne-SOAR-EDR en LimaCharlie con las secciones Detectar y Respuesta resaltadas" width="900">
  <br>
  <em>Figura 5. Secciones de detección y respuesta de la regla MyDFIR-Lazagne-SOAR-EDR</em>
</div>

En este apartado se deben configurar los bloques de detección y respuesta para crear la regla. En el bloque de detección se ingresan las condiciones para que la regla se active y en el bloque de respuesta lo que debe hacer el EDR al cumplirse las condiciones de detección. 










