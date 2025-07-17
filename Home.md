# 📚 OpenIIS UI Library - Documentación Completa

[![Angular](https://img.shields.io/badge/Angular-19.2-DD0031?style=flat-square&logo=angular)](https://angular.io/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178C6?style=flat-square&logo=typescript)](https://www.typescriptlang.org/)
[![Standalone Components](https://img.shields.io/badge/Standalone-Components-FF6B35?style=flat-square)](https://angular.io/guide/standalone-components)
[![MIT License](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)](../LICENSE)

> **Una biblioteca completa de componentes Angular modernos y accesibles, construida con la última sintaxis de Angular 19+ y control flow blocks.**

## 🎯 Características Principales

- 🚀 **Angular 19.2** con la sintaxis más moderna
- 🔄 **Control Flow Blocks** (`@if`, `@for`, `@switch`)
- 🧩 **Standalone Components** - Sin módulos
- ♿ **Accesibilidad** completa (ARIA)
- 🎨 **Customizable** - CSS Variables y temas
- 📱 **Responsivo** por defecto
- 🔒 **TypeScript** estricto
- 🌐 **Internacionalización** (i18n)

---

## 📋 Índice de Documentación

### 🚀 Primeros Pasos

- [**Guía de Inicio Rápido**](https://github.com/Alexiisart/openiis-ui/wiki/Guia-Rapida) - Instalación, configuración y primeros pasos

### 🧩 Componentes por Categoría

#### 🚨 Alertas y Notificaciones

- [**Alert Modal**](https://github.com/Alexiisart/openiis-ui/wiki/Alert-Modal) - Modales de alerta y confirmación
- [**Toast**](./components/toast.md) - Notificaciones temporales
- [**Confirm Modal**](./components/confirm-modal.md) - Diálogos de confirmación
- [**Notifications**](./components/notifications.md) - Notificaciones

#### 🔘 Botones y Controles

- [**Button**](./components/button.md) - Botones con múltiples variantes y estados
- [**Button Group**](./components/button-group.md) - Agrupación de botones
- [**FAB**](./components/fab.md) - Floating Action Button
- [**Switch**](./components/switch.md) - Interruptores toggle
- [**Radios**](./components/radios.md) - Botones de radio
- [**Checkboxes**](./components/checkboxes.md) - Casillas de verificación

#### 📝 Formularios y Inputs

- [**Input**](./components/input.md) - Campos de texto con validación avanzada
- [**Date Input**](./components/date-input.md) - Selector de fechas
- [**Search Input**](./components/search-input.md) - Campo de búsqueda optimizado
- [**Checkbox**](./components/checkbox.md) - Casillas de verificación
- [**Radio Button**](./components/radio-button.md) - Botones de radio

#### 📋 Selección y Navegación

- [**Dropdown**](./components/dropdown.md) - Menús desplegables avanzados
- [**Tabs**](./components/tabs.md) - Pestañas de navegación
- [**Breadcrumb**](./components/breadcrumb.md) - Migas de pan
- [**Sidebar**](./components/sidebar.md) - Barra lateral de navegación

#### 📊 Visualización de Datos

- [**Table**](./components/table.md) - Tablas avanzadas con filtros, ordenamiento y paginación
- [**Card**](./components/card.md) - Tarjetas de contenido
- [**Progress Bar**](./components/progress-bar.md) - Barras de progreso
- [**Badge**](./components/badge.md) - Etiquetas y contadores

#### 👤 Elementos de Usuario

- [**Avatar**](./components/avatar.md) - Avatares de usuario
- [**Tooltip**](./components/tooltip.md) - Información contextual

#### 🔄 Estados y Retroalimentación

- [**Spinner**](./components/spinner.md) - Indicadores de carga
- [**Empty State**](./components/empty-state.md) - Estados vacíos
- [**States**](./components/states.md) - Estados

#### 🖼️ Multimedia y Archivos

- [**Uploader**](./components/uploader.md) - Carga de archivos drag & drop

#### 🔧 Modales y Overlay

- [**Modal**](./components/modal.md) - Modales reutilizables
- [**Tooltips**](./components/tooltips.md) - Información contextual

### ⚙️ Servicios y Utilidades

- [**Theme Service**](./services/theme-service.md) - Gestión de temas claro/oscuro
- [**Mode Service**](./services/mode-service.md) - Gestión de modos de aplicación
- [**Scroll Service**](./services/scroll-service.md) - Utilidades de scroll
- [**SVG Icon Service**](./services/svg-icon-service.md) - Gestión de iconos SVG
- [**Upload Service**](./services/upload-service.md) - Manejo de archivos

---

## 🔧 Instalación Rápida

```bash
# Instalar dependencias
npm install

# Iniciar servidor de desarrollo
npm start

# Construir para producción
npm run build
```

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
  --spacing-unit: 8px;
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

## 📖 Navegación de la Documentación

| Tipo               | Enlace                                 | Descripción                           |
| ------------------ | -------------------------------------- | ------------------------------------- |
| 🚀 **Inicio**      | [Guía de Inicio](./getting-started.md) | Configuración y primeros pasos        |
| 🧩 **Componentes** | [Ver todos](./components/)             | Documentación completa de componentes |
| ⚙️ **Servicios**   | [Ver todos](./services/)               | Utilidades y servicios disponibles    |
| 💡 **Ejemplos**    | [Ver ejemplos](./examples.md)          | Casos de uso reales                   |

---

## 🤝 Contribuir

Para contribuir ve a <a href="../README.md"><strong> Contribución</strong></a>

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo [LICENSE](../LICENSE.md) para más detalles.

---

<div align="center">
  <p><strong>🚀 ¡Comienza ahora con la <a href="../README.md">Guía de Inicio Rápido</a>!</strong></p>
</div>
