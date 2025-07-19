# 📚 OpenIIS UI Library - Documentación Completa

[![Angular](https://img.shields.io/badge/Angular-19.2-DD0031?style=flat-square&logo=angular)](https://angular.io/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=flat-square&logo=typescript)](https://www.typescriptlang.org/)
[![Standalone Components](https://img.shields.io/badge/Standalone-Components-FF6B35?style=flat-square)](https://angular.io/guide/standalone-components)
[![MIT License](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](../LICENSE)

> **Una biblioteca completa de componentes Angular modernos y accesibles, construida con la última sintaxis de Angular 19+ y control flow blocks.**


## 📦 Instalación

### Opción 1: Con ng-add (Recomendado)

```bash
ng add openiis-ui
```

El schematic te guiará para seleccionar un tema y configurará automáticamente tu proyecto.

### Opción 2: Instalación manual

```bash
npm install openiis-ui
```

## 🎨 Temas Disponibles

### 1. **Classic** (Por defecto)

Tema clásico y elegante con colores equilibrados.

### 2. **Neutral**

Tema minimalista con colores neutros y sobrios.

### 3. **Vivid**

Tema vibrante y colorido para interfaces más llamativas.

### 4. **Custom**

## 🎨 Temas Disponibles

### 1. **Classic** (Por defecto)

Tema clásico y elegante con colores equilibrados.

### 2. **Neutral**

Tema minimalista con colores neutros y sobrios.

### 3. **Vivid**

Tema vibrante y colorido para interfaces más llamativas.

### 4. **Custom**

¡Tema completamente personalizable! Puedes definir tus propios colores en la carpeta `styles` utilizando las siguientes variables:

- `--custom-primary-500`: Color principal
- `--custom-background`: Color de fondo
- `--custom-text-primary`: Color de texto principal

Estas variables permitirán que el sistema genere automáticamente una paleta completa de variaciones.


--

## 📋 Índice de Documentación

### 🧩 Componentes por Categoría

#### 🚨 Alertas y Notificaciones

- [**Alert Modal**](https://github.com/Alexiisart/openiis-ui/wiki/Alert-Modal) - Modales de alerta y confirmación
- [**Toast**](https://github.com/Alexiisart/openiis-ui/wiki/Toast) - Notificaciones temporales
- [**Confirm Modal**](https://github.com/Alexiisart/openiis-ui/wiki/Confirm-Modal) - Diálogos de confirmación
- [**Modal**](https://github.com/Alexiisart/openiis-ui/wiki/Modal) - Modales reutilizables

#### 🔘 Botones y Controles

- [**Button**](https://github.com/Alexiisart/openiis-ui/wiki/Button) - Botones con múltiples variantes y estados
- [**Button Group**](https://github.com/Alexiisart/openiis-ui/wiki/Button-Group) - Agrupación de botones
- [**FAB**](https://github.com/Alexiisart/openiis-ui/wiki/FAB) - Floating Action Button
- [**Switch**](https://github.com/Alexiisart/openiis-ui/wiki/Switch) - Interruptores toggle
- [**Radios**](https://github.com/Alexiisart/openiis-ui/wiki/Radios) - Botones de radio
- [**Checkboxes**](https://github.com/Alexiisart/openiis-ui/wiki/Checkboxes) - Casillas de verificación

#### 📝 Formularios y Inputs

- [**Input**](https://github.com/Alexiisart/openiis-ui/wiki/Input) - Campos de texto con validación avanzada
- [**Date Input**](https://github.com/Alexiisart/openiis-ui/wiki/Date-Input) - Selector de fechas
- [**Search Input**](https://github.com/Alexiisart/openiis-ui/wiki/Search-Input) - Campo de búsqueda optimizado

#### 📋 Selección y Navegación

- [**Dropdown**](https://github.com/Alexiisart/openiis-ui/wiki/Dropdown) - Menús desplegables avanzados
- [**Tabs**](https://github.com/Alexiisart/openiis-ui/wiki/Tabs) - Pestañas de navegación
- [**Breadcrumb**](https://github.com/Alexiisart/openiis-ui/wiki/Breadcrumb) - Migas de pan
- [**Sidebar**](https://github.com/Alexiisart/openiis-ui/wiki/Sidebar) - Barra lateral de navegación

#### 📊 Visualización de Datos

- [**Card**](https://github.com/Alexiisart/openiis-ui/wiki/Card) - Tarjetas de contenido
- [**Badge**](https://github.com/Alexiisart/openiis-ui/wiki/Badge) - Etiquetas y contadores

#### 👤 Elementos de Usuario

- [**Avatar**](https://github.com/Alexiisart/openiis-ui/wiki/Avatar) - Avatares de usuario
- [**Tooltip**](https://github.com/Alexiisart/openiis-ui/wiki/Tooltip) - Información contextual

#### 🔄 Estados y Retroalimentación

- [**Spinner**](https://github.com/Alexiisart/openiis-ui/wiki/Spinner) - Indicadores de carga
- [**States**](https://github.com/Alexiisart/openiis-ui/wiki/States) - Estados

#### 🖼️ Multimedia y Archivos

- [**Uploader**](https://github.com/Alexiisart/openiis-ui/wiki/Uploader) - Carga de archivos drag & drop

### ⚙️ Servicios y Utilidades

- [**Theme Service**](https://github.com/Alexiisart/openiis-ui/wiki/Theme-Service) - Gestión de temas claro/oscuro
- [**Dark Mode Service**](https://github.com/Alexiisart/openiis-ui/wiki/Mode-Service) - Gestión de modos de aplicación
- [**Scroll Service**](https://github.com/Alexiisart/openiis-ui/wiki/Scroll-Service) - Utilidades de scroll
- [**SVG Icon Service**](https://github.com/Alexiisart/openiis-ui/wiki/SVG-Icon-Service) - Gestión de iconos SVG
- [**Upload Service**](https://github.com/Alexiisart/openiis-ui/wiki/Upload-Service) - Manejo de archivos

---
## 🎯 Uso Básico

```typescript
// app.component.ts
import { Component } from "@angular/core";
import { OpeniisButtonComponent } from "./components/buttons";
import { OpeniisInputComponent } from "./components/input";

@Component({
  selector: "app-root",
  standalone: true,
  imports: [OpeniisButtonComponent, OpeniisInputComponent],
  template: `
    <div class="app-container">
      <openiis-input label="Nombre" placeholder="Ingresa tu nombre" [(value)]="userName" />

      <openiis-button text="Saludar" type="primary" (clickEvent)="greet()" />

      @if (greeting) {
      <p>{{ greeting }}</p>
      }
    </div>
  `,
})
export class AppComponent {
  userName = "";
  greeting = "";

  greet() {
    this.greeting = `¡Hola, ${this.userName}!`;
  }
}
```

## 🎨 Sistema de Temas

```css
/* Variables CSS personalizables */
:root {
  --primary-color: #3b82f6;
  --secondary-color: #64748b;
  --success-color: #10b981;
  --warning-color: #f59e0b;
  --danger-color: #ef4444;
  --border-radius: 8px;
  --space-1: 8px;
}
```

## 📱 Características Técnicas

### 🔄 Control Flow Moderno

```html
<!-- Sintaxis Angular 19+ -->
@if (isLoading) {
<openiis-spinner />
} @else if (hasData) { @for (item of items; track item.id) {
<openiis-card [data]="item" />
} } @else {
<openiis-empty-state title="Sin datos" message="No hay elementos para mostrar" />
}
```

### 🧩 Standalone Components

```typescript
// Todos los componentes son standalone
@Component({
  selector: 'openiis-button',
  standalone: true,
  imports: [CommonModule, OpeniisSpinnerComponent],
  // ...
})
```

### ♿ Accesibilidad

- **ARIA** completo en todos los componentes
- **Navegación por teclado** optimizada
- **Screen reader** friendly
- **Alto contraste** compatible

---

## 🤝 Contribuir

Para contribuir ve a <a href="https://github.com/Alexiisart/openiis-ui/wiki/Contributing"><strong> Contribución</strong></a>

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo [LICENSE](https://github.com/Alexiisart/openiis-ui/wiki/license) para más detalles.
