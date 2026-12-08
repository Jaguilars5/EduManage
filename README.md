# EduManage

EduManage es una plataforma para apoyar la gestión académica de instituciones educativas. Este repositorio funciona como punto de entrada para sus aplicaciones web, móvil y servidor, integradas como submódulos de Git.

## Proyectos

| Proyecto | Descripción |
| --- | --- |
| [EduManage_WEB](EduManage_WEB/README.md) | Aplicación web para administrar procesos académicos y consultar información según el perfil del usuario. |
| [EduManage_APP](EduManage_APP/README.md) | Aplicación móvil para docentes: asistencia, calificaciones, conducta y actividades. |
| [EduManage_BACK](EduManage_BACK/README.md) | API y servicios del sistema, con módulos académicos, gestión de usuarios y analítica. |

Cada proyecto mantiene su propio ciclo de desarrollo y dependencias. El repositorio padre registra la revisión exacta de cada submódulo para que el conjunto pueda reproducirse.

## Inicio rápido

Clona el repositorio junto con los proyectos:

```sh
git clone --recurse-submodules https://github.com/Jaguilars5/EduManage.git
cd EduManage
```

Si ya tienes el repositorio y necesitas inicializar los submódulos:

```sh
git submodule update --init --recursive
```

Para instrucciones de instalación, configuración y ejecución, consulta el README de cada proyecto. El backend se puede iniciar con Docker Compose desde `EduManage_BACK`; la web y la app móvil requieren sus propias herramientas de desarrollo.

## Estructura

```text
EduManage/
├── EduManage_WEB/   # Aplicación web (submódulo)
├── EduManage_APP/   # Aplicación móvil (submódulo)
└── EduManage_BACK/  # API y servicios (submódulo)
```

## Trabajo con submódulos

Los submódulos quedan fijados a la revisión registrada por este repositorio. Después de actualizar el padre, ejecuta `git submodule update --init --recursive` para sincronizar esas revisiones. Los cambios hechos dentro de un proyecto deben confirmarse en su propio repositorio; luego, el repositorio padre puede registrar el nuevo puntero del submódulo.
