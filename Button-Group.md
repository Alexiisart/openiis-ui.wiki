# Button Group

Grupo de botones para acciones relacionadas con selección única o múltiple y navegación por teclado.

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
<openiis-button-group [selectedIndex]="selectedButton" (selectionChange)="onSelectionChange($event)">
  <openiis-button text="Left" type="primary" (clickEvent)="onButtonClick(0)"> </openiis-button>
  <openiis-button text="Center" type="primary" (clickEvent)="onButtonClick(1)"> </openiis-button>
  <openiis-button text="Right" type="primary" (clickEvent)="onButtonClick(2)"> </openiis-button>
</openiis-button-group>
```

```typescript
export class MyComponent {
  selectedButton = 0;

  onSelectionChange(index: number) {
    console.log("Selected button:", index);
    this.selectedButton = index;
  }

  onButtonClick(index: number) {
    console.log("Button clicked:", index);
  }
}
```

### 2. Grupo con Selección Múltiple

```html
<openiis-button-group [multiple]="true" [selectedIndices]="selectedButtons" (selectionChange)="onMultipleSelectionChange($event)">
  <openiis-button text="Option 1" type="secondary" (clickEvent)="onOptionClick(0)"> </openiis-button>
  <openiis-button text="Option 2" type="secondary" (clickEvent)="onOptionClick(1)"> </openiis-button>
  <openiis-button text="Option 3" type="secondary" (clickEvent)="onOptionClick(2)"> </openiis-button>
</openiis-button-group>
```

```typescript
export class MyComponent {
  selectedButtons: number[] = [];

  onMultipleSelectionChange(indices: number[]) {
    console.log("Selected buttons:", indices);
    this.selectedButtons = indices;
  }

  onOptionClick(index: number) {
    console.log("Option clicked:", index);
  }
}
```

### 3. Grupo Vertical

```html
<openiis-button-group orientation="vertical" [selectedIndex]="selectedVertical" (selectionChange)="onVerticalSelectionChange($event)">
  <openiis-button text="Top" type="success" (clickEvent)="onVerticalClick(0)"> </openiis-button>
  <openiis-button text="Middle" type="success" (clickEvent)="onVerticalClick(1)"> </openiis-button>
  <openiis-button text="Bottom" type="success" (clickEvent)="onVerticalClick(2)"> </openiis-button>
</openiis-button-group>
```

```typescript
export class MyComponent {
  selectedVertical = 0;

  onVerticalSelectionChange(index: number) {
    console.log("Vertical selection:", index);
    this.selectedVertical = index;
  }

  onVerticalClick(index: number) {
    console.log("Vertical button clicked:", index);
  }
}
```

### 4. Grupo Separado

```html
<openiis-button-group [separated]="true" [selectedIndex]="selectedSeparated" (selectionChange)="onSeparatedSelectionChange($event)">
  <openiis-button text="Small" type="warning" size="sm" (clickEvent)="onSeparatedClick(0)"> </openiis-button>
  <openiis-button text="Medium" type="warning" size="md" (clickEvent)="onSeparatedClick(1)"> </openiis-button>
  <openiis-button text="Large" type="warning" size="lg" (clickEvent)="onSeparatedClick(2)"> </openiis-button>
</openiis-button-group>
```

```typescript
export class MyComponent {
  selectedSeparated = 1;

  onSeparatedSelectionChange(index: number) {
    console.log("Separated selection:", index);
    this.selectedSeparated = index;
  }

  onSeparatedClick(index: number) {
    console.log("Separated button clicked:", index);
  }
}
```

### 5. Grupo de Ancho Completo

```html
<openiis-button-group [fullWidth]="true" [selectedIndex]="selectedFullWidth" (selectionChange)="onFullWidthSelectionChange($event)">
  <openiis-button text="List" type="info" iconLeft="list" (clickEvent)="onFullWidthClick(0)"> </openiis-button>
  <openiis-button text="Grid" type="info" iconLeft="grid_view" (clickEvent)="onFullWidthClick(1)"> </openiis-button>
  <openiis-button text="Cards" type="info" iconLeft="view_module" (clickEvent)="onFullWidthClick(2)"> </openiis-button>
</openiis-button-group>
```

```typescript
export class MyComponent {
  selectedFullWidth = 0;

  onFullWidthSelectionChange(index: number) {
    console.log("Full width selection:", index);
    this.selectedFullWidth = index;
  }

  onFullWidthClick(index: number) {
    console.log("Full width button clicked:", index);
  }
}
```

### 6. Grupo Deshabilitado

```html
<openiis-button-group [disabled]="true" [selectedIndex]="selectedDisabled" (selectionChange)="onDisabledSelectionChange($event)">
  <openiis-button text="Disabled 1" type="danger" [disabled]="true" (clickEvent)="onDisabledClick(0)"> </openiis-button>
  <openiis-button text="Disabled 2" type="danger" [disabled]="true" (clickEvent)="onDisabledClick(1)"> </openiis-button>
  <openiis-button text="Disabled 3" type="danger" [disabled]="true" (clickEvent)="onDisabledClick(2)"> </openiis-button>
</openiis-button-group>
```

```typescript
export class MyComponent {
  selectedDisabled = -1;

  onDisabledSelectionChange(index: number) {
    console.log("Disabled selection:", index);
    this.selectedDisabled = index;
  }

  onDisabledClick(index: number) {
    console.log("Disabled button clicked:", index);
  }
}
```

### 7. Grupo con Diferentes Tipos

```html
<openiis-button-group type="primary" [selectedIndex]="selectedType" (selectionChange)="onTypeSelectionChange($event)">
  <openiis-button text="Primary 1" type="primary" (clickEvent)="onTypeClick(0)"> </openiis-button>
  <openiis-button text="Primary 2" type="primary" (clickEvent)="onTypeClick(1)"> </openiis-button>
  <openiis-button text="Primary 3" type="primary" (clickEvent)="onTypeClick(2)"> </openiis-button>
</openiis-button-group>
```

```typescript
export class MyComponent {
  selectedType = 0;

  onTypeSelectionChange(index: number) {
    console.log("Type selection:", index);
    this.selectedType = index;
  }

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

- **Selección única**: Solo un botón seleccionado a la vez
- **Selección múltiple**: Múltiples botones seleccionados
- **Navegación por teclado**: Flechas para navegar, Enter/Space para seleccionar
- **Orientación**: Horizontal o vertical
- **Estados**: Normal, hover, focus, selected, disabled
- **Accesibilidad**: Soporte completo para ARIA

## ✅ Características

- ✅ Selección única y múltiple
- ✅ Orientación horizontal y vertical
- ✅ 6 tipos visuales diferentes
- ✅ 5 tamaños configurables
- ✅ Navegación por teclado
- ✅ Ancho completo opcional
- ✅ Separación entre botones
- ✅ Estados disabled
- ✅ Completamente responsive
- ✅ Integración con temas Openiis UI
- ✅ Accesibilidad completa
- ✅ Eventos detallados

## 🚨 Solución de Problemas

| Problema                           | Solución                                                      |
| ---------------------------------- | ------------------------------------------------------------- |
| Botones no responden               | Verifica que el grupo no esté `disabled`                      |
| Selección no funciona              | Verifica `selectedIndex` o `selectedIndices`                  |
| Navegación por teclado no funciona | Verifica que los botones tengan focus                         |
| Estilos no se aplican              | Asegúrate de que el tema Openiis UI esté configurado          |
| Orientación incorrecta             | Verifica que `orientation` esté en ['horizontal', 'vertical'] |

## 🐞 Reportar Problemas

Si encuentras algún problema en la lógica del componente, por favor
[🐞Reportalo](https://github.com/Alexiisart/openiis-ui/issues/new)
