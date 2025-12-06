# 🎨 Button Design System

Una librería moderna y completa de botones CSS reutilizables para tus proyectos web.

## ✨ Características

- ✅ **Múltiples variantes**: Filled, Outline, Ghost y Soft
- 📏 **4 tamaños**: Small, Medium, Large y Extra Large
- 🎨 **Colores personalizables**: Usando variables CSS
- ♿ **Accesible**: Estados disabled y loading incluidos
- 📱 **Responsive**: Funciona en todos los dispositivos
- 🚀 **Ligero**: Solo CSS, sin JavaScript requerido
- 🎭 **Formas especiales**: Redondos, cuadrados y ancho completo

## 🚀 Inicio Rápido

### 1. Incluye el CSS en tu proyecto

```html
<link rel="stylesheet" href="css/buttons.css">
```

### 2. Usa las clases en tus botones

```html
<button class="btn btn-primary btn-md">Mi Botón</button>
```

## 📖 Documentación

### Estructura de Clases

Cada botón necesita al menos **3 clases**:

1. `.btn` - Clase base (siempre requerida)
2. Variante de color (ej: `.btn-primary`, `.btn-outline-primary`)
3. Tamaño (ej: `.btn-sm`, `.btn-md`, `.btn-lg`)

```html
<button class="btn btn-primary btn-md">Botón</button>
         ↑      ↑           ↑
       base  variante    tamaño
```

### 🎨 Variantes de Color

#### Filled (Sólido)
```html
<button class="btn btn-primary btn-md">Primary</button>
<button class="btn btn-secondary btn-md">Secondary</button>
<button class="btn btn-success btn-md">Success</button>
<button class="btn btn-danger btn-md">Danger</button>
```

#### Outline (Borde)
```html
<button class="btn btn-outline btn-outline-primary btn-md">Primary</button>
<button class="btn btn-outline btn-outline-secondary btn-md">Secondary</button>
<button class="btn btn-outline btn-outline-success btn-md">Success</button>
<button class="btn btn-outline btn-outline-danger btn-md">Danger</button>
```

#### Ghost (Transparente)
```html
<button class="btn btn-ghost btn-ghost-primary btn-md">Primary</button>
<button class="btn btn-ghost btn-ghost-secondary btn-md">Secondary</button>
<button class="btn btn-ghost btn-ghost-gray btn-md">Gray</button>
```

#### Soft (Suave)
```html
<button class="btn btn-soft-primary btn-md">Primary</button>
<button class="btn btn-soft-secondary btn-md">Secondary</button>
<button class="btn btn-soft-success btn-md">Success</button>
```

### 📏 Tamaños

```html
<button class="btn btn-primary btn-sm">Pequeño</button>
<button class="btn btn-primary btn-md">Mediano</button>
<button class="btn btn-primary btn-lg">Grande</button>
<button class="btn btn-primary btn-xl">Extra Grande</button>
```

| Clase | Padding | Font Size | Min Height |
|-------|---------|-----------|------------|
| `btn-sm` | 8px 16px | 14px | 32px |
| `btn-md` | 12px 24px | 16px | 44px |
| `btn-lg` | 16px 32px | 18px | 56px |
| `btn-xl` | 20px 40px | 20px | 64px |

### 🔄 Estados

#### Disabled
```html
<button class="btn btn-primary btn-md" disabled>Deshabilitado</button>
```

#### Loading
```html
<button class="btn btn-primary btn-md btn-loading">Cargando</button>
```

### 🎭 Formas Especiales

#### Botón Redondo
```html
<button class="btn btn-primary btn-md btn-round">Redondo</button>
```

#### Botón Cuadrado (ideal para iconos)
```html
<button class="btn btn-primary btn-md btn-square">+</button>
```

#### Ancho Completo
```html
<button class="btn btn-primary btn-md btn-block">Ancho Completo</button>
```

### 👥 Grupos de Botones

```html
<div class="btn-group">
  <button class="btn btn-outline btn-outline-primary btn-md">Uno</button>
  <button class="btn btn-outline btn-outline-primary btn-md">Dos</button>
  <button class="btn btn-outline btn-outline-primary btn-md">Tres</button>
</div>
```

## 🎨 Personalización

### Cambiar Colores

Modifica las variables CSS en `css/buttons.css`:

```css
:root {
  --btn-primary: #6366f1;        /* Cambia el color primario */
  --btn-primary-hover: #4f46e5;  /* Color al hacer hover */
  --btn-secondary: #ec4899;      /* Color secundario */
  /* ... más variables */
}
```

### Cambiar Border Radius

```css
:root {
  --btn-radius: 12px;  /* Cambia la redondez de los bordes */
}
```

### Cambiar Sombras

```css
:root {
  --btn-shadow: 0 2px 4px rgba(0, 0, 0, 0.2);
  --btn-shadow-hover: 0 4px 8px rgba(0, 0, 0, 0.3);
}
```

## 💡 Ejemplos de Uso

### Formulario
```html
<form>
  <input type="text" placeholder="Tu nombre">
  <input type="email" placeholder="Tu email">

  <div style="display: flex; gap: 10px;">
    <button type="submit" class="btn btn-primary btn-lg">
      Enviar
    </button>
    <button type="button" class="btn btn-ghost btn-ghost-gray btn-lg">
      Cancelar
    </button>
  </div>
</form>
```

### E-commerce
```html
<div class="product-card">
  <h3>Producto Increíble</h3>
  <p>$99.99</p>

  <div style="display: flex; gap: 10px;">
    <button class="btn btn-success btn-md" style="flex: 1;">
      Agregar al Carrito
    </button>
    <button class="btn btn-outline btn-outline-secondary btn-md btn-square">
      ♡
    </button>
  </div>
</div>
```

### Call to Action
```html
<section class="hero">
  <h1>Bienvenido a Nuestro Producto</h1>
  <p>La mejor solución para tu negocio</p>

  <button class="btn btn-primary btn-xl btn-round">
    Comienza Gratis
  </button>
</section>
```

## 📁 Estructura del Proyecto

```
button-design-system/
├── css/
│   └── buttons.css          # Estilos de los botones
├── examples/
│   └── (tus ejemplos)       # Ejemplos personalizados
├── index.html               # Documentación interactiva
└── README.md                # Este archivo
```

## 🌐 Ver la Documentación

Abre `index.html` en tu navegador para ver todos los botones en acción con ejemplos interactivos.

## 🔧 Integración

### Con HTML
```html
<!DOCTYPE html>
<html>
<head>
  <link rel="stylesheet" href="path/to/buttons.css">
</head>
<body>
  <button class="btn btn-primary btn-md">Mi Botón</button>
</body>
</html>
```

### Con React
```jsx
function MyComponent() {
  return (
    <button className="btn btn-primary btn-md">
      Mi Botón
    </button>
  );
}
```

### Con Vue
```vue
<template>
  <button class="btn btn-primary btn-md">
    Mi Botón
  </button>
</template>
```

## ✅ Checklist de Uso

- [ ] Incluir `buttons.css` en tu proyecto
- [ ] Usar clase `.btn` en todos los botones
- [ ] Elegir una variante de color
- [ ] Elegir un tamaño
- [ ] Personalizar colores si es necesario
- [ ] Probar estados (hover, disabled, loading)

## 🎯 Casos de Uso Comunes

| Situación | Recomendación |
|-----------|---------------|
| Acción principal | `btn-primary btn-lg` |
| Acción secundaria | `btn-outline-primary btn-md` |
| Cancelar/Cerrar | `btn-ghost-gray btn-md` |
| Botón de peligro | `btn-danger btn-md` |
| Botón de éxito | `btn-success btn-md` |
| Acción sutil | `btn-soft-primary btn-sm` |

## 🚀 Próximos Pasos

1. **Abre `index.html`** para ver la documentación visual
2. **Personaliza los colores** en `css/buttons.css`
3. **Crea tus ejemplos** en la carpeta `examples/`
4. **Integra en tu proyecto** copiando el archivo CSS

## 🤝 Contribuir

Este es tu design system. Siéntete libre de:
- Agregar nuevas variantes de color
- Crear nuevos tamaños
- Añadir animaciones personalizadas
- Compartir tus mejoras

## 📝 Licencia

Libre para uso personal y comercial.

---

**¿Preguntas o sugerencias?**
Creado con ❤️ usando Claude Code
