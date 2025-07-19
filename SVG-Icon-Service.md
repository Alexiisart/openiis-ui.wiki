# SVG Icon Directive

Directiva Angular para cargar y manipular iconos SVG de forma dinámica con múltiples opciones de personalización.

## 📦 Instalación

```typescript
import { SvgIconDirective, EasyIconDirective } from 'openiis-ui';

@Component({
  imports: [SvgIconDirective, EasyIconDirective],
})
```

## ⚙️ Properties

| Property         | Tipo               | Default | Descripción                    |
| ---------------- | ------------------ | ------- | ------------------------------ |
| `svgIcon`        | `string`           | `''`    | Ruta del archivo SVG           |
| `svgColor`       | `string`           | `''`    | Color del icono                |
| `svgBackground`  | `string`           | `''`    | Color de fondo                 |
| `svgWidth`       | `string \| number` | `''`    | Ancho del icono                |
| `svgHeight`      | `string \| number` | `''`    | Alto del icono                 |
| `svgSize`        | `string \| number` | `''`    | Tamaño uniforme (ancho y alto) |
| `svgStroke`      | `string`           | `''`    | Color del trazo                |
| `svgStrokeWidth` | `string \| number` | `''`    | Grosor del trazo               |
| `svgOpacity`     | `number`           | `1`     | Opacidad del icono             |
| `svgRotate`      | `number`           | `0`     | Rotación en grados             |
| `svgFlipH`       | `boolean`          | `false` | Voltear horizontalmente        |
| `svgFlipV`       | `boolean`          | `false` | Voltear verticalmente          |
| `svgClass`       | `string`           | `''`    | Clase CSS personalizada        |

## 🏗️ Interfaces

```typescript
interface SvgIconOptions {
  color?: string;
  backgroundColor?: string;
  width?: string | number;
  height?: string | number;
  className?: string;
  strokeColor?: string;
  strokeWidth?: string | number;
  opacity?: number;
  fontSize?: string | number;
  rotate?: number;
  flipHorizontal?: boolean;
  flipVertical?: boolean;
}

interface SvgIconResult {
  html: SafeHtml;
  element: HTMLElement;
  destroy: () => void;
}
```

## 💡 Ejemplos Prácticos

### 1. Icono Básico

```html
<div svgIcon="assets/icons/heart.svg"></div>
```

### 2. Icono con Color

```html
<div svgIcon="assets/icons/notification.svg" svgColor="#e67e22" svgSize="36px"></div>
```

### 3. Icono con Fondo y Opacidad

```html
<div svgIcon="assets/icons/arrow.svg" svgColor="#2ecc71" svgSize="32px" svgBackground="#ffffff" svgOpacity="0.9" svgRotate="90"></div>
```

### 4. Icono con Efectos Hover

```html
<div svgIcon="assets/icons/heart.svg" svgColor="#e74c3c" svgSize="28px" [svgHoverScale]="1.2" [svgHoverRotate]="15"></div>
```

### 5. Icono Volteado

```html
<div svgIcon="assets/icons/chevron.svg" svgColor="#3498db" svgSize="24px" [svgFlipH]="true" [svgFlipV]="false"></div>
```

### 6. Icono con Trazo

```html
<div svgIcon="assets/icons/outline.svg" svgColor="#34495e" svgSize="24px" svgStroke="#2c3e50" svgStrokeWidth="2"></div>
```

### 7. Icono Dinámico

```html
<div svgIcon="assets/icons/status.svg" [svgColor]="getStatusColor()" svgSize="24px" [svgRotate]="isLoading ? 360 : 0" [style.animation]="isLoading ? 'spin 1s linear infinite' : 'none'"></div>
```

```typescript
export class MyComponent {
  isLoading = false;

  getStatusColor(): string {
    return this.isLoading ? "#f39c12" : "#27ae60";
  }
}
```

### 8. Icono con Clase Personalizada

```html
<div svgIcon="assets/icons/custom-icon.svg" svgColor="#3498db" svgSize="24px" svgClass="my-custom-icon"></div>
```

### 9. Icono Responsivo

```html
<div svgIcon="assets/icons/responsive.svg" svgColor="#9b59b6" [svgSize]="getResponsiveSize()"></div>
```

```typescript
export class MyComponent {
  getResponsiveSize(): string {
    return window.innerWidth < 768 ? "16px" : "24px";
  }
}
```

### 10. Icono con Animación

```html
<div svgIcon="assets/icons/animated.svg" svgColor="#e74c3c" svgSize="32px" [svgRotate]="rotationAngle" class="pulse-animation"></div>
```

```typescript
export class MyComponent {
  rotationAngle = 0;

  ngOnInit() {
    setInterval(() => {
      this.rotationAngle += 10;
    }, 100);
  }
}
```

### 11. Icono con Tema Adaptativo

```html
<div svgIcon="assets/icons/theme-adaptive.svg" [svgColor]="getThemeIconColor()" svgSize="24px" class="theme-icon"></div>
```

```typescript
export class MyComponent {
  constructor(private themeService: ThemeService) {}

  getThemeIconColor(): string {
    return this.themeService.isDarkMode() ? "#ffffff" : "#000000";
  }
}
```

### 12. Icono con Error Handling

```html
<div svgIcon="assets/icons/custom-icon.svg" svgColor="#3498db" svgSize="24px" (error)="handleIconError($event)"></div>
```

```typescript
export class MyComponent {
  handleIconError(error: any): void {
    console.error("Error loading icon:", error);
    // Mostrar icono de fallback
  }
}
```

### 13. Icono con Preload

```html
<div svgIcon="assets/icons/preloaded.svg" svgColor="#27ae60" svgSize="24px"></div>
```

```typescript
export class MyComponent {
  constructor(private svgIconService: SvgIconService) {}

  ngOnInit() {
    // Pre-cargar iconos críticos
    this.svgIconService.preloadIcons(["assets/icons/heart.svg", "assets/icons/star.svg", "assets/icons/user.svg"]);
  }
}
```

### 14. Icono con Configuración Global

```html
<div svgIcon="assets/icons/global-styled.svg" svgSize="24px"></div>
```

```typescript
export class MyComponent {
  constructor(private svgIconService: SvgIconService) {}

  ngOnInit() {
    // Configurar estilos globales para todos los iconos
    this.svgIconService.setGlobalIconStyles({
      color: "#34495e",
      width: "24px",
      height: "24px",
    });
  }
}
```

### 15. Easy Icon Directive

```html
<!-- Formato: "path,color,width,height" -->
<div easyIcon="assets/icons/star.svg,#f39c12,24px,24px"></div>
<div easyIcon="assets/icons/heart.svg,#e74c3c,32px,32px"></div>
<div easyIcon="assets/icons/user.svg,#3498db,20px,20px"></div>
```

## 🔧 Uso del Servicio

### Carga de Iconos

```typescript
export class MyComponent {
  constructor(private svgIconService: SvgIconService) {}

  loadIcon() {
    this.svgIconService
      .icon("assets/icons/star.svg", {
        color: "#f39c12",
        width: "24px",
        height: "24px",
      })
      .subscribe((result) => {
        // result.element contiene el elemento SVG
        // result.destroy() para limpiar
      });
  }
}
```

### Iconos Inline

```typescript
export class MyComponent {
  @ViewChild("iconContainer") iconContainer!: ElementRef;

  constructor(private svgIconService: SvgIconService) {}

  loadInlineIcon() {
    this.svgIconService.inlineIcon(this.iconContainer.nativeElement, "assets/icons/check.svg", { color: "#27ae60", size: "24px" }).subscribe((destroyFn) => {
      // destroyFn() para limpiar cuando sea necesario
    });
  }
}
```

### Actualización de Colores

```typescript
export class MyComponent {
  updateIconColor() {
    this.svgIconService.updateIconColor("assets/icons/star.svg", {
      color: "#e74c3c",
    });
  }
}
```

### Pre-carga de Iconos

```typescript
export class MyComponent {
  constructor(private svgIconService: SvgIconService) {}

  preloadCriticalIcons() {
    const criticalIcons = ["assets/icons/heart.svg", "assets/icons/star.svg", "assets/icons/user.svg", "assets/icons/settings.svg"];

    this.svgIconService.preloadIcons(criticalIcons).subscribe((success) => {
      console.log("Iconos críticos cargados:", success);
    });
  }
}
```

### Configuración Global

```typescript
export class MyComponent {
  constructor(private svgIconService: SvgIconService) {}

  setGlobalStyles() {
    this.svgIconService.setGlobalIconStyles({
      color: "#34495e",
      width: "24px",
      height: "24px",
      opacity: 0.8,
    });
  }
}
```

### Limpieza de Cache

```typescript
export class MyComponent {
  constructor(private svgIconService: SvgIconService) {}

  clearCache() {
    this.svgIconService.clearCache();
  }
}
```

## ⚡ Comportamiento

### Estados

- **Cargando**: Durante la carga del SVG
- **Cargado**: Icono visible y funcional
- **Error**: Icono de error mostrado
- **Destruido**: Limpieza de recursos

### Optimizaciones

- **Cache**: Iconos cacheados automáticamente
- **Preload**: Carga anticipada de iconos críticos
- **Lazy Loading**: Carga bajo demanda
- **Memory Management**: Limpieza automática de recursos

### Responsive

- **Tamaños dinámicos**: Adaptación automática
- **Colores temáticos**: Cambio según tema
- **Animaciones**: Efectos suaves
- **Accesibilidad**: Soporte completo para lectores

## ✅ Características

- ✅ Carga dinámica de SVGs
- ✅ Personalización completa de colores
- ✅ Tamaños configurables
- ✅ Rotación y volteado
- ✅ Opacidad y efectos
- ✅ Cache automático
- ✅ Pre-carga de iconos
- ✅ Configuración global
- ✅ Manejo de errores
- ✅ Limpieza de memoria
- ✅ Responsive design
- ✅ Accesibilidad completa
- ✅ Easy Icon Directive
- ✅ Integración con servicios
- ✅ Animaciones CSS

## 🎨 Estilos Automáticos

- **Colores**: Integración con CSS variables
- **Tamaños**: Escalado proporcional
- **Efectos**: Transiciones suaves
- **Responsive**: Adaptación automática
- **Temas**: Soporte para modo oscuro/claro

## 🔧 Funcionalidades Especiales

### Cache Inteligente

```typescript
// Los iconos se cachean automáticamente
// No se vuelven a cargar si ya están en memoria
```

### Pre-carga

```typescript
// Cargar iconos críticos antes de usarlos
this.svgIconService.preloadIcons(["icon1.svg", "icon2.svg"]);
```

### Configuración Global

```typescript
// Aplicar estilos a todos los iconos
this.svgIconService.setGlobalIconStyles({ color: "#333" });
```

### Easy Icon

```typescript
// Sintaxis simplificada
<div easyIcon="path.svg,#color,24px,24px"></div>
```

## 🚨 Solución de Problemas

| Problema               | Solución                                                         |
| ---------------------- | ---------------------------------------------------------------- |
| Icono no aparece       | Verifica que la ruta del SVG sea correcta                        |
| Color no cambia        | Verifica que `svgColor` esté configurado                         |
| Tamaño incorrecto      | Verifica que `svgSize` o `svgWidth/svgHeight` estén configurados |
| Error de carga         | Verifica que el archivo SVG exista y sea válido                  |
| Memoria no se libera   | Llama a `destroy()` cuando sea necesario                         |
| Cache no funciona      | Verifica que el servicio esté inyectado correctamente            |
| Responsive no funciona | Verifica que los tamaños sean dinámicos                          |

## 🐞 Reportar Problemas

Si encuentras algún problema en la lógica del componente, por favor
[🐞Reportalo](https://github.com/Alexiisart/openiis-ui/issues/new)
