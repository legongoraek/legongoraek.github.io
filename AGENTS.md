# AGENTS.md

## SonarQube y Black Duck SCA obligatorios

Codex y Claude Code deben comprobar ambos controles en cada tarea de desarrollo, auditoría o revisión de PR. Antes de aprobar cambios de código, dependencias, configuración o infraestructura, ejecuta las integraciones autorizadas o consulta sus informes para la revisión exacta evaluada.

- **SonarQube**. Verifica el Quality Gate, los problemas nuevos de fiabilidad, seguridad y mantenibilidad, los puntos de seguridad por revisar, la cobertura y la duplicación disponibles.
- **Black Duck SCA**. Verifica las dependencias directas y transitivas, las vulnerabilidades conocidas y el cumplimiento de las políticas de licencias del proyecto.
- Registra por herramienta el commit o revisión, el resultado y una referencia verificable al informe. Distingue problemas previos de los introducidos, corrige los hallazgos del cambio dentro del alcance autorizado y vuelve a validar la revisión final.
- Si un control falla, informa **FALLIDO**. Si falta acceso, integración o evidencia vigente, informa **NO VERIFICADO**, explica el bloqueo y deja la aprobación pendiente. Las herramientas alternativas solo aportan evidencia complementaria. No omitas controles, rebajes umbrales ni publiques código privado en servicios no autorizados.
- Para cambios exclusivamente de texto sin impacto ejecutable, documenta el alcance y respeta los controles exigidos por el repositorio. No declares aprobados análisis que no se ejecutaron.

## Cierre de procesos al terminar

- Al ejecutar una tarea, identifica y conserva los PID, sesiones, contenedores o grupos de procesos que inicies y que puedan seguir activos después de que termine el comando (por ejemplo, servidores de desarrollo, watchers, workers, túneles, tareas en segundo plano o stacks de Docker Compose).
- Antes de dar por terminada la tarea, detén de forma ordenada todo proceso o servicio que hayas iniciado para ella y confirma que ya no siga activo. Usa `try/finally`, `trap` o el mecanismo equivalente del shell para garantizar la limpieza también si el comando falla o se interrumpe.
- Para Docker Compose, detén únicamente los servicios del proyecto que iniciaste para la tarea. No uses cierres globales ni mates procesos ajenos a la tarea; si no puedes atribuir con seguridad un proceso a tu ejecución, no lo termines.
- No dejes comandos en segundo plano, sesiones persistentes ni watchers activos al entregar el trabajo. Informa si algún proceso iniciado no pudo cerrarse y deja claro cuál es y por qué.
