# Guía rápida de `glass-core` (liquid-glass) para CosmicOS

Repo: https://github.com/ziuus/liquid-glass (MIT, Rust, wgpu 0.19, shaders WGSL, v0.1.0)

> Esta guía sale del código fuente, no de la documentación. Los fragmentos de `GlassSurface`, `Shape`, `Material` y `Spring` los compilé y ejecuté contra `glass-core`. El bucle de ventana está adaptado de `examples/simple-window` y **no lo ejecuté** (no hay GPU ni ventana en mi entorno). Lo no verificado va marcado con ⚠️.

---

## 1. Qué es y qué NO es

**Es:** un renderizador. Le das un fondo (una imagen RGBA) y una lista de "superficies de vidrio" (formas con material), y dibuja el fondo con el vidrio encima: refracción, desenfoque, dispersión, fresnel, brillo especular.

**No es:**
- No tiene widgets, texto, botones ni layout (eso es `glass-ui`, que no vamos a usar).
- No maneja táctil, gestos ni accesibilidad.
- No ve "lo que hay detrás" de otras ventanas. El fondo es una **textura que tú le pasas** (`update_background`). Para vidrio sobre contenido vivo hay que hacerlo dentro del compositor (ver sección 8).

---

## 2. Dependencia

En el `Cargo.toml` del crate que lo use:

```toml
[dependencies]
glass-core = { git = "https://github.com/ziuus/liquid-glass" }
pollster = "0.3"   # para correr el async con block_on
```

Recomendación: haz un fork bajo Open-Cosmic-Project y apunta ahí. Es de un solo autor y está en 0.1.0, así que conviene tenerlo en tu control (y con `Cargo.lock` regenerado a propósito, como el resto de versiones).

---

## 3. Flujo mínimo (los 5 pasos)

1. Crear ventana/superficie.
2. `GlassRenderer::new(ventana, ancho, alto).await`
3. `renderer.update_background(ancho, alto, &rgba)` (el fondo, bytes RGBA8)
4. Armar un `Vec<GlassSurface>`
5. En cada fotograma: `renderer.render(&superficies)`

Además: `renderer.resize(w, h)` cuando cambie el tamaño.

### Firmas reales (leídas del código)

```rust
GlassRenderer::new<W: HasWindowHandle + HasDisplayHandle + Send + Sync + 'static>(
    window: Arc<W>, width: u32, height: u32,
).await

GlassRenderer::new_with_gpu(
    &wgpu::Adapter, Arc<wgpu::Device>, Arc<wgpu::Queue>,
    wgpu::Surface<'static>, width: u32, height: u32,
)

renderer.resize(width, height)
renderer.update_background(width, height, &[u8] /* RGBA */)
renderer.render(&[GlassSurface]) -> Result<(), wgpu::SurfaceError>
renderer.set_power_save(bool)
SharedGpu::new().await   // instance, adapter, device, queue
```

⚠️ **`docs/USAGE_GUIDE.md` está desactualizada**: muestra `new_with_gpu(gpu.clone(), width, height)`, que NO coincide con la firma real de arriba. Fíate del código.

---

## 4. Crear superficies de vidrio

`bounds(x, y, w, h)` va **normalizado** (0.0 a 1.0 respecto a la pantalla).

```rust
use glass_core::geometry::{GlassSurface, Shape};
use glass_core::Material;

let barra = GlassSurface::new()
    .shape(Shape::Capsule)
    .material(Material::LiquidGlass)
    .bounds(0.10, 0.10, 0.80, 0.12)
    .blur(0.0)          // 0.0 = más barato (ver sección 7)
    .refraction(16.0)
    .dispersion(0.12)
    .bevel(14.0)
    .pointer_pos(0.5, 0.5);
```

Este fragmento compila y corre tal cual.

### Formas (`Shape`)
`RoundedRectangle { radius }`, `Capsule`, `Circle`, `Squircle { radius }`, `CustomSdf`

### Materiales (`Material`)
`ClearGlass`, `LiquidGlass`, `FrostedGlass`, `Acrylic`, `Crystal`, `Water`, `Ice`, `Gel`, `SmokedGlass`, `Custom`

### Otros métodos del builder
`.radius()` `.fresnel()` `.specular()` `.roughness()` `.tint(r,g,b,a)` `.curvature()` `.element_type()` `.deformation()` `.style_mode()`

(Campos extra de `GlassSurface`: `custom_params`, `contrast_mode`, `rim_boost`, `inner_glow`, `luminance_threshold`.)

Ojo: `GlassMaterial` / `MaterialType` (módulo `material`) guardan parámetros de vibrancy/blur pero **no** gobiernan directamente a `GlassRenderer`. Lo que manda es el `Material` de cada `GlassSurface` y sus builders.

---

## 5. Animaciones con resortes

```rust
use glass_core::{Spring, SpringParams};

let mut s = Spring::with_params(0.0, SpringParams::snappy());
s.set_target(1.0);          // a dónde quieres llegar

// en cada fotograma:
s.update(dt);               // dt en segundos
let valor = s.value;        // úsalo para escala, posición, etc.
if s.is_at_rest() { /* ya no hace falta redibujar por esto */ }
```

Presets: `default_ui`, `bouncy`, `smooth`, `snappy`, `gentle`.
Para hover hay `GlassTransition::new().hover_in(60.0)` y `.update(dt)`.

---

## 6. Bucle de ventana (adaptado de `simple-window`) ⚠️

El ejemplo real usa winit al estilo 0.29. Esquema:

```rust
let event_loop = EventLoop::new()?;
let window = Arc::new(
    WindowBuilder::new().with_transparent(true).build(&event_loop)?
);
let size = window.inner_size();
let mut renderer = pollster::block_on(
    GlassRenderer::new(window.clone(), size.width, size.height)
);
renderer.update_background(size.width, size.height, &fondo_rgba);

let mut last = std::time::Instant::now();

// en RedrawRequested:
let dt = last.elapsed().as_secs_f32().min(0.05);
last = std::time::Instant::now();
// 1) actualizar resortes con dt
// 2) fijar pointer_pos en cada superficie
match renderer.render(&superficies) {
    Ok(()) => {}
    Err(wgpu::SurfaceError::Lost) => renderer.resize(w, h),
    Err(wgpu::SurfaceError::OutOfMemory) => elwt.exit(),
    Err(e) => eprintln!("render: {e:?}"),
}
```

Para ver el ejemplo de verdad (en tu máquina, con GPU):

```bash
cd /home/angelito/Dev/liquid-glass
cargo run --release -p simple-window
```

`simple-demo` es solo consola (sin GPU), no sirve para ver el vidrio.

---

## 7. Consejos para móvil (rendimiento y batería)

- **Redibuja solo cuando algo cambie.** El ejemplo pide redibujo continuo en `AboutToWait`; en un teléfono eso quema batería. Pide un `request_redraw` solo si hubo input, o si algún resorte `!is_at_rest()`.
- **`present_mode` es `AutoNoVsync`** (fijo en el código). Sin límite de fotogramas, puede girar a toda velocidad. Por eso lo de arriba es importante, y probablemente haya que parchearlo a `Fifo` en el fork.
- **`set_power_save(true)`** cuando el equipo esté en reposo o con poca batería (modo eco del shader).
- **`.blur(0.0)`** donde no haga falta: el shader hace ~32 muestras de desenfoque + 7 de dispersión por fragmento de vidrio, así que es el costo principal.
- **Pocas superficies y pequeñas.** El costo es por fragmento cubierto por vidrio.
- Internamente usa `Limits::default()` y `PowerPreference::LowPower`; en GPUs móviles quizá convenga `Limits::downlevel_defaults()` ⚠️ (por probar).
- El backend está fijo a **Vulkan**.

---

## 8. Plan para CosmicOS

**Etapa 1 (viable ya): shell sobre el fondo de pantalla.**
La shell es un cliente Wayland que usa `glass-core`. El fondo es el wallpaper (`update_background`). El vidrio se ve bien siempre que lo de atrás sea el wallpaper.

- Necesitas un handle de ventana/pantalla para wgpu. Opciones: winit (más fácil) o SCTK + raw-window-handle y crear tú el `wgpu::Surface<'static>` para usar `new_with_gpu`. ⚠️ No probé la ruta con SCTK.
- Para transparencia usa alpha mode PreMultiplied (el código ya lo prefiere si existe, luego PostMultiplied).

**Etapa 2: vidrio sobre contenido vivo (apps detrás).**
`glass-core` hoy no acepta una textura de GPU como fondo ni dibuja a una `TextureView` externa. Habría que hacerlo **dentro de phanteonwm** (el compositor), con un fork que agregue algo como `render_to_view(&TextureView)` y un fondo que sea textura de GPU. Idealmente se contribuye de vuelta al repo original. Las apps pedirían el efecto por el protocolo `theme_engine`. ⚠️ Puede existir un protocolo Wayland de background-effect (staging); no lo verifiqué.

---

## 9. Límites y cosas sin verificar

- No probado en GPU móvil ni en QEMU con lavapipe.
- wgpu 0.19 es viejo; actualizarlo puede romper la API.
- wgpu carga Vulkan con `dlopen`, así que **no habrá binario 100% estático**; la imagen necesita el loader de Vulkan y el driver del SoC (Mesa, aún pendiente).
- Proyecto de un solo autor, v0.1.0: sin táctil, gestos, accesibilidad ni entrada de texto.
- `docs/USAGE_GUIDE.md` desactualizada (ver sección 3).

---

## Chuleta

| Quiero... | Uso |
|---|---|
| Crear el renderizador | `GlassRenderer::new(ventana, w, h).await` |
| Poner el fondo | `update_background(w, h, &rgba)` |
| Dibujar | `render(&superficies)` |
| Cambió el tamaño | `resize(w, h)` |
| Ahorrar batería | `set_power_save(true)`, `.blur(0.0)`, redibujar solo si cambia algo |
| Animar | `Spring` + `SpringParams::snappy()` |
