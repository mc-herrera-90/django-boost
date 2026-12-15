# Gestión de calificaciones tributarias

Este proyecto propone una aplicación web para que los corredores de bolsa administren calificaciones tributarias de eventos de capital y calculen los factores utilizados en la preparación de la Declaración Jurada 1948 (DJ 1948). El caso se enmarca en NUAM, pero el producto académico se concentra en el proceso del corredor: **no implementa la integración regional de las bolsas** ni una conexión automática con NUAM **o el SII**.

Las calificaciones publicadas por la Bolsa se consideran de solo lectura. Las correcciones del corredor se guardan en registros locales y prevalecen en sus consultas, sin modificar el dato original.

## Tecnologías

La propuesta técnica considera:

- **Python 3 y Django** para la aplicación web.
- **PostgreSQL** como base de datos objetivo y **SQLite** para desarrollo local.
- **HTML, CSS y JavaScript** para la interfaz (Django templates).
- **CSV** para la carga masiva de montos y factores.
- **Git** para el control de versiones.

## Módulos principales

<div class="grid cards" markdown>

- :material-format-list-bulleted: **Calificaciones**

    ---

    Permite buscar, ingresar, modificar y eliminar calificaciones por mercado, origen y ejercicio.

    ---

    **Consulta y mantención de registros**

- :material-calculator: **Cálculo de factores**

    ---

    Calcula factores desde los montos ingresados, con precisión de ocho decimales y validaciones de negocio.

    ---

    **Cálculo preciso y validado**

- :material-file-upload: **Carga masiva**

    ---

    Importa CSV con montos de la DJ 1948 o factores, con previsualización y validación antes de confirmar.

    ---

    **Importación con revisión previa**

- :material-shield-check: **Acceso y trazabilidad**

    ---

    Aísla los datos por corredor y registra ingresos, cambios y eliminaciones para facilitar la auditoría.

    ---

    **Confidencialidad e historial de cambios**

</div>

### Calificaciones

El corredor puede filtrar registros por mercado, origen y ejercicio, y administrar sus propias calificaciones. Los datos de la Bolsa se mantienen como referencia de solo lectura; una versión local del corredor prevalece al consultarla.

### Cálculo de factores

El sistema calcula los factores a partir de los montos ingresados y aplica precisión de ocho decimales. La especificación actual valida que la suma de los factores pertinentes no supere 1; también contempla bloquear el cálculo cuando el total de montos es cero.

### Carga masiva

La carga CSV incluye previsualización, validación del formato e identificación de errores antes de guardar. El comportamiento propuesto es **todo o nada**: si hay filas inválidas, no se registra ninguna hasta corregir el archivo. La llave de negocio permite actualizar registros existentes o agregar nuevos.

### Acceso, aislamiento y auditoría

El acceso requiere autenticación. Cada corredor consulta y modifica solo sus propios datos; las acciones relevantes quedan en un log con usuario, fecha y hora, tipo de cambio y valores asociados. La información original de la Bolsa no se altera.

## Alcance del producto mínimo viable

El PMV considera iniciar sesión, buscar calificaciones, ingresar montos y calcular factores, modificar o eliminar registros, cargar montos desde CSV y mantener aislamiento por corredor con registro de cambios.

Quedan fuera del alcance actual la integración automática con NUAM o el SII, la generación de la DJ 1948 y de certificados tributarios, una aplicación móvil y una plataforma regional de negociación. Los supuestos pendientes deben validarse con la contraparte del proyecto.

## Documentación

- [Instalación](instalacion.md)
- [Configuración](configuracion.md)
- [Desarrollo](desarrollo.md)
- [Despliegue](despliegue.md)
- [Seguridad](seguridad.md)
