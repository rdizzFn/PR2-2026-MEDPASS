# ENGINEERING REVIEW — MEDPASS

## 2. MISIÓN 02 — Database Assessment

### 2.1. Base de datos actual

- Motor: Microsoft SQL Server.
- Base de datos: BD_ReservasMedicas.
- Tecnología de acceso: ADO.NET.
- Librería: System.Data.SqlClient.
- Script: `database/BD_ReservasMedicas.sql`.
- Clase de acceso a datos: `src/ConexionBD.cs`.

### 2.2. Tablas existentes

| Tabla | Función |
|---|---|
| TB_CITA | Registro de citas médicas. |
| TB_CONSULTA | Información de consultas médicas. |
| TB_DERIVACION | Derivaciones de pacientes. |
| TB_ESPECIALIDAD | Especialidades médicas. |
| TB_HISTORIALCLINICO | Historial clínico de pacientes. |
| TB_HORARIO_MEDICO | Disponibilidad de médicos. |
| TB_MEDICO | Información de médicos. |
| TB_PACIENTE | Información de pacientes. |
| TB_PAGO | Registro de pagos. |
| TB_RECEPCIONISTA | Información de recepcionistas. |
| TB_TRATAMIENTO | Información de tratamientos. |
| TB_USUARIO | Usuarios y acceso al sistema. |

### 2.3. Matriz CRUD

| Tabla | Create | Read | Update | Delete |
|---|---|---|---|---|
| TB_CITA | Sí | Sí | Sí | Baja lógica |
| TB_CONSULTA | NV | NV | NV | NV |
| TB_DERIVACION | Sí | Sí | NV | NV |
| TB_ESPECIALIDAD | NV | Sí | NV | NV |
| TB_HISTORIALCLINICO | Sí | Sí | Sí | No recomendado |
| TB_HORARIO_MEDICO | Sí | Sí | NV | Sí |
| TB_MEDICO | NV | Sí | NV | NV |
| TB_PACIENTE | Sí | Sí | NV | NV |
| TB_PAGO | Sí | NV | NV | NV |
| TB_RECEPCIONISTA | NV | NV | NV | NV |
| TB_TRATAMIENTO | NV | Sí | NV | NV |
| TB_USUARIO | NV | Sí | NV | NV |

**Leyenda:**

- Sí: operación identificada en el código revisado.
- NV: operación no verificada durante esta revisión.
- Baja lógica: modificación del estado sin eliminación física.
- No recomendado: eliminación que podría comprometer la conservación de información clínica.

### 2.4. Registro de citas médicas

El formulario de nuevas citas permite seleccionar:

- Paciente.
- Médico.
- Especialidad.
- Fecha y hora.
- Motivo de consulta.
- Información adicional requerida.

Antes de registrar la cita, el sistema realiza validaciones para comprobar que los campos estén completos y que el médico tenga disponibilidad.

El registro de la cita y su pago asociado utiliza una transacción SQL.

Si ocurre un error durante el proceso, la transacción puede revertirse mediante Rollback.

### 2.5. Consulta y modificación de citas

El sistema permite recuperar las citas almacenadas mediante consultas SELECT y mostrar los resultados en controles DataGridView.

También permite modificar su estado mediante consultas UPDATE.

Entre los estados gestionados se encuentran las citas canceladas y atendidas.

La cancelación conserva el registro de la cita para mantener su trazabilidad.

### 2.6. Pruebas de funcionamiento

| Prueba | Estado |
|---|---|
| Inicio de sesión por roles | Implementado; pendiente de prueba final |
| Registro de pacientes | Implementado; pendiente de prueba final |
| Registro de citas | Implementado; pendiente de prueba final |
| Validación de horarios | Implementado; pendiente de prueba final |
| Cancelación de citas | Implementado; pendiente de prueba final |
| Registro de pagos | Implementado; pendiente de prueba final |
| Gestión del historial clínico | Implementado; pendiente de prueba final |

### 2.7. Mejoras pendientes

- Completar la verificación de las operaciones CRUD.
- Centralizar las cadenas de conexión.
- Eliminar la dependencia de nombres de equipos locales.
- Implementar almacenamiento seguro de contraseñas mediante hash y salt.
- Fortalecer la validación de permisos según los roles.
- Garantizar que no se generen citas duplicadas mediante restricciones y transacciones en la base de datos.
- Implementar copias de seguridad periódicas.
- Incorporar registros de auditoría.
- Proteger la información personal y clínica de los pacientes.
- Realizar pruebas de funcionamiento con múltiples usuarios.

## 3. MISIÓN 03 — Infrastructure Request

### 3.1. Componentes que necesitan instalarse en el servidor

Se solicita una máquina virtual en Proxmox para alojar la base de datos de MedPass.

El objetivo es permitir que los diferentes usuarios del sistema puedan acceder a una base de datos centralizada desde sus respectivos equipos autorizados.

La aplicación Windows Forms continuará ejecutándose en los equipos clientes.

### 3.2. Sistema operativo y software

| Componente | Requerimiento |
|---|---|
| Virtualización | Proxmox VE |
| Sistema operativo invitado | Windows Server 2022 |
| Motor de base de datos | SQL Server 2022 Express, propuesto para pruebas |
| Administración | SQL Server Management Studio |
| Plataforma de desarrollo | C# y Windows Forms |
| Plataforma del cliente | .NET Framework 4.7.2 o compatible |
| Comunicación | TCP/IP |

El script SQL presenta referencias compatibles con SQL Server 2022. La versión instalada actualmente deberá verificarse antes de realizar la migración.

### 3.3. Recursos solicitados

| Recurso | Cantidad |
|---|---|
| Máquinas virtuales | 1 |
| Procesadores virtuales | 4 vCPU |
| Memoria RAM | 8 GB |
| Almacenamiento | 100 GB SSD |
| Conexión | Red privada institucional |
| Dirección IP | Asignada por el administrador |

### 3.4. Arquitectura de conexión

```text
Administrador     Recepcionista       Médico
      |                 |                |
      +-----------------+----------------+
                        |
                        v
             MedPass - Windows Forms
                        |
                        v
                Acceso a datos C#
                        |
                        v
                 Red privada TCP/IP
                        |
                        v
               Máquina virtual Proxmox
                        |
                        v
                   SQL Server
                        |
                        v
                BD_ReservasMedicas
```

### 3.5. Configuración de conectividad

Para permitir la comunicación entre los equipos clientes y el servidor se deberá:

- Configurar una dirección IP para la máquina virtual.
- Habilitar el protocolo TCP/IP de SQL Server.
- Configurar un puerto de comunicación autorizado.
- Modificar las cadenas de conexión.
- Configurar usuarios y permisos de acceso.
- Establecer reglas de firewall.
- Utilizar conexiones cifradas.
- Restringir el acceso a la red institucional o VPN autorizada.

No se deberá exponer directamente SQL Server a Internet.

### 3.6. Justificación de los recursos

MedPass requiere mayores recursos que NEXUS debido a que contempla diferentes usuarios y operaciones simultáneas sobre una base de datos centralizada.

Los 4 vCPU permitirán atender las consultas y transacciones generadas por los usuarios.

Los 8 GB de memoria RAM permitirán ejecutar el sistema operativo y el motor SQL Server en un entorno académico.

Los 100 GB de almacenamiento estarán destinados al sistema operativo, software, base de datos y espacio de trabajo para respaldos.

Los recursos solicitados corresponden a una estimación preliminar y deberán ajustarse según las pruebas de rendimiento.

### 3.7. Seguridad de la información

Debido a que MedPass está relacionado con información médica, se deberán considerar las siguientes medidas:

- Control de acceso basado en roles.
- Protección de credenciales.
- Cifrado de las comunicaciones.
- Copias de seguridad en ubicaciones protegidas.
- Auditoría de operaciones.
- Restricción de acceso a historiales clínicos.
- Utilización de datos ficticios durante las pruebas académicas.

No se recomienda utilizar información real de pacientes hasta implementar y verificar las medidas de seguridad necesarias.

## 4. Participación individual

Mi participación dentro del proyecto MedPass se encuentra orientada al desarrollo de interfaces gráficas mediante Windows Forms, contribuyendo a la interacción entre los usuarios y las funcionalidades del sistema.

Asimismo, la revisión técnica permite identificar oportunidades de mejora relacionadas con la validación de datos, la presentación de información y la integración entre la interfaz gráfica y SQL Server.

## 5. Conclusión

MedPass cuenta con una estructura de software que integra interfaces gráficas, lógica de programación y persistencia mediante SQL Server.

La revisión permite identificar funcionalidades existentes y aspectos pendientes de verificación, especialmente en las operaciones CRUD, la seguridad y la configuración de conexiones.

La implementación de una máquina virtual en Proxmox permitiría avanzar hacia un entorno centralizado de pruebas, facilitando la comunicación entre los diferentes usuarios del sistema.

## 6. Referencias

- Repositorio: https://github.com/rdizzFn/PR2-2026-MEDPASS
- Código fuente: `src/`.
- Formularios: `src/Presentaciones/`.
- Acceso a datos: `src/ConexionBD.cs`.
- Base de datos: `database/BD_ReservasMedicas.sql`.
- Documentación de Microsoft: https://learn.microsoft.com/es-es/sql/
- Documentación de Proxmox: https://pve.proxmox.com/pve-docs/
