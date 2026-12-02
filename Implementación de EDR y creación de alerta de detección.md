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

Al hacer click en dicha opción, se debe seleccionar el sistema operativo del endpoint (windows en este caso) y seleccionar la clave de instalación creada anteriormente. Luego de eso se debe ejecutar el comando en powershell que se mostrará en el paso 3.

<div align="center">
  <img src="instalar-sensor-copiar-comando.png" alt="Instalación de un sensor de Windows en LimaCharlie con el botón Copiar comando resaltado" width="900">
  <br>
  <em>Figura 3. Comando de instalación del sensor en PowerShell</em>
</div>





