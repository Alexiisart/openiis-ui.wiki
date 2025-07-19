# Alert Modal

Modal de alerta para mostrar mensajes informativos con diferentes tipos de alerta.

## 📦 Instalación

```typescript
import { OpeniisAlertModalComponent, AlertData } from 'openiis-ui';

@Component({
  imports: [OpeniisAlertModalComponent],
})
```

## ⚙️ Properties

| Property    | Tipo                | Default | Descripción                |
| ----------- | ------------------- | ------- | -------------------------- |
| `isVisible` | `boolean`           | `false` | Controla la visibilidad    |
| `data`      | `AlertData \| null` | `null`  | Configuración de la alerta |

## 📡 Events

| Event    | Tipo   | Descripción       |
| -------- | ------ | ----------------- |
| `closed` | `void` | Emitido al cerrar |

## 🎨 Tipos de Alerta

| Tipo      | Título      | Color   | Uso                  |
| --------- | ----------- | ------- | -------------------- |
| `success` | Éxito       | Verde   | Operaciones exitosas |
| `warning` | Advertencia | Naranja | Avisos importantes   |
| `danger`  | Error       | Rojo    | Errores y fallos     |
| `info`    | Información | Azul    | Información general  |

## 💡 Ejemplos Prácticos

### 1. Alerta de Éxito

```typescript
export class MyComponent {
  showAlert = false;

  alertData: AlertData = {
    message: "Datos guardados correctamente",
    buttonText: "Entendido",
    type: "success",
  };

  saveData() {
    this.dataService.save().subscribe(() => {
      this.showAlert = true;
    });
  }

  onAlertClosed() {
    this.showAlert = false;
  }
}
```

```html
<openiis-alert-modal [isVisible]="showAlert" [data]="alertData" (closed)="onAlertClosed()"> </openiis-alert-modal>
```

### 2. Alerta de Error

```typescript
export class MyComponent {
  showAlert = false;

  alertData: AlertData = {
    message: "Error de conexión. Verifica tu internet.",
    buttonText: "Reintentar",
    type: "danger",
  };

  handleError() {
    this.showAlert = true;
  }
}
```

### 3. Servicio de Alertas

```typescript
// alert.service.ts
@Injectable({ providedIn: "root" })
export class AlertService {
  private alertSubject = new BehaviorSubject<AlertData | null>(null);
  public alert$ = this.alertSubject.asObservable();

  showSuccess(message: string, buttonText = "Entendido") {
    this.alertSubject.next({ message, buttonText, type: "success" });
  }

  showError(message: string, buttonText = "Reintentar") {
    this.alertSubject.next({ message, buttonText, type: "danger" });
  }

  showWarning(message: string, buttonText = "Entendido") {
    this.alertSubject.next({ message, buttonText, type: "warning" });
  }

  showInfo(message: string, buttonText = "Entendido") {
    this.alertSubject.next({ message, buttonText, type: "info" });
  }

  close() {
    this.alertSubject.next(null);
  }
}
```

```typescript
// Componente usando servicio
export class MyComponent {
  alertData: AlertData | null = null;
  showAlert = false;

  constructor(private alertService: AlertService) {}

  ngOnInit() {
    this.alertService.alert$.subscribe((alert) => {
      this.alertData = alert;
      this.showAlert = !!alert;
    });
  }

  saveData() {
    this.dataService.save().subscribe({
      next: () => this.alertService.showSuccess("Guardado exitoso"),
      error: () => this.alertService.showError("Error al guardar"),
    });
  }
}
```

## 🏗️ Interfaces

```typescript
interface AlertData {
  message: string; // Mensaje de la alerta
  buttonText: string; // Texto del botón
  type: "success" | "warning" | "danger" | "info"; // Tipo
}
```

## ⚡ Comportamiento

- **Cierre manual**: Clic overlay, botón X, botón Aceptar, Escape
- **Títulos automáticos**: Se generan según el tipo de alerta
- **Estilos diferenciados**: Cada tipo tiene su color y estilo

## ✅ Características

- ✅ 4 tipos de alerta (success, warning, danger, info)
- ✅ Cierre manual (overlay, botón X, botón Aceptar, escape)
- ✅ Títulos automáticos por tipo
- ✅ Estilos diferenciados por tipo
- ✅ Completamente responsive
- ✅ Integración con temas Openiis UI
- ✅ Soporte modo oscuro
- ✅ Accesibilidad incluida

## 🚨 Solución de Problemas

| Problema              | Solución                                             |
| --------------------- | ---------------------------------------------------- |
| Modal no se muestra   | Verifica `isVisible = true` y `data` no null         |
| Estilos no se aplican | Asegúrate de que el tema Openiis UI esté configurado |
| Botón no responde     | Verifica que `buttonText` esté definido en `data`    |
| Título no aparece     | El título se genera automáticamente según el tipo    |
