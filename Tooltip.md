# Tooltip

Componente de tooltip elegante y reutilizable con múltiples posiciones, variantes de color y soporte completo para accesibilidad.

## 📦 Instalación

```typescript
import { OpeniisTooltipComponent } from 'openiis-ui';

@Component({
  imports: [OpeniisTooltipComponent],
})
```

## ⚙️ Properties

| Property   | Tipo              | Default     | Descripción                   |
| ---------- | ----------------- | ----------- | ----------------------------- |
| `text`     | `string`          | `''`        | Texto a mostrar en el tooltip |
| `position` | `TooltipPosition` | `'top'`     | Posición del tooltip          |
| `variant`  | `TooltipVariant`  | `'default'` | Variante de color del tooltip |
| `visible`  | `boolean`         | `false`     | Si el tooltip está visible    |

## 📡 Events

Este componente no emite eventos directamente, pero se integra con otros componentes para mostrar tooltips.

## 📍 Posiciones

| Posición | Descripción                   | Uso                   |
| -------- | ----------------------------- | --------------------- |
| `top`    | Arriba del elemento (default) | Información general   |
| `bottom` | Debajo del elemento           | Explicaciones largas  |
| `left`   | A la izquierda del elemento   | Menús laterales       |
| `right`  | A la derecha del elemento     | Información adicional |

## 🎨 Variantes

| Variante  | Descripción            | Uso                    |
| --------- | ---------------------- | ---------------------- |
| `default` | Color oscuro (default) | Información general    |
| `danger`  | Color rojo             | Advertencias y errores |



## 💡 Ejemplos Prácticos

### 1. Tooltip Básico

```html
<button class="btn btn-primary" [title]="'Información adicional'">Botón con Tooltip</button>
```

```typescript
export class MyComponent {
  // Tooltip básico usando el atributo title nativo
}
```

### 2. Tooltip con Posición Personalizada

```html
<div class="tooltip-container">
  <button class="btn btn-secondary" [attr.data-tooltip]="'Información importante'" [attr.data-tooltip-position]="'bottom'">Botón con Tooltip Abajo</button>
</div>
```

```typescript
export class MyComponent {
  // Tooltip con posición personalizada
}
```

### 3. Tooltip con Variante de Color

```html
<div class="tooltip-container">
  <button class="btn btn-danger" [attr.data-tooltip]="'Esta acción no se puede deshacer'" [attr.data-tooltip-variant]="'danger'" [attr.data-tooltip-position]="'top'">Eliminar</button>
</div>
```

```typescript
export class MyComponent {
  // Tooltip con variante danger para advertencias
}
```

### 4. Tooltip en Diferentes Posiciones

```html
<div class="tooltip-examples">
  <!-- Tooltip arriba -->
  <button class="btn btn-primary" [attr.data-tooltip]="'Información arriba'" [attr.data-tooltip-position]="'top'">Arriba</button>

  <!-- Tooltip abajo -->
  <button class="btn btn-secondary" [attr.data-tooltip]="'Información abajo'" [attr.data-tooltip-position]="'bottom'">Abajo</button>

  <!-- Tooltip izquierda -->
  <button class="btn btn-info" [attr.data-tooltip]="'Información izquierda'" [attr.data-tooltip-position]="'left'">Izquierda</button>

  <!-- Tooltip derecha -->
  <button class="btn btn-warning" [attr.data-tooltip]="'Información derecha'" [attr.data-tooltip-position]="'right'">Derecha</button>
</div>
```

```typescript
export class MyComponent {
  // Tooltips en diferentes posiciones
}
```

### 5. Tooltip con Contenido Dinámico

```html
<div class="tooltip-container">
  <button class="btn btn-primary" [attr.data-tooltip]="getTooltipText()" [attr.data-tooltip-position]="tooltipPosition">Botón Dinámico</button>
</div>
```

```typescript
export class MyComponent {
  tooltipPosition: "top" | "bottom" | "left" | "right" = "top";

  getTooltipText(): string {
    return `Información actualizada: ${new Date().toLocaleTimeString()}`;
  }
}
```

### 6. Tooltip con Estados Condicionales

```html
<div class="tooltip-container">
  <button class="btn" [class]="buttonClass" [attr.data-tooltip]="getTooltipMessage()" [attr.data-tooltip-variant]="getTooltipVariant()">{{ buttonText }}</button>
</div>
```

```typescript
export class MyComponent {
  isEnabled = true;

  get buttonClass(): string {
    return this.isEnabled ? "btn-success" : "btn-danger";
  }

  get buttonText(): string {
    return this.isEnabled ? "Activar" : "Desactivar";
  }

  getTooltipMessage(): string {
    return this.isEnabled ? "Haz clic para activar la función" : "Haz clic para desactivar la función";
  }

  getTooltipVariant(): "default" | "danger" {
    return this.isEnabled ? "default" : "danger";
  }
}
```

### 7. Tooltip en Formularios

```html
<form class="form">
  <div class="form-group">
    <label for="email">
      Email
      <span class="tooltip-icon" [attr.data-tooltip]="'Ingresa tu dirección de correo electrónico'" [attr.data-tooltip-position]="'right'"> ℹ️ </span>
    </label>
    <input type="email" id="email" class="form-control" [attr.data-tooltip]="'Formato: usuario@dominio.com'" [attr.data-tooltip-position]="'bottom'" />
  </div>
</form>
```

```typescript
export class MyComponent {
  // Tooltips en formularios para ayuda contextual
}
```

### 8. Tooltip en Iconos

```html
<div class="icon-tooltips">
  <span class="material-icons-outlined" [attr.data-tooltip]="'Guardar cambios'" [attr.data-tooltip-position]="'top'"> save </span>

  <span class="material-icons-outlined" [attr.data-tooltip]="'Eliminar elemento'" [attr.data-tooltip-variant]="'danger'" [attr.data-tooltip-position]="'top'"> delete </span>

  <span class="material-icons-outlined" [attr.data-tooltip]="'Más opciones'" [attr.data-tooltip-position]="'bottom'"> more_vert </span>
</div>
```

```typescript
export class MyComponent {
  // Tooltips en iconos para acciones
}
```

### 9. Tooltip con Información Compleja

```html
<div class="tooltip-container">
  <button class="btn btn-info" [attr.data-tooltip]="getComplexTooltip()" [attr.data-tooltip-position]="'top'">Información Detallada</button>
</div>
```

```typescript
export class MyComponent {
  getComplexTooltip(): string {
    return `Usuario: ${this.user.name}
Estado: ${this.user.status}
Último acceso: ${this.user.lastLogin}
Rol: ${this.user.role}`;
  }
}
```

### 10. Tooltip Responsive

```html
<div class="tooltip-container">
  <button class="btn btn-primary" [attr.data-tooltip]="'Información importante'" [attr.data-tooltip-position]="getResponsivePosition()">Botón Responsive</button>
</div>
```

```typescript
export class MyComponent {
  getResponsivePosition(): "top" | "bottom" | "left" | "right" {
    // Cambia posición según el tamaño de pantalla
    if (window.innerWidth < 768) {
      return "bottom"; // En móviles, mostrar abajo
    }
    return "top"; // En desktop, mostrar arriba
  }
}
```
## 🏗️ Interfaces

```typescript
type TooltipPosition = "top" | "bottom" | "left" | "right";
type TooltipVariant = "default" | "danger";
```

## ⚡ Comportamiento

### Estados

- **Oculto**: Estado por defecto (invisible)
- **Visible**: Cuando se activa el hover/focus
- **Transición**: Animación suave de entrada/salida

### Interacciones

- **Hover**: Se muestra al pasar el mouse
- **Focus**: Se muestra al recibir foco (accesibilidad)
- **Auto-posicionamiento**: Se ajusta según el espacio disponible

### Responsive

- **Móvil**: Tamaños reducidos automáticamente
- **Desktop**: Tamaños completos
- **Accesibilidad**: Soporte completo para lectores

## ✅ Características

- ✅ 4 posiciones configurables (top, bottom, left, right)
- ✅ 2 variantes de color (default, danger)
- ✅ Posicionamiento automático
- ✅ Animaciones suaves
- ✅ Responsive design
- ✅ Accesibilidad completa
- ✅ Soporte para lectores de pantalla
- ✅ ARIA roles y labels
- ✅ Transiciones CSS optimizadas
- ✅ Z-index automático
- ✅ Pointer events deshabilitados
- ✅ Contenido dinámico

## 🎨 Estilos Automáticos

- **Posiciones**: Cada posición tiene estilos únicos
- **Variantes**: Colores y sombras específicas
- **Responsive**: Se adapta automáticamente en móviles
- **Animaciones**: Transiciones suaves
- **Accesibilidad**: Indicadores de foco y ARIA

## 🔧 Funcionalidades Especiales

### Posicionamiento Inteligente

```typescript
// Se ajusta automáticamente según el espacio disponible
position = "top"; // Intenta arriba, si no hay espacio va abajo
```

### Variantes de Color

```typescript
// Diferentes colores según el contexto
variant = "default"; // Negro para información general
variant = "danger"; // Rojo para advertencias
```

### Contenido Dinámico

```typescript
// Tooltip con contenido que cambia
[attr.data - tooltip] = "getDynamicContent()";
```

### Responsive Design

```typescript
// Posición que cambia según el dispositivo
[attr.data - tooltip - position] = "getResponsivePosition()";
```

## 🚨 Solución de Problemas

| Problema                  | Solución                                              |
| ------------------------- | ----------------------------------------------------- |
| Tooltip no aparece        | Verifica que el elemento tenga `data-tooltip`         |
| Posición incorrecta       | Verifica que `data-tooltip-position` esté configurado |
| Color no cambia           | Verifica que `data-tooltip-variant` esté configurado  |
| Responsive no funciona    | Verifica que el CSS responsive esté cargado           |
| Accesibilidad no funciona | Verifica que el elemento tenga focus/hover            |
| Z-index conflictos        | Verifica que no haya elementos con z-index mayor      |

## 🐞 Reportar Problemas

Si encuentras algún problema en la lógica del componente, por favor
[🐞Reportalo](https://github.com/Alexiisart/openiis-ui/issues/new)
