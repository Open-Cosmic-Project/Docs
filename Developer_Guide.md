# Guía del Desarrollador de CosmicOS

Esta guía proporciona las instrucciones necesarias para desarrollar, integrar y desplegar aplicaciones y servicios dentro del ecosistema **CosmicOS**.

---

## 1. Introducción al Ecosistema
CosmicOS es un sistema operativo diseñado para la **seguridad por defecto** mediante el uso intensivo de:
- **Landlock**: Restricciones de archivos a nivel de kernel.
- **Namespaces**: Aislamiento de red, procesos y montajes.
- **Seccomp-BPF**: Filtrado de llamadas al sistema.

### Filosofía de Diseño
<div style="background-color: #f0f0f0; padding: 15px; border-left: 5px solid #333;">
Cualquier proceso que no sea estrictamente necesario para la ejecución de la aplicación debe estar bloqueado por el sandbox. El acceso a recursos externos debe estar mediado por portales específicos gestionados por `cbrokerd`.
</div>

## 2. Ciclo de Vida de Desarrollo
Para desarrollar una nueva aplicación en CosmicOS, se deben seguir estos pasos:

### Paso 1: Definición del Manifiesto
Cada aplicación debe tener un archivo `Manifest.json` (o similar, según la versión del SP) que defina:
- Identificador único de la aplicación.
- Categoría (ej. `system`, `user`, `network`).
- Requerimientos de permisos (archivos, puertos, syscalls).

### Paso 2: Desarrollo del Binario
Las aplicaciones pueden ser escritas en cualquier lenguaje (C, Rust, Go, etc.), pero deben ser compiladas para la arquitectura objetivo (ARM64/RISC-V).

### Paso 3: Empaquetado `.sps`
Utiliza la herramienta de empaquetado para generar el formato `.sps`. 
> **Referencia:** [sps-and-security.md](./sps-and-security.md)

## 3. Comunicación Inter-Proceso (IPC)
CosmicOS utiliza Sockets Unix para la comunicación interna.

### Protocolo de Mensajería
Los mensajes deben seguir una estructura JSON para asegurar la interoperabilidad:
$$
\text{Mensaje} = \{ \text{"id": \uuid, "type": \text{string}, "payload": \text{json}, "timestamp": \text{int64}} \}
$$

### Portales y Mediadores
Para aplicaciones en sandboxes aislados, la comunicación debe pasar por:
1. **cbrokerd**: El broker central.
2. **Portales**: Puntos de entrada definidos en la especificación.

## 4. Pruebas y Validación
Antes de subir un binario al canal **Nebula**, debe pasar las pruebas de sandbox automáticas:
1. **Test de Aislamiento**: Verificar que no se puede escribir fuera de `~/.var/capps/`.
2. **Test de Syscalls**: Verificar que no se llaman funciones prohibidas.
3. **Test de Red**: Verificar que solo se conecta a los endpoints autorizados.

---

## 5. Recursos y Referencias
- **Especificación Maestra:** [CosmicOS-spec.md](./CosmicOS-spec.md)
- **Guía de Compilación:** [building.md](./building.md)
- **Catálogo de Repositorios:** [repositories.md](./repositories.md)
