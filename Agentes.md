## **Agentes (roles) del sistema**

Esta sección define los roles que interactúan con la aplicación, sus responsabilidades y sus permisos principales.

### **1\) Administrador**

Responsable de la gestión global del sistema y de la configuración de campañas.

* Capacidades  
  * Alta, edición y baja de campañas (definir tipo, fechas, estado, etc.).  
  * Gestión de cadenas y tiendas (alta/edición/baja) y su participación en campañas.  
  * Asignación y modificación de roles de usuarios, incluyendo Coordinadores y Capitanes por campaña.  
  * Consulta de paneles e informes y exportación de datos.  
* Permisos  
  * Acceso total a las funcionalidades administrativas y de mantenimiento.

### **2\) Coordinador**

Responsable de la planificación operativa de la campaña en su ámbito.

* Capacidades  
  * Creación y gestión de turnos de recogida para campañas/tiendas.  
  * Asignación de voluntarios y capitanes a turnos.  
  * Seguimiento de cobertura y generación de informes operativos.  
  * Consulta de paneles (dashboard) y exportación relacionada con su ámbito.  
* Permisos  
  * Acceso a entidades/tiendas/turnos asignados a su coordinación

### **3\) Capitán**

Responsable de la ejecución en terreno durante la campaña y de su equipo.

* Capacidades  
  * Consulta de los turnos asignados a su equipo.  
  * Control de asistencia y registro operativo durante el turno.  
  * Registro y reporte de incidencias asociadas a turno/tienda.  
* Permisos  
  * Acceso a la información necesaria de tienda/turno/equipo asignado.

### **4\) Responsable de Entidad Colaboradora**

Responsable de la gestión de voluntarios vinculados a una entidad colaboradora.

* Capacidades  
  * Gestión de voluntarios asociados a su entidad.  
  * Consulta del estado de asignaciones y turnos de voluntariado de su entidad.  
  * Registro de incidencias/feedback si aplica al proceso.  
* Permisos  
  * Acceso limitado a los datos de su entidad y sus voluntarios; no acceso a datos globales.

### **5\) Responsable de Tienda**

Responsable del seguimiento del punto de recogida (tienda) asignado.

* Capacidades  
  * Visualización de la información de su tienda y de los turnos programados.  
  * Consulta operativa durante campaña y colaboración en la supervisión local.  
* Permisos  
  * Acceso limitado a la tienda asignada y sus turnos.

### **6\) Voluntario**

Usuario final que participa en la campaña.

* Capacidades  
  * Visualización de la información relevante de su tienda/turno asignado.  
  * Recepción de avisos y recordatorios.  
  * Registro de incidencias y feedback al finalizar el turno (si se habilita).  
* Permisos  
  * Acceso de solo lectura a la información estrictamente necesaria.