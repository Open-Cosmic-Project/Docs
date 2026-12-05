# PhanteonWM

## Descripción

PhanteonWM es el compositor Wayland de CosmicOS, implementado en Rust usando la biblioteca Smithay. Actúa como el punto central para la gestión de ventanas y la renderización gráfica en dispositivos móviles y estaciones de trabajo.

## Especificaciones Técnicas

### Componentes Principales

1. **Backend KMS DRM**: Integra con el subsistema de dispositivo de Linux para aceleración gráfica directa
2. **Renderizado Vulkan/KMS**: Ruta principal de renderizado con soporte para Vulkan y fallback a OpenGL ES
3. **Aislamiento por Aplicación**: Cada aplicación tiene su propio contexto Wayland mediante `wp-security-context-v1`
4. **Protocolos Privilegiados**: Soporta protocolos exclusivos del sistema como overlays, capturas y entrada virtual

### Características de Seguridad

- Asignación única de sockets Wayland por aplicación
- Uso de protocolos de seguridad para proteger el sistema
- Supervisión continua de ventanas con ping/pong `xdg_wm_base`
- En caso de falta de respuesta, solicita reinicio a `kernel.root`

## Implementación

El compositor está implementado en Rust y utiliza:

```toml
[dependencies]
smithay = { version = "0.7", features = ["backend_egl", "backend_gbm", "backend_drm", "backend_session"] }
```

## Integración con el Sistema

PhanteonWM se integra con otros componentes del sistema CosmicOS:

- **kernel.root**: Supervisa el estado de las ventanas y puede solicitar reinicios
- **clauncher**: Lanza aplicaciones dentro del entorno seguro del compositor
- **cosmic-core**: Comparte interfaces comunes para la comunicación entre componentes

## Ruta de Desarrollo

La implementación actual se centra en cumplir con las especificaciones del sistema. En futuras versiones se implementarán:

1. Soporte completo para todos los protocolos Wayland
2. Integración avanzada con el sistema de seguridad
3. Optimizaciones de rendimiento específicas para dispositivos móviles