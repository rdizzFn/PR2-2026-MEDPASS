# MEDPASS - Sistema de Gestión de Reservas Médicas

## Problema

En muchos centros médicos, la gestión de reservas se realiza mediante llamadas, mensajes o registros manuales. Esto puede generar errores, duplicación de citas y problemas con los horarios disponibles de los médicos.

## Propósito

MedPass busca centralizar la gestión de pacientes, médicos, horarios, citas, historiales médicos y pagos en un solo sistema.

## Usuarios

El sistema está dirigido principalmente a:

- Administradores
- Recepcionistas
- Médicos

También está orientado a clínicas y consultorios médicos.

## Objetivo

Desarrollar un sistema que permita organizar pacientes y médicos, consultar horarios disponibles, registrar citas y facilitar la modificación o cancelación de reservas.

## Descripción general

MedPass está desarrollado utilizando C# y .NET Framework, con SQL Server para la gestión de la base de datos.

El sistema contempla diferentes roles:

- **Administrador:** gestión de usuarios y médicos.
- **Recepcionista:** gestión de pacientes, citas y pagos.
- **Médico:** consulta de citas, pacientes, horarios e historiales médicos.

## Integrantes

| **Integrante** | **Rol** |
|---|---|
| Rodrigo Castillo | Backend y Base de Datos |
| Andres Martinez | Frontend |

## Tecnologías

- C#
- Visual Studio
- .NET Framework 4.7.2
- SQL Server
- SQL Server Management Studio
- Draw.io
- GitHub

## Funcionalidades del sistema

MedPass contempla los siguientes módulos:

- Inicio de sesión y control de acceso según el tipo de usuario.
- Gestión de pacientes.
- Gestión de médicos y especialidades.
- Registro y administración de citas médicas.
- Consulta de horarios de los médicos.
- Gestión de consultas e historiales clínicos.
- Derivación de pacientes.
- Administración de pagos.
- Gestión de perfiles de usuario.

## Estructura del repositorio

```text
PR2-2026-MEDPASS/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   └── PULL_REQUEST_TEMPLATE.md
├── database/
│   ├── BD_ReservasMedicas.sql
│   └── README.md
├── docs/
│   ├── equipo/
│   ├── planificacion/
│   ├── presentaciones/
│   └── proyecto/
├── equipo/
├── src/
│   ├── Presentaciones/
│   ├── Properties/
│   ├── Resources/
│   ├── App.config
│   ├── ConexionBD.cs
│   ├── DiseñoReservasMedicas.csproj
│   ├── DiseñoReservasMedicas.slnx
│   ├── Program.cs
│   ├── packages.config
│   └── README.md
├── .editorconfig
├── .gitignore
├── README.md
├── CONTRIBUTING.md
├── CHANGELOG.md
├── LICENSE
└── SECURITY.md
```

## Documentación

La documentación del proyecto se encuentra organizada en la carpeta `docs`.

- `docs/proyecto/` - Informe del proyecto, flujograma y documentación técnica.
- `docs/planificacion/` - Gantt, planificación y seguimiento del proyecto.
- `docs/presentaciones/` - Presentación del proyecto.
- `docs/equipo/` - Integrantes, roles y acuerdos de trabajo.

### Documentación técnica

- [Visión y alcance](docs/proyecto/vision-y-alcance.md)
- [Requisitos funcionales y no funcionales](docs/proyecto/requisitos.md)
- [Arquitectura del sistema](docs/proyecto/arquitectura.md)
- [Modelo de datos](docs/proyecto/modelo-de-datos.md)
- [Informe del proyecto](docs/proyecto/Informe-Proyecto%20Final%20(1).pdf)
- [Flujograma](docs/proyecto/flujograma.pdf)

### Planificación

- [Planificación del proyecto](docs/planificacion/planificacion.md)
- [Cronograma Gantt](docs/planificacion/gantt.pdf)
- [Seguimiento del proyecto](docs/planificacion/seguimiento.md)

### Equipo de trabajo

- [Integrantes y roles](docs/equipo/integrantes-y-roles.md)
- [Acuerdos de trabajo](docs/equipo/acuerdos-de-trabajo.md)

## Requisitos del entorno

Para ejecutar el sistema se requiere:

- Windows.
- Visual Studio.
- .NET Framework 4.7.2.
- Microsoft SQL Server.
- SQL Server Management Studio.

## Base de datos

El sistema utiliza SQL Server y una base de datos denominada `BD_ReservasMedicas`.

La aplicación utiliza ADO.NET para establecer la conexión y realizar operaciones con la base de datos.

La cadena de conexión se encuentra en `src/ConexionBD.cs` y debe corresponder a la instancia de SQL Server del equipo donde se ejecute el proyecto.

Para más información sobre la preparación de la base de datos, consultar el archivo [database/README.md](database/README.md).

## Instalación y ejecución

### Requisitos previos

- Windows.
- Visual Studio con soporte para desarrollo de escritorio con .NET.
- .NET Framework 4.7.2.
- Microsoft SQL Server.
- SQL Server Management Studio (SSMS).

### Preparación de la base de datos

1. Abrir SQL Server Management Studio.
2. Conectarse a una instancia de SQL Server.
3. Abrir y ejecutar el script `database/BD_ReservasMedicas.sql`.
4. Verificar que se haya creado la base de datos `BD_ReservasMedicas`.

### Preparación del proyecto

1. Clonar o descargar este repositorio.
2. Abrir `src/DiseñoReservasMedicas.slnx` con Visual Studio.
3. Restaurar los paquetes NuGet del proyecto.
4. Compilar la solución para comprobar que no existan errores.

### Ejecución

1. Verificar que SQL Server esté iniciado y que la base de datos esté disponible.
2. Ejecutar el proyecto desde Visual Studio mediante la opción **Iniciar**.

**Nota:** Si se utiliza una instancia diferente de SQL Server, será necesario adaptar la cadena de conexión en `src/ConexionBD.cs`.

## Distribución de la Release Candidate

La versión candidata **MedPass v1.0.0-rc.1** está disponible en GitHub Releases.

[Descargar MedPass-RC1.zip](https://github.com/rdizzFn/PR2-2026-MEDPASS/releases/download/v1.0.0-rc.1/MedPass-RC1.zip)

### Ejecutar la versión distribuida

1. Descargar el archivo `MedPass-RC1.zip` desde la sección [Releases](https://github.com/rdizzFn/PR2-2026-MEDPASS/releases/tag/v1.0.0-rc.1).
2. Extraer el contenido completo del ZIP en una carpeta del equipo. No mover ni eliminar los archivos DLL o de configuración incluidos.
3. Abrir la carpeta extraída.
4. Ejecutar `DiseñoReservasMedicas.exe`.

### Requisitos y consideraciones

- Equipo con Windows.
- .NET Framework 4.7.2.
- La aplicación utiliza SQL Server y la base de datos `BD_ReservasMedicas`; su conexión debe estar configurada para el entorno donde se ejecutará.
- Se debe conservar junto al ejecutable el resto de los archivos incluidos en el paquete.

Esta versión es una **Release Candidate** destinada a pruebas. Aunque el paquete incluye los archivos de la aplicación, todavía está pendiente validar su funcionamiento en otros equipos y entornos.

## Estado actual

El sistema cuenta con módulos desarrollados en C# Windows Forms y una base de datos implementada en SQL Server.

Actualmente se está trabajando en la organización del repositorio, la documentación técnica y la preparación de los archivos necesarios para facilitar su instalación, ejecución y mantenimiento.
