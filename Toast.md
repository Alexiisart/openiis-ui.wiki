# Toast

Notificación temporal que aparece en la esquina superior derecha con diferentes tipos de alerta.

## 📦 Instalación

```typescript
import { OpeniisToastComponent } from 'openiis-ui';

@Component({
  imports: [OpeniisToastComponent],
})
```

## ⚙️ Properties

| Property    | Tipo                | Default | Descripción             |
| ----------- | ------------------- | ------- | ----------------------- |
| `isVisible` | `boolean`           | `false` | Controla la visibilidad |
| `data`      | `ToastData \| null` | `null`  | Configuración del toast |

## 📡 Events

| Event    | Tipo   | Descripción       |
| -------- | ------ | ----------------- |
| `closed` | `void` | Emitido al cerrar |

## 🎨 Tipos de Toast

| Tipo      | Color   | Uso                  |
| --------- | ------- | -------------------- |
| `success` | Verde   | Operaciones exitosas |
| `warning` | Naranja | Avisos importantes   |
| `danger`  | Rojo    | Errores y fallos     |
| `info`    | Azul    | Información general  |

## 💡 Ejemplos Prácticos

### 1. Toast de Éxito

```html
<openiis-toast [isVisible]="showToast" [data]="toastData" (closed)="onToastClosed()"> </openiis-toast>

<button (click)="action()">Save Data</button>
```

```typescript
export class MyComponent {
  showToast = false;

  toastData: any = {
    message: "Datos guardados correctamente",
    type: "success",
    duration: 3000,
  };

  action() {
    this.showToast = true;
    console.log(this.toastData);
  }

  onToastClosed() {
    this.showToast = false;
    console.log("Toast closed");
  }
}
```

### 2. Toast de Error

```html
<openiis-toast [isVisible]="showErrorToast" [data]="errorToastData" (closed)="onErrorToastClosed()"> </openiis-toast>

<button (click)="handleError()">Test Error</button>
```

```typescript
export class MyComponent {
  showErrorToast = false;

  errorToastData: any = {
    message: "Error de conexión. Verifica tu internet.",
    type: "danger",
    duration: 5000,
  };

  handleError() {
    this.showErrorToast = true;
  }

  onErrorToastClosed() {
    this.showErrorToast = false;
  }
}
```

### 3. Toast de Información

```html
<openiis-toast [isVisible]="showInfoToast" [data]="infoToastData" (closed)="onInfoToastClosed()"> </openiis-toast>

<button (click)="showInfo()">Show Info</button>
```

```typescript
export class MyComponent {
  showInfoToast = false;

  infoToastData: any = {
    message: "Nueva funcionalidad disponible",
    type: "info",
    duration: 4000,
  };

  showInfo() {
    this.showInfoToast = true;
  }

  onInfoToastClosed() {
    this.showInfoToast = false;
  }
}
```

### 4. Servicio de Toast

```typescript
// toast.service.ts
@Injectable({ providedIn: "root" })
export class ToastService {
  private toastSubject = new BehaviorSubject(null);
  public toast$ = this.toastSubject.asObservable();

  showSuccess(message, duration = 3000) {
    this.toastSubject.next({ message, type: "success", duration });
  }

  showError(message, duration = 5000) {
    this.toastSubject.next({ message, type: "danger", duration });
  }

  showWarning(message, duration = 4000) {
    this.toastSubject.next({ message, type: "warning", duration });
  }

  showInfo(message, duration = 4000) {
    this.toastSubject.next({ message, type: "info", duration });
  }

  close() {
    this.toastSubject.next(null);
  }
}
```

```html
<openiis-toast [isVisible]="showToast" [data]="toastData" (closed)="onToastClosed()"> </openiis-toast>
```

```typescript
export class MyComponent {
  toastData: any = null;
  showToast = false;

  constructor(private toastService: ToastService) {}

  ngOnInit() {
    this.toastService.toast$.subscribe((toast) => {
      this.toastData = toast;
      this.showToast = !!toast;
    });
  }

  saveData() {
    this.dataService.save().subscribe({
      next: () => this.toastService.showSuccess("Guardado exitoso"),
      error: () => this.toastService.showError("Error al guardar"),
    });
  }

  onToastClosed() {
    this.showToast = false;
    this.toastService.close();
  }
}
```

## 🏗️ Interfaces

```typescript
interface ToastData {
  message: string; // Mensaje del toast
  type?: "success" | "warning" | "danger" | "info"; // Tipo (opcional)
  duration?: number; // Duración en ms (opcional)
}
```

## ⚡ Comportamiento

- **Auto-cierre**: Se cierra automáticamente según `duration` (default: 3000ms)
- **Posición**: Esquina superior derecha
- **Animación**: Slide in desde la derecha
- **Responsive**: Se adapta a móviles
- **Glass morphism**: Efecto translúcido con blur

## ✅ Características

- ✅ 4 tipos de toast (success, warning, danger, info)
- ✅ Auto-cierre configurable
- ✅ Animaciones suaves
- ✅ Efecto glass morphism
- ✅ Completamente responsive
- ✅ Soporte para preferencias de movimiento reducido
- ✅ Integración con temas Openiis UI
- ✅ Accesibilidad incluida

## 🚨 Solución de Problemas

| Problema                     | Solución                                                |
| ---------------------------- | ------------------------------------------------------- |
| Toast no se muestra          | Verifica `isVisible = true` y `data` no null            |
| No se cierra automáticamente | Verifica que `duration` sea número válido en ms         |
| Estilos no se aplican        | Asegúrate de que el tema Openiis UI esté configurado    |
| No aparece en móvil          | El toast se adapta automáticamente a pantallas pequeñas |

## 🐞 Reportar Problemas

Si encuentras algún problema en la lógica del componente, por favor
[🐞Reportalo](https://github.com/Alexiisart/openiis-ui/issues/new)
