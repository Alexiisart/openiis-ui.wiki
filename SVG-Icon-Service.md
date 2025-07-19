# Svg Icon Service

Servicio para cargar y personalizar iconos SVG con estilos dinámicos.

## Características

- ✅ Carga automática de SVGs
- ✅ Cambio de colores, tamaños y estilos
- ✅ Soporte para iconos de Google Material Design
- ✅ Directivas fáciles de usar
- ✅ Caché inteligente

## Instalación

```typescript
import { SvgIconService } from 'openiis-ui';
import { SvgIconDirective, EasyIconDirective } from 'openiis-ui';

@Component({
  imports: [SvgIconDirective, EasyIconDirective],
  // ...
})
```

## Uso Básico

### Directiva Simple (svgIcon)

```html
<!-- Color y tamaño -->
<span svgIcon="assets/home.svg" svgColor="#3498db" svgWidth="24px"></span>

<!-- Con fondo -->
<span svgIcon="assets/star.svg" svgColor="#f1c40f" svgBackground="#ffffff" svgWidth="32px"></span>

<!-- Con opacidad -->
<span svgIcon="assets/user.svg" svgColor="#3498db" svgOpacity="0.8" svgWidth="28px"></span>
```

### Directiva Ultra-Simple (easyIcon)

```html
<!-- Formato: ruta, color, tamaño -->
<div easyIcon="assets/heart.svg, #e74c3c, 24px"></div>

<!-- Con fondo: ruta, color, tamaño, fondo -->
<div easyIcon="assets/star.svg, #f1c40f, 32px, #ffffff"></div>
```

## Propiedades Disponibles

### svgIcon (Directiva Principal)

| Propiedad       | Tipo             | Descripción          | Ejemplo             |
| --------------- | ---------------- | -------------------- | ------------------- |
| `svgIcon`       | string           | Ruta del archivo SVG | `"assets/home.svg"` |
| `svgColor`      | string           | Color del icono      | `"#3498db"`         |
| `svgWidth`      | string \| number | Tamaño del icono     | `"24px"` o `24`     |
| `svgBackground` | string           | Color de fondo       | `"#ffffff"`         |
| `svgOpacity`    | number           | Opacidad (0-1)       | `0.8`               |
| `svgRotate`     | number           | Rotación en grados   | `90`                |
| `svgFlipH`      | boolean          | Volteo horizontal    | `true`              |
| `svgFlipV`      | boolean          | Volteo vertical      | `true`              |
| `svgClass`      | string           | Clase CSS adicional  | `"my-icon"`         |

### easyIcon (Directiva Simple)

Formato: `"ruta, color, tamaño, fondo?, opacidad?, rotación?"`

```html
<!-- Básico -->
<div easyIcon="assets/heart.svg, #e74c3c, 24px"></div>

<!-- Con fondo -->
<div easyIcon="assets/star.svg, #f1c40f, 32px, #ffffff"></div>

<!-- Completo -->
<div easyIcon="assets/settings.svg, #34495e, 40px, #ecf0f1, 0.9, 45"></div>
```

## Uso Programático

```typescript
export class MyComponent {
  constructor(private svgService: SvgIconService) {}

  async loadIcon() {
    const iconElement = await this.svgService.icon("assets/star.svg", {
      color: "#f1c40f",
      width: "32px",
      height: "32px",
      backgroundColor: "#ffffff",
      opacity: 0.9,
    });

    // Agregar al DOM
    document.getElementById("container")?.appendChild(iconElement);
  }
}
```

## Opciones del Servicio

```typescript
interface SvgIconOptions {
  color?: string; // Color del icono
  backgroundColor?: string; // Color de fondo
  width?: string | number; // Ancho
  height?: string | number; // Alto
  strokeColor?: string; // Color del trazo
  strokeWidth?: string | number; // Grosor del trazo
  opacity?: number; // Opacidad (0-1)
  rotate?: number; // Rotación en grados
  flipHorizontal?: boolean; // Volteo horizontal
  flipVertical?: boolean; // Volteo vertical
  className?: string; // Clase CSS
}
```

## Ejemplos Prácticos

### Botón con Icono

```html
<button class="btn">
  <span svgIcon="assets/plus.svg" svgColor="#ffffff" svgWidth="16px"></span>
  Agregar
</button>
```

### Icono con Hover

```html
<div class="icon-wrapper">
  <span svgIcon="assets/heart.svg" svgColor="#e74c3c" svgWidth="24px"></span>
</div>

<style>
  .icon-wrapper:hover span {
    transform: scale(1.1);
    transition: transform 0.2s ease;
  }
</style>
```

### Lista de Iconos

```html
<div class="icon-list">
  <span *ngFor="let icon of icons" [svgIcon]="icon.path" [svgColor]="icon.color" svgWidth="20px"> </span>
</div>
```

## Notas Importantes

- ✅ Los iconos se cargan automáticamente desde la ruta especificada
- ✅ Soporte completo para iconos de Google Material Design
- ✅ Los estilos se aplican con prioridad sobre los estilos inline del SVG
- ✅ Caché automático para mejor rendimiento
- ✅ Manejo de errores integrado

## Solución de Problemas

**El color no se aplica**: Verifica que el SVG no tenga `fill` inline. El servicio los remueve automáticamente.

**El icono no aparece**: Verifica que la ruta del archivo SVG sea correcta.

**Los estilos no se aplican**: Asegúrate de importar las directivas en tu componente.
