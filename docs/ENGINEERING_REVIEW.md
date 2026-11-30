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

La base de datos cuenta con 12 tablas que permiten organizar la información de pacientes, médicos, citas, pagos y otros datos necesarios para el funcionamiento del sistema.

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

La siguiente matriz muestra las operaciones identificadas en el código del proyecto y aquellas que todavía necesitan verificarse.

| Tabla | Create | Read | Update | Delete |
|---|---|---|---|---|
| TB_CITA | Sí | Sí | Sí | Baja lógica |
| TB_CONSULTA | NV | Sí | NV | NV |
| TB_DERIVACION | Sí | Sí | NV | NV |
| TB_ESPECIALIDAD | NV | Sí | NV | NV |
| TB_HISTORIALCLINICO | Sí | Sí | Sí | No aplica |
| TB_HORARIO_MEDICO | Sí | Sí | NV | Sí |
| TB_MEDICO | NV | Sí | NV | NV |
| TB_PACIENTE | Sí | Sí | NV | NV |
| TB_PAGO | Sí | Sí | Sí | NV |
| TB_RECEPCIONISTA | NV | NV | NV | NV |
| TB_TRATAMIENTO | NV | Sí | NV | NV |
| TB_USUARIO | NV | Sí | NV | NV |

**Leyenda:**

- **Sí:** operación identificada en el código del proyecto.
- **NV (No verificado):** operación que no se encontró o no se pudo confirmar durante la revisión.
- **No aplica:** operación que no es necesaria para el funcionamiento previsto del sistema.
- **Baja lógica:** el registro se conserva, pero se modifica su estado para indicar que fue cancelado.

En el caso de las citas, la eliminación física no se utiliza porque el sistema conserva el registro y cambia su estado a `Cancelada`.

### 2.4. Registro de citas médicas

El formulario de nuevas citas permite seleccionar:

- Paciente.
- Médico.
- Especialidad.
- Fecha y hora.
- Motivo de consulta.
- Información adicional requerida.

Antes de registrar la cita, el sistema realiza validaciones para comprobar que los campos estén completos y que el médico tenga disponibilidad.

El registro de la cita y su pago asociado utiliza una transacción SQL. Primero se registra la cita en `TB_CITA` y después se crea automáticamente un pago pendiente en `TB_PAGO`.

Si ocurre un error durante el proceso, la transacción puede revertirse mediante `Rollback`. Si ambas operaciones se realizan correctamente, los cambios se confirman mediante `Commit`.

### 2.5. Consulta y modificación de citas

El sistema permite recuperar las citas almacenadas mediante consultas `SELECT` y mostrar los resultados en controles `DataGridView`.

También permite modificar su información y estado mediante consultas `UPDATE`.

Entre las operaciones identificadas se encuentran:

- Cancelación de citas.
- Reprogramación de citas.
- Marcado de citas como atendidas.

La cancelación conserva el registro de la cita para mantener su trazabilidad y evitar la pérdida de información.

### 2.6. Pruebas de funcionamiento

Durante la revisión del código se identificaron las siguientes funcionalidades. Su funcionamiento completo todavía debe comprobarse mediante pruebas finales.

| Prueba | Estado |
|---|---|
| Inicio de sesión por roles | Implementado; pendiente de prueba final |
| Registro de pacientes | Implementado; pendiente de prueba final |
| Registro de citas | Implementado; pendiente de prueba final |
| Validación de horarios | Implementado; pendiente de prueba final |
| Cancelación de citas | Implementado; pendiente de prueba final |
| Registro y actualización de pagos | Implementado; pendiente de prueba final |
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

El objetivo es contar con una base de datos centralizada que permita a los diferentes usuarios del sistema acceder a la información desde sus respectivos equipos autorizados.

La aplicación Windows Forms continuará ejecutándose en los equipos clientes, mientras que el servidor se encargará de almacenar y administrar la información.

Los componentes principales que se necesitan son:

- Una máquina virtual para alojar el servidor.
- Sistema operativo Windows Server.
- Motor de base de datos SQL Server.
- Herramientas para administrar y realizar respaldos de la base de datos.
- Conexión de red para comunicar los equipos clientes con el servidor.

### 3.2. Sistema operativo y software

| Componente | Requerimiento |
|---|---|
| Virtualización | Proxmox VE |
| Sistema operativo invitado | Windows Server 2022 |
| Motor de base de datos | SQL Server 2022 Express, propuesto para pruebas |
| Administración | SQL Server Management Studio (SSMS) |
| Plataforma de desarrollo | C# y Windows Forms |
| Plataforma del cliente | .NET Framework, versión pendiente de confirmar |
| Comunicación | TCP/IP |

El script de creación de `BD_ReservasMedicas` utiliza un nivel de compatibilidad 160, correspondiente a SQL Server 2022.

SQL Server Express puede utilizarse inicialmente para pruebas académicas. Sin embargo, esta edición tiene un límite de 10 GB por base de datos, por lo que si el sistema crece se deberá evaluar una edición superior.

La versión exacta de .NET utilizada por el proyecto deberá confirmarse en su archivo de configuración antes de preparar el entorno definitivo.

### 3.3. Recursos solicitados

| Recurso | Cantidad |
|---|---|
| Máquinas virtuales | 1 |
| Procesadores virtuales | 4 vCPU |
| Memoria RAM | 8 GB |
| Almacenamiento | 100 GB SSD |
| Conexión | Red privada institucional |
| Dirección IP | Asignada por el administrador |

Los recursos propuestos corresponden a una instalación inicial de carácter académico. Su capacidad deberá revisarse según la cantidad de usuarios y el volumen de información que maneje el sistema.

### 3.4. Arquitectura de conexión

La arquitectura propuesta permite que los usuarios accedan a MedPass desde sus equipos y que la aplicación consulte la información almacenada en el servidor central.

```text
       Administrador    Recepcionista    Médico
             |                |             |
             +----------------+-------------+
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

Para permitir la comunicación entre los equipos clientes y el servidor se deberán realizar las siguientes configuraciones:

- Asignar una dirección IP a la máquina virtual.
- Habilitar el protocolo TCP/IP en SQL Server.
- Configurar un puerto de comunicación autorizado.
- Actualizar las cadenas de conexión de la aplicación para utilizar el servidor central.
- Configurar los usuarios y permisos necesarios para acceder a la base de datos.
- Establecer reglas de firewall que permitan únicamente las conexiones autorizadas.
- Utilizar conexiones cifradas para proteger la información transmitida.
- Restringir el acceso a la red institucional o a una VPN autorizada.

No se deberá exponer directamente SQL Server a Internet.

Actualmente, la clase `ConexionBD` utiliza una conexión a una instancia local de SQL Server. Para trabajar con el servidor remoto será necesario modificar esa configuración y comprobar que los equipos clientes puedan establecer conexión correctamente.

También se debe centralizar la configuración de conexión, ya que actualmente existen cadenas de conexión en diferentes formularios.

### 3.6. Justificación de los recursos

MedPass requiere recursos que permitan atender las operaciones realizadas por diferentes usuarios sobre una base de datos centralizada.

Los **4 vCPU** permitirán procesar las consultas y transacciones generadas por los usuarios.

Los **8 GB de memoria RAM** permitirán ejecutar el sistema operativo y SQL Server en un entorno académico, aunque su consumo deberá supervisarse durante las pruebas.

Los **100 GB de almacenamiento SSD** estarán destinados al sistema operativo, el software, la base de datos y el espacio necesario para almacenar respaldos.

La red privada institucional permitirá que los equipos autorizados se comuniquen con el servidor sin exponer directamente la base de datos a Internet.

Los recursos solicitados representan una estimación inicial y podrán ampliarse si aumenta la cantidad de usuarios o el volumen de información.

### 3.7. Seguridad de la información

Debido a que MedPass maneja información médica y administrativa, se deben considerar medidas para proteger los datos almacenados y evitar accesos no autorizados.

Las principales medidas propuestas son:

- **Control de acceso:** utilizar roles y permisos para que cada usuario acceda únicamente a las funciones que necesita.
- **Protección de credenciales:** evitar almacenar contraseñas en texto plano y utilizar mecanismos seguros de autenticación.
- **Cifrado de comunicaciones:** proteger la información que se transmite entre los equipos clientes y el servidor.
- **Copias de seguridad:** realizar respaldos periódicos de la base de datos y almacenarlos en ubicaciones protegidas.
- **Auditoría:** registrar las operaciones importantes realizadas sobre la información.
- **Protección de historiales clínicos:** restringir su consulta y modificación a los usuarios autorizados.
- **Datos de prueba:** utilizar información ficticia durante el desarrollo y las pruebas académicas.

No se recomienda utilizar información real de pacientes hasta que las medidas de seguridad y los controles de acceso estén implementados y verificados.

### 3.8. Participación del equipo de desarrollo

El proyecto MedPass es desarrollado por dos integrantes, quienes trabajan en diferentes áreas para construir y mejorar el sistema.

Las responsabilidades se encuentran distribuidas de la siguiente manera:

- **Backend y base de datos:** desarrollo de la lógica relacionada con SQL Server, creación y organización de tablas, definición de relaciones e implementación de operaciones para registrar, consultar y modificar información.
- **Frontend:** desarrollo de las interfaces gráficas mediante Windows Forms, organización de los formularios y elementos visuales con los que interactúan los usuarios.

Ambas áreas se complementan para integrar las funcionalidades del sistema y permitir que los usuarios puedan trabajar con la información almacenada en la base de datos.

El trabajo se mantiene dentro de un mismo repositorio compartido, donde ambos integrantes contribuyen al desarrollo y documentación del proyecto.
