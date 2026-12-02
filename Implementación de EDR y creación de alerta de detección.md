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
Para la recepción de eventos de la máquina windows en el EDR se debe instalar un agente en la máquina. para ello se debe ir a la opción de 



