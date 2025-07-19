# Tabs

Componente de pestañas elegante y reutilizable con múltiples variantes, tamaños y soporte para iconos, badges y tooltips.

## 📦 Instalación

```typescript
import { OpeniisTabsComponent } from 'openiis-ui';

@Component({
  imports: [OpeniisTabsComponent],
})
```

## ⚙️ Properties

| Property    | Tipo          | Default  | Descripción                 |
| ----------- | ------------- | -------- | --------------------------- |
| `variant`   | `TabsVariant` | `'line'` | Variante visual de las tabs |
| `size`      | `TabsSize`    | `'md'`   | Tamaño de las tabs          |
| `tabs`      | `TabItem[]`   | `[]`     | Array de tabs a mostrar     |
| `activeTab` | `string`      | `''`     | ID de la tab activa         |

## 📡 Events

| Event       | Tipo     | Descripción                  |
| ----------- | -------- | ---------------------------- |
| `tabChange` | `string` | Emitido cuando cambia la tab |

## 📏 Tamaños

| Tamaño | Padding | Font-size | Uso               |
| ------ | ------- | --------- | ----------------- |
| `sm`   | 8px     | 12px      | Compacto          |
| `md`   | 12px    | 14px      | Mediano (default) |
| `lg`   | 16px    | 16px      | Grande            |

## 🎨 Variantes

| Variante  | Descripción              | Uso                   |
| --------- | ------------------------ | --------------------- |
| `line`    | Línea inferior (default) | Navegación general    |
| `pills`   | Píldoras redondeadas     | Categorías            |
| `cards`   | Tarjetas con bordes      | Secciones principales |
| `buttons` | Botones conectados       | Acciones relacionadas |

## 💡 Ejemplos Prácticos

### 1. Tabs Básicas

```html
<openiis-tabs [tabs]="basicTabs" [activeTab]="activeTab" (tabChange)="onTabChange($event)">
  <div slot="tab-content-general">
    <h3>Contenido General</h3>
    <p>Este es el contenido de la pestaña general.</p>
  </div>
  <div slot="tab-content-perfil">
    <h3>Perfil</h3>
    <p>Información del perfil del usuario.</p>
  </div>
  <div slot="tab-content-notificaciones">
    <h3>Notificaciones</h3>
    <p>Lista de notificaciones.</p>
  </div>
</openiis-tabs>
```

```typescript
export class MyComponent {
  activeTab = "general";
  basicTabs: any[] = [
    { id: "general", label: "General", active: true },
    { id: "perfil", label: "Perfil" },
    { id: "notificaciones", label: "Notificaciones" },
  ];

  onTabChange(tabId: any) {
    this.activeTab = tabId;
    console.log("Tab changed to:", tabId);
  }
}
```

### 2. Tabs con Iconos

```html
<openiis-tabs [tabs]="iconTabs" [activeTab]="activeIconTab" (tabChange)="onIconTabChange($event)">
  <div slot="tab-content-dashboard">
    <h3>Dashboard</h3>
    <p>Panel principal con métricas.</p>
  </div>
  <div slot="tab-content-analytics">
    <h3>Analytics</h3>
    <p>Análisis y reportes.</p>
  </div>
  <div slot="tab-content-reports">
    <h3>Reports</h3>
    <p>Reportes detallados.</p>
  </div>
</openiis-tabs>
```

```typescript
export class MyComponent {
  activeIconTab = "dashboard";
  iconTabs: any[] = [
    { id: "dashboard", label: "Dashboard", icon: "dashboard", active: true },
    { id: "analytics", label: "Analytics", icon: "analytics" },
    { id: "reports", label: "Reports", icon: "assessment" },
  ];

  onIconTabChange(tabId: any) {
    this.activeIconTab = tabId;
  }
}
```

### 3. Tabs con Badges

```html
<openiis-tabs [tabs]="badgeTabs" [activeTab]="activeBadgeTab" (tabChange)="onBadgeTabChange($event)">
  <div slot="tab-content-mensajes">
    <h3>Mensajes</h3>
    <p>Lista de mensajes recibidos.</p>
  </div>
  <div slot="tab-content-alertas">
    <h3>Alertas</h3>
    <p>Alertas del sistema.</p>
  </div>
  <div slot="tab-content-tareas">
    <h3>Tareas</h3>
    <p>Tareas pendientes.</p>
  </div>
</openiis-tabs>
```

```typescript
export class MyComponent {
  activeBadgeTab = "mensajes";
  badgeTabs: any[] = [
    { id: "mensajes", label: "Mensajes", badge: 5, active: true },
    { id: "alertas", label: "Alertas", badge: 2 },
    { id: "tareas", label: "Tareas", badge: 8 },
  ];

  onBadgeTabChange(tabId: any) {
    this.activeBadgeTab = tabId;
  }
}
```

### 4. Tabs con Diferentes Variantes

```html
<!-- Tabs Line (default) -->
<openiis-tabs variant="line" [tabs]="lineTabs" (tabChange)="onLineTabChange($event)">
  <div slot="tab-content-overview">
    <h3>Overview</h3>
    <p>Vista general del sistema.</p>
  </div>
  <div slot="tab-content-details">
    <h3>Details</h3>
    <p>Detalles específicos.</p>
  </div>
</openiis-tabs>

<!-- Tabs Pills -->
<openiis-tabs variant="pills" [tabs]="pillTabs" (tabChange)="onPillTabChange($event)">
  <div slot="tab-content-categoria1">
    <h3>Categoría 1</h3>
    <p>Contenido de la categoría 1.</p>
  </div>
  <div slot="tab-content-categoria2">
    <h3>Categoría 2</h3>
    <p>Contenido de la categoría 2.</p>
  </div>
</openiis-tabs>

<!-- Tabs Cards -->
<openiis-tabs variant="cards" [tabs]="cardTabs" (tabChange)="onCardTabChange($event)">
  <div slot="tab-content-seccion1">
    <h3>Sección 1</h3>
    <p>Contenido de la sección 1.</p>
  </div>
  <div slot="tab-content-seccion2">
    <h3>Sección 2</h3>
    <p>Contenido de la sección 2.</p>
  </div>
</openiis-tabs>

<!-- Tabs Buttons -->
<openiis-tabs variant="buttons" [tabs]="buttonTabs" (tabChange)="onButtonTabChange($event)">
  <div slot="tab-content-accion1">
    <h3>Acción 1</h3>
    <p>Resultado de la acción 1.</p>
  </div>
  <div slot="tab-content-accion2">
    <h3>Acción 2</h3>
    <p>Resultado de la acción 2.</p>
  </div>
</openiis-tabs>
```

```typescript
export class MyComponent {
  // Line tabs
  lineTabs: any[] = [
    { id: "overview", label: "Overview", active: true },
    { id: "details", label: "Details" },
  ];

  // Pill tabs
  pillTabs: any[] = [
    { id: "categoria1", label: "Categoría 1", active: true },
    { id: "categoria2", label: "Categoría 2" },
  ];

  // Card tabs
  cardTabs: any[] = [
    { id: "seccion1", label: "Sección 1", active: true },
    { id: "seccion2", label: "Sección 2" },
  ];

  // Button tabs
  buttonTabs: any[] = [
    { id: "accion1", label: "Acción 1", active: true },
    { id: "accion2", label: "Acción 2" },
  ];

  onLineTabChange(tabId: any) {
    console.log("Line tab changed:", tabId);
  }

  onPillTabChange(tabId: any) {
    console.log("Pill tab changed:", tabId);
  }

  onCardTabChange(tabId: any) {
    console.log("Card tab changed:", tabId);
  }

  onButtonTabChange(tabId: any) {
    console.log("Button tab changed:", tabId);
  }
}
```

### 5. Tabs con Diferentes Tamaños

```html
<openiis-tabs size="sm" [tabs]="smallTabs" (tabChange)="onSmallTabChange($event)">
  <div slot="tab-content-compact">
    <h3>Compact</h3>
    <p>Contenido compacto.</p>
  </div>
</openiis-tabs>

<openiis-tabs size="md" [tabs]="mediumTabs" (tabChange)="onMediumTabChange($event)">
  <div slot="tab-content-medium">
    <h3>Medium</h3>
    <p>Contenido mediano.</p>
  </div>
</openiis-tabs>

<openiis-tabs size="lg" [tabs]="largeTabs" (tabChange)="onLargeTabChange($event)">
  <div slot="tab-content-large">
    <h3>Large</h3>
    <p>Contenido grande.</p>
  </div>
</openiis-tabs>
```

```typescript
export class MyComponent {
  smallTabs: any[] = [{ id: "compact", label: "Compact", active: true }];

  mediumTabs: any[] = [{ id: "medium", label: "Medium", active: true }];

  largeTabs: any[] = [{ id: "large", label: "Large", active: true }];

  onSmallTabChange(tabId: any) {
    console.log("Small tab changed:", tabId);
  }

  onMediumTabChange(tabId: any) {
    console.log("Medium tab changed:", tabId);
  }

  onLargeTabChange(tabId: any) {
    console.log("Large tab changed:", tabId);
  }
}
```

### 6. Tabs con Tooltips

```html
<openiis-tabs [tabs]="tooltipTabs" (tabChange)="onTooltipTabChange($event)">
  <div slot="tab-content-edit">
    <h3>Editar</h3>
    <p>Modificar información.</p>
  </div>
  <div slot="tab-content-preview">
    <h3>Vista Previa</h3>
    <p>Ver antes de publicar.</p>
  </div>
  <div slot="tab-content-publish">
    <h3>Publicar</h3>
    <p>Hacer público el contenido.</p>
  </div>
</openiis-tabs>
```

```typescript
export class MyComponent {
  tooltipTabs: any[] = [
    {
      id: "edit",
      label: "Editar",
      tooltip: "Modificar la información del elemento",
      active: true,
    },
    {
      id: "preview",
      label: "Vista Previa",
      tooltip: "Ver cómo se verá antes de publicar",
    },
    {
      id: "publish",
      label: "Publicar",
      tooltip: "Hacer público el contenido",
    },
  ];

  onTooltipTabChange(tabId: any) {
    console.log("Tooltip tab changed:", tabId);
  }
}
```

### 7. Tabs con Estados Deshabilitados

```html
<openiis-tabs [tabs]="disabledTabs" (tabChange)="onDisabledTabChange($event)">
  <div slot="tab-content-active">
    <h3>Activo</h3>
    <p>Contenido activo disponible.</p>
  </div>
  <div slot="tab-content-pending">
    <h3>Pendiente</h3>
    <p>Contenido en proceso.</p>
  </div>
  <div slot="tab-content-disabled">
    <h3>Deshabilitado</h3>
    <p>Contenido no disponible.</p>
  </div>
</openiis-tabs>
```

```typescript
export class MyComponent {
  disabledTabs: any[] = [
    { id: "active", label: "Activo", active: true },
    { id: "pending", label: "Pendiente", disabled: true },
    { id: "disabled", label: "Deshabilitado", disabled: true },
  ];

  onDisabledTabChange(tabId: any) {
    console.log("Disabled tab changed:", tabId);
  }
}
```

### 8. Tabs Complejas con Todo

```html
<openiis-tabs variant="cards" size="lg" [tabs]="complexTabs" (tabChange)="onComplexTabChange($event)">
  <div slot="tab-content-dashboard">
    <h3>Dashboard</h3>
    <p>Panel principal con métricas y gráficos.</p>
  </div>
  <div slot="tab-content-users">
    <h3>Usuarios</h3>
    <p>Gestión de usuarios del sistema.</p>
  </div>
  <div slot="tab-content-settings">
    <h3>Configuración</h3>
    <p>Ajustes del sistema.</p>
  </div>
  <div slot="tab-content-reports">
    <h3>Reportes</h3>
    <p>Reportes y análisis.</p>
  </div>
</openiis-tabs>
```

```typescript
export class MyComponent {
  complexTabs: any[] = [
    {
      id: "dashboard",
      label: "Dashboard",
      icon: "dashboard",
      badge: 3,
      tooltip: "Panel principal del sistema",
      active: true,
    },
    {
      id: "users",
      label: "Usuarios",
      icon: "people",
      badge: 12,
      tooltip: "Gestionar usuarios",
    },
    {
      id: "settings",
      label: "Configuración",
      icon: "settings",
      tooltip: "Ajustes del sistema",
    },
    {
      id: "reports",
      label: "Reportes",
      icon: "assessment",
      badge: 5,
      tooltip: "Ver reportes y análisis",
    },
  ];

  onComplexTabChange(tabId: any) {
    console.log("Complex tab changed:", tabId);
  }
}
```

## 🏗️ Interfaces

```typescript
interface TabItem {
  id: string;
  label: string;
  active?: boolean;
  disabled?: boolean;
  icon?: string;
  badge?: string | number;
  tooltip?: string;
}

type TabsVariant = "line" | "pills" | "cards" | "buttons";
type TabsSize = "sm" | "md" | "lg";
```

## ⚡ Comportamiento

### Navegación

- **Clic**: Cambia a la tab seleccionada
- **Teclado**: Soporte para navegación por teclado
- **Accesibilidad**: ARIA roles y atributos completos

### Estados

- **Activo**: Tab seleccionada actualmente
- **Deshabilitado**: Tab no disponible
- **Hover**: Efectos visuales al pasar el mouse
- **Focus**: Indicador de foco para accesibilidad

### Contenido

- **Slots dinámicos**: Contenido se muestra/oculta automáticamente
- **Transiciones**: Animaciones suaves entre tabs
- **Responsive**: Se adapta a diferentes tamaños de pantalla

## ✅ Características

- ✅ 4 variantes visuales (line, pills, cards, buttons)
- ✅ 3 tamaños configurables (sm, md, lg)
- ✅ Iconos Material Icons
- ✅ Badges numéricos
- ✅ Tooltips informativos
- ✅ Estados disabled
- ✅ Navegación por teclado
- ✅ Accesibilidad completa
- ✅ Responsive design
- ✅ Scroll horizontal automático
- ✅ Contenido dinámico con slots

## 🎨 Estilos Automáticos

- **Variantes**: Cada variante tiene estilos únicos
- **Estados**: Hover, active, disabled, focus
- **Responsive**: Scroll horizontal en móviles
- **Animaciones**: Transiciones suaves
- **Accesibilidad**: Indicadores de foco y ARIA

## 🔧 Funcionalidades Especiales

### Slots de Contenido

```html
<!-- El contenido debe usar slots con el patrón: -->
<div slot="tab-content-{tabId}">
  <!-- Contenido de la tab -->
</div>
```

### Navegación por Teclado

```typescript
// Teclas soportadas:
// - Tab: Navegar entre tabs
// - Enter/Space: Seleccionar tab
// - Arrow keys: Navegar entre tabs
```

### Scroll Automático

```typescript
// En pantallas pequeñas, las tabs se pueden hacer scroll horizontal
// Implementado automáticamente
```

## 🚨 Solución de Problemas

| Problema                  | Solución                                          |
| ------------------------- | ------------------------------------------------- |
| Tabs no responden         | Verifica que no estén `disabled`                  |
| Contenido no se muestra   | Verifica que el slot tenga el formato correcto    |
| Estilos no se aplican     | Verifica que el tema Openiis UI esté configurado  |
| Scroll no funciona        | Verifica que el contenedor tenga ancho suficiente |
| Accesibilidad no funciona | Verifica que los roles ARIA estén presentes       |
| Iconos no aparecen        | Verifica que Material Icons esté importado        |
| Badges no se muestran     | Verifica que el valor de `badge` sea válido       |

## 🐞 Reportar Problemas

Si encuentras algún problema en la lógica del componente, por favor
[🐞Reportalo](https://github.com/Alexiisart/openiis-ui/issues/new)
