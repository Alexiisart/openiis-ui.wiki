# Toast

Notificaciones toast para mostrar mensajes temporales con diferentes tipos y posiciones.

## 📦 Instalación

```typescript
import { OpeniisToastComponent, OpeniisButtonComponent } from 'openiis-ui';

@Component({
  imports: [OpeniisToastComponent, OpeniisButtonComponent],
})
```

## ⚙️ Properties

| Property    | Tipo                | Default | Descripción             |
| ----------- | ------------------- | ------- | ----------------------- |
| `isVisible` | `boolean`           | `false` | Controla la visibilidad |
| `data`      | `ToastData \| null` | `null`  | Configuración del toast |

## 📡 Events

| Event    | Tipo   | Descripción                |
| -------- | ------ | -------------------------- |
| `closed` | `void` | Emitido al cerrar el toast |

## 🎨 Tipos de Toast

| Tipo      | Color   | Icono | Uso               |
| --------- | ------- | ----- | ----------------- |
| `success` | Verde   | ✓     | Operación exitosa |
| `error`   | Rojo    | ✗     | Error o problema  |
| `warning` | Naranja | ⚠    | Advertencia       |
| `info`    | Azul    | ℹ    | Información       |

## 📍 Posiciones

| Posición        | Ubicación                  |
| --------------- | -------------------------- |
| `top-right`     | Esquina superior derecha   |
| `top-left`      | Esquina superior izquierda |
| `bottom-right`  | Esquina inferior derecha   |
| `bottom-left`   | Esquina inferior izquierda |
| `top-center`    | Centro superior            |
| `bottom-center` | Centro inferior            |

## 💡 Ejemplos Prácticos

### 1. Toast de Éxito

```html
<openiis-toast [isVisible]="showSuccess" [data]="successData" (closed)="onToastClosed()"> </openiis-toast>

<openiis-button text="Show Success Toast" type="success" (clickEvent)="showSuccessToast()"> </openiis-button>
```

```typescript
export class MyComponent {
  showSuccess = false;

  successData: any = {
    type: "success",
    message: "Datos guardados correctamente",
    position: "top-right",
    duration: 3000,
  };

  showSuccessToast() {
    this.showSuccess = true;
  }

  onToastClosed() {
    this.showSuccess = false;
  }
}
```

### 2. Toast de Error

```html
<openiis-toast [isVisible]="showError" [data]="errorData" (closed)="onErrorClosed()"> </openiis-toast>

<openiis-button text="Show Error Toast" type="danger" (clickEvent)="showErrorToast()"> </openiis-button>
```

```typescript
export class MyComponent {
  showError = false;

  errorData: any = {
    type: "error",
    message: "Error de conexión",
    position: "top-center",
    duration: 5000,
  };

  showErrorToast() {
    this.showError = true;
  }

  onErrorClosed() {
    this.showError = false;
  }
}
```

### 3. Toast de Advertencia

```html
<openiis-toast [isVisible]="showWarning" [data]="warningData" (closed)="onWarningClosed()"> </openiis-toast>

<openiis-button text="Show Warning Toast" type="warning" (clickEvent)="showWarningToast()"> </openiis-button>
```

```typescript
export class MyComponent {
  showWarning = false;

  warningData: any = {
    type: "warning",
    message: "Sesión expirando pronto",
    position: "bottom-right",
    duration: 4000,
  };

  showWarningToast() {
    this.showWarning = true;
  }

  onWarningClosed() {
    this.showWarning = false;
  }
}
```

### 4. Toast de Información

```html
<openiis-toast [isVisible]="showInfo" [data]="infoData" (closed)="onInfoClosed()"> </openiis-toast>

<openiis-button text="Show Info Toast" type="primary" (clickEvent)="showInfoToast()"> </openiis-button>
```

```typescript
export class MyComponent {
  showInfo = false;

  infoData: any = {
    type: "info",
    message: "Nueva actualización disponible",
    position: "top-left",
    duration: 3000,
  };

  showInfoToast() {
    this.showInfo = true;
  }

  onInfoClosed() {
    this.showInfo = false;
  }
}
```

### 5. Servicio de Toast

```typescript
// toast.service.ts
@Injectable({ providedIn: "root" })
export class ToastService {
  private toastSubject = new BehaviorSubject(null);
  public toast$ = this.toastSubject.asObservable();

  showSuccess(message, position = "top-right", duration = 3000) {
    this.toastSubject.next({
      type: "success",
      message,
      position,
      duration,
    });
  }

  showError(message, position = "top-center", duration = 5000) {
    this.toastSubject.next({
      type: "error",
      message,
      position,
      duration,
    });
  }

  showWarning(message, position = "bottom-right", duration = 4000) {
    this.toastSubject.next({
      type: "warning",
      message,
      position,
      duration,
    });
  }

  showInfo(message, position = "top-left", duration = 3000) {
    this.toastSubject.next({
      type: "info",
      message,
      position,
      duration,
    });
  }

  close() {
    this.toastSubject.next(null);
  }
}
```

```html
<openiis-toast [isVisible]="showToast" [data]="toastData" (closed)="onToastClosed()"> </openiis-toast>

<openiis-button text="Success Toast" type="success" (clickEvent)="showSuccess()"> </openiis-button>

<openiis-button text="Error Toast" type="danger" (clickEvent)="showError()"> </openiis-button>

<openiis-button text="Warning Toast" type="warning" (clickEvent)="showWarning()"> </openiis-button>

<openiis-button text="Info Toast" type="primary" (clickEvent)="showInfo()"> </openiis-button>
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

  showSuccess() {
    this.toastService.showSuccess("Operación completada con éxito");
  }

  showError() {
    this.toastService.showError("Ha ocurrido un error");
  }

  showWarning() {
    this.toastService.showWarning("Sesión expirando pronto");
  }

  showInfo() {
    this.toastService.showInfo("Nueva funcionalidad disponible");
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
  type: "success" | "error" | "warning" | "info"; // Tipo de toast
  message: string; // Mensaje a mostrar
  position?: "top-right" | "top-left" | "bottom-right" | "bottom-left" | "top-center" | "bottom-center"; // Posición (opcional)
  duration?: number; // Duración en ms (opcional)
}
```

## ⚡ Comportamiento

- **Auto-cierre**: Se cierra automáticamente según duración
- **Cierre manual**: Clic en botón X
- **Posiciones**: 6 posiciones diferentes disponibles
- **Responsive**: Se adapta a diferentes tamaños de pantalla
- **Accesible**: Navegación por teclado incluida

## ✅ Características

- ✅ 4 tipos de toast (success, error, warning, info)
- ✅ 6 posiciones diferentes
- ✅ Duración configurable
- ✅ Auto-cierre y cierre manual
- ✅ Completamente responsive
- ✅ Integración con temas Openiis UI
- ✅ Accesibilidad incluida
- ✅ Servicio opcional para gestión centralizada

## 🚨 Solución de Problemas

| Problema              | Solución                                                            |
| --------------------- | ------------------------------------------------------------------- |
| Toast no se muestra   | Verifica `isVisible = true` y `data` no null                        |
| Tipo no se aplica     | Verifica que `type` esté en ['success', 'error', 'warning', 'info'] |
| Posición incorrecta   | Verifica que `position` esté en las 6 posiciones válidas            |
| Estilos no se aplican | Asegúrate de que el tema Openiis UI esté configurado                |
| No se auto-cierra     | Verifica que `duration` esté definido y sea mayor a 0               |

## 🐞 Reportar Problemas

Si encuentras algún problema en la lógica del componente, por favor
[🐞Reportalo](https://github.com/Alexiisart/openiis-ui/issues/new)
