# Button Group

Contenedor para agrupar botones relacionados visualmente con estilos CSS aplicados automáticamente.

## 📦 Instalación

```typescript
import { OpeniisButtonGroupComponent, OpeniisButtonComponent } from 'openiis-ui';

@Component({
  imports: [OpeniisButtonGroupComponent, OpeniisButtonComponent],
})
```

## ⚙️ Properties

| Property          | Tipo                     | Default        | Descripción                      |
| ----------------- | ------------------------ | -------------- | -------------------------------- |
| `size`            | `ButtonGroupSize`        | `'md'`         | Tamaño de los botones            |
| `orientation`     | `ButtonGroupOrientation` | `'horizontal'` | Orientación del grupo            |
| `type`            | `ButtonGroupType`        | `'default'`    | Tipo visual del grupo            |
| `multiple`        | `boolean`                | `false`        | Permitir selección múltiple      |
| `fullWidth`       | `boolean`                | `false`        | Ancho completo                   |
| `separated`       | `boolean`                | `false`        | Separar botones con espacio      |
| `disabled`        | `boolean`                | `false`        | Deshabilitar todo el grupo       |
| `selectedIndex`   | `number`                 | `-1`           | Índice del botón seleccionado    |
| `selectedIndices` | `number[]`               | `[]`           | Índices de botones seleccionados |
| `role`            | `string`                 | `'group'`      | Rol ARIA para accesibilidad      |
| `ariaLabel`       | `string`                 | `''`           | Etiqueta ARIA                    |
| `ariaDescribedBy` | `string`                 | `''`           | Referencia ARIA describedby      |
| `extraClasses`    | `string`                 | `''`           | Clases CSS adicionales           |

## 📡 Events

| Event             | Tipo                                                            | Descripción                        |
| ----------------- | --------------------------------------------------------------- | ---------------------------------- |
| `buttonClick`     | `{index: number, button: HTMLButtonElement, selected: boolean}` | Emitido al hacer clic en un botón  |
| `selectionChange` | `number \| number[]`                                            | Emitido cuando cambia la selección |

## 🎨 Tipos de Grupo

| Tipo      | Color   | Uso                  |
| --------- | ------- | -------------------- |
| `default` | Gris    | Grupo estándar       |
| `primary` | Azul    | Grupo principal      |
| `success` | Verde   | Grupo de éxito       |
| `warning` | Naranja | Grupo de advertencia |
| `danger`  | Rojo    | Grupo de peligro     |
| `subtle`  | Sutil   | Grupo sutil          |

## 📏 Tamaños

| Tamaño | Altura | Uso               |
| ------ | ------ | ----------------- |
| `xs`   | 24px   | Muy pequeño       |
| `sm`   | 32px   | Pequeño           |
| `md`   | 40px   | Mediano (default) |
| `lg`   | 48px   | Grande            |
| `xl`   | 56px   | Muy grande        |

## 💡 Ejemplos Prácticos

### 1. Grupo Básico

```html
<openiis-button-group>
  <openiis-button text="Left" type="primary" (clickEvent)="onButtonClick(0)"> </openiis-button>
  <openiis-button text="Center" type="primary" (clickEvent)="onButtonClick(1)"> </openiis-button>
  <openiis-button text="Right" type="primary" (clickEvent)="onButtonClick(2)"> </openiis-button>
</openiis-button-group>
```

```typescript
export class MyComponent {
  onButtonClick(index: number) {
    console.log("Button clicked:", index);
  }
}
```

### 2. Grupo con Diferentes Tamaños

```html
<openiis-button-group size="sm">
  <openiis-button text="Small" type="secondary" size="sm" (clickEvent)="onSmallClick(0)"> </openiis-button>
  <openiis-button text="Small" type="secondary" size="sm" (clickEvent)="onSmallClick(1)"> </openiis-button>
</openiis-button-group>

<openiis-button-group size="lg">
  <openiis-button text="Large" type="success" size="lg" (clickEvent)="onLargeClick(0)"> </openiis-button>
  <openiis-button text="Large" type="success" size="lg" (clickEvent)="onLargeClick(1)"> </openiis-button>
</openiis-button-group>
```

```typescript
export class MyComponent {
  onSmallClick(index: number) {
    console.log("Small button clicked:", index);
  }

  onLargeClick(index: number) {
    console.log("Large button clicked:", index);
  }
}
```

### 3. Grupo Vertical

```html
<openiis-button-group orientation="vertical" type="primary">
  <openiis-button text="Top" type="primary" (clickEvent)="onVerticalClick(0)"> </openiis-button>
  <openiis-button text="Middle" type="primary" (clickEvent)="onVerticalClick(1)"> </openiis-button>
  <openiis-button text="Bottom" type="primary" (clickEvent)="onVerticalClick(2)"> </openiis-button>
</openiis-button-group>
```

```typescript
export class MyComponent {
  onVerticalClick(index: number) {
    console.log("Vertical button clicked:", index);
  }
}
```

### 4. Grupo Separado

```html
<openiis-button-group [separated]="true" type="warning">
  <openiis-button text="Option 1" type="warning" (clickEvent)="onSeparatedClick(0)"> </openiis-button>
  <openiis-button text="Option 2" type="warning" (clickEvent)="onSeparatedClick(1)"> </openiis-button>
  <openiis-button text="Option 3" type="warning" (clickEvent)="onSeparatedClick(2)"> </openiis-button>
</openiis-button-group>
```

```typescript
export class MyComponent {
  onSeparatedClick(index: number) {
    console.log("Separated button clicked:", index);
  }
}
```

### 5. Grupo de Ancho Completo

```html
<openiis-button-group [fullWidth]="true" type="info">
  <openiis-button text="List" type="info" iconLeft="list" [fullWidth]="true" (clickEvent)="onFullWidthClick(0)"> </openiis-button>
  <openiis-button text="Grid" type="info" iconLeft="grid_view" [fullWidth]="true" (clickEvent)="onFullWidthClick(1)"> </openiis-button>
  <openiis-button text="Cards" type="info" iconLeft="view_module" [fullWidth]="true" (clickEvent)="onFullWidthClick(2)"> </openiis-button>
</openiis-button-group>
```

```typescript
export class MyComponent {
  onFullWidthClick(index: number) {
    console.log("Full width button clicked:", index);
  }
}
```

### 6. Grupo Deshabilitado

```html
<openiis-button-group [disabled]="true" type="danger">
  <openiis-button text="Disabled 1" type="danger" [disabled]="true" (clickEvent)="onDisabledClick(0)"> </openiis-button>
  <openiis-button text="Disabled 2" type="danger" [disabled]="true" (clickEvent)="onDisabledClick(1)"> </openiis-button>
  <openiis-button text="Disabled 3" type="danger" [disabled]="true" (clickEvent)="onDisabledClick(2)"> </openiis-button>
</openiis-button-group>
```

```typescript
export class MyComponent {
  onDisabledClick(index: number) {
    console.log("Disabled button clicked:", index);
  }
}
```

### 7. Grupo con Diferentes Tipos

```html
<openiis-button-group type="primary">
  <openiis-button text="Primary 1" type="primary" (clickEvent)="onTypeClick(0)"> </openiis-button>
  <openiis-button text="Primary 2" type="primary" (clickEvent)="onTypeClick(1)"> </openiis-button>
  <openiis-button text="Primary 3" type="primary" (clickEvent)="onTypeClick(2)"> </openiis-button>
</openiis-button-group>
```

```typescript
export class MyComponent {
  onTypeClick(index: number) {
    console.log("Type button clicked:", index);
  }
}
```

## 🏗️ Interfaces

```typescript
type ButtonGroupSize = "xs" | "sm" | "md" | "lg" | "xl";
type ButtonGroupOrientation = "horizontal" | "vertical";
type ButtonGroupType = "default" | "primary" | "success" | "warning" | "danger" | "subtle";
```

## ⚡ Comportamiento

- **Contenedor CSS**: Solo aplica clases CSS al contenedor
- **Sin lógica automática**: No maneja automáticamente la selección
- **Orientación**: Horizontal o vertical
- **Estados**: Normal, disabled
- **Accesibilidad**: Atributos ARIA básicos

## ✅ Características

- ✅ Contenedor visual para botones
- ✅ Orientación horizontal y vertical
- ✅ 6 tipos visuales diferentes
- ✅ 5 tamaños configurables
- ✅ Ancho completo opcional
- ✅ Separación entre botones
- ✅ Estados disabled
- ✅ Completamente responsive
- ✅ Integración con temas Openiis UI
- ✅ Atributos ARIA básicos

## ⚠️ Notas Importantes

- **No maneja selección automática**: La lógica de selección debe implementarse manualmente
- **Solo contenedor visual**: Aplica estilos CSS pero no interacción
- **Botones independientes**: Cada botón maneja sus propios eventos
- **Sin eventos automáticos**: Los eventos deben manejarse en cada botón individual

## 🚨 Solución de Problemas

| Problema               | Solución                                                              |
| ---------------------- | --------------------------------------------------------------------- |
| Botones no responden   | Verifica que los botones individuales tengan sus eventos configurados |
| Estilos no se aplican  | Asegúrate de que el tema Openiis UI esté configurado                  |
| Orientación incorrecta | Verifica que `orientation` esté en ['horizontal', 'vertical']         |
| Selección no funciona  | Implementa la lógica de selección manualmente en cada botón           |

## 🐞 Reportar Problemas

Si encuentras algún problema en la lógica del componente, por favor
[🐞Reportalo](https://github.com/Alexiisart/openiis-ui/issues/new)
