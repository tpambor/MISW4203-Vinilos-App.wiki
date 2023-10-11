## Repositorios

| Nombre | Ubicación (url/directorio) | Propósito |
|-- | -- | --|
| Applicación Android |[Link repositorio](https://github.com/tpambor/MISW4203-Vinilos-App) | Tiene como propósito la creación de la interfaz de usuario y la experiencia visual de la aplicación móvil para dispositivos Android. |
| Backend | [Link repositorio](https://github.com/tpambor/MISW4203-Vinilos-Back) |  Tiene como propósito principal gestionar la lógica de negocio y el acceso a la base de datos.  | 

## Ramas

| Nombre rama | Propósito
|-------------|----------
| main        | Rama principal del proyecto para integrar el código desarrollado por todos los integrantes. En esta rama también se encuentran cada una de las versiones liberadas del producto.
| develop     | Rama permanente para integrar los cambios desarrollados en cada feature.
| feature/*   | Ramas temporales sobre las cuales se realizará la implementación de funcionalidades o historias de usuario
| release/*   | Ramas temporales que contienen el paquete de funcionalidades que se incluirá en la próxima versión. En esta rama sólo se pueden realizar pequeños ajustes a la funcionalidad, las pruebas o la documentación del código.
| hotfixes/*  | Ramas temporales para la corrección rápida de errores críticos identificados en el entorno de producción

## Flujo

![image](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202314-Backend-Grupo07/assets/1379478/c9cc1faa-7fd1-4661-bb32-d586897d0561)

## Ambientes de desarrollo

| Nombre | Tipo | Rama asociada | URL |
| -- | -- | -- | -- |
| Producción | Backend | main | |
| Desarrollo | Backend | develop | https://misw4203-vinilos-back-dev-f134d6283b6e.herokuapp.com/ |

## Acuerdos

| Acción | Quíen | Cuándo | Dónde |
| -- | -- | -- | -- |
| Clonar el repositorio remoto | Desarrollador | Al inicio del proyecto | Computador del integrante
| Pull de la rama `develop` y crear rama `feature/<id_HU>`, por ejemplo `feature/RTC-2`, desde allá | Desarrollador | Al inicio del desarrollo de una nueva HU/correción | Repositorio local
| Solicitar pull request de `feature/<id_HU>` a `develop` | Desarrollador | Al terminar el desarrollo de una HU y después de haber verificado que cumple la DoD | GitHub |
| Solicitar pull request de `hotfix/*` a `main` | Desarrollador | Al corregir un error crítico | GitHub |
| Crear rama `release/SprintX` | Scrum Master | Al final del sprint | Repositorio remoto
| Solicitar pull request de `release/*` con `main` y crear tag `SprintX` | Scrum Master | Al verificar que todas pruebas pasan y que las HUs incluidas cumplen la DoD | GitHub
| Solicitar aprobación de algún otro integrante del equipo. | Desarrollador | Al solicitar un pull request. | Pull Request |
| Coordinación sobre resolución de conflictos | Desarrollador | Al encontrar conflictos durante un merge | Video llamada/Slack
