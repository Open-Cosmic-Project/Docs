# Referencia de APIs del Sistema

Este documento detalla las interfaces de comunicación, puntos de entrada y comportamientos de los componentes principales de CosmicOS.

---

## 1. CinitD (PID 1) - Sistema de Inicio
`cinitd` es el encargado de la inicialización del sistema y la supervisión de bajo nivel.

### Procedimientos de Inicio (Lifecycle)
- **`mount_pseudofs()`**: Monta `/proc`, `/sys`, `/dev`, y `/run`. Crucial para la visibilidad del sistema.
- **`disable_kernel_modules()`**: Establece `kernel.modules_disabled = 1` para sellar el kernel contra nuevas cargas de drivers.
- **`launch_kernel_root()`**: Inicia el primer proceso supervisor.

### Supervisión y Watchdog
- **Heartbeat**: Mantiene vivo el `/dev/watchdog` de hardware.
- **SIGCHLD**: Recolecta procesos huérfanos para evitar fugas de PIDs.

## 2. Clauncher - Orquestador de Sandboxing
`clauncher` es la puerta de entrada para ejecutar aplicaciones en entornos aislados.

### Configuración de Sandbox
El launcher lee un `AppManifest` y aplica las siguientes capas:
- **Montajes**: Define directorios de solo lectura (RO) como `/usr` y `/system`.
- **Landlock**: Restringe la escritura exclusivamente al directorio de datos de la aplicación: `~/.var/capps/<app>/`.
- **Seccomp**: Aplica un filtro de llamadas del sistema basado en la `AppClass`.
- **Aislamiento de Red**: Crea un namespace de red vacío a menos que se especifique lo contrario.

## 3. CorchD - Orquestador de Servicios (Go)
`corchd` coordina la lógica del sistema fuera del kernel de manera eficiente.

### Funciones Clave
- **Delegación de Lanzamiento**: Recibe peticiones de ejecución y delega al `clauncher`.
- **Gestión de Portales**: Actúa como intermediario para aplicaciones que necesitan acceso a red o servicios externos.

## 4. Kernel.Root - Supervisor Inmutable
`kernel.root` opera bajo el dominio `kernel_root_t`.

### Reglas de Operación
- **Ventana de Operaciones**: Limitado a 5 operaciones iniciales.
- **Aislamiento**: Bloquea cualquier intento de escalada de privilegios.
- **OOM Killer Mitigation**: Asegura que el supervisor no sea terminado por falta de memoria.

---

## Tabla de Correspondencia de Componentes

| Componente | PID | Función Principal | Dominio SELinux |
|---|---|---|---|
| `cinitd` | 1 | Init / Mounts | `init_t` |
| `kernel.root` | 2 | Supervisor | `kernel_root_t` |
| `clauncher` | Variable | Sandbox / Exec | `clauncher_t` |
| `corchd` | Variable | Orchestration | `corchd_t` |
