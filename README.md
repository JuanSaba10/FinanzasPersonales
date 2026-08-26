# Mis Finanzas

App web (PWA) para registrar ingresos y egresos diarios desde el iPhone, con ahorro
automático y cálculo del **dinero real disponible** hasta el próximo cobro.

No necesita servidor, cuenta ni conexión: todo se guarda en el propio teléfono.

## Cómo instalarla en el iPhone

1. Publicar la carpeta en GitHub Pages: en GitHub → **Settings → Pages** →
   *Source: Deploy from a branch* → rama `claude/income-expense-tracker-sq7m2p`, carpeta `/ (root)` → **Save**.
   A los pocos minutos queda disponible en `https://juansaba10.github.io/FinanzasPersonales/`.
2. Abrir esa dirección en **Safari** (tiene que ser Safari, no Chrome).
3. Tocar el botón **Compartir** (el cuadrito con la flecha) → **Agregar a pantalla de inicio**.
4. Listo: queda como una app más, se abre a pantalla completa y funciona sin internet.

También se puede usar sin publicar nada, abriendo `index.html` directamente en cualquier navegador.

## Cómo se usa

**Primero, una sola vez, en Ajustes:**

| Campo | Qué poner |
|---|---|
| Dinero que tengo ahora | El efectivo/saldo del que partís hoy |
| Fecha de mi próximo pago | Ej. 30/09 — es la fecha hasta la que se estira la plata |
| Monto estimado del próximo pago | Opcional, para ver con cuánto arrancás el próximo ciclo |
| Porcentaje que quiero ahorrar | 10 % por defecto, se puede cambiar cuando quieras |
| Sobre qué se calcula el ahorro | Solo sobre el sueldo (por defecto), sobre todos los ingresos, o sobre el saldo inicial + ingresos |
| Símbolo de moneda | `$`, `€`, `S/`, lo que corresponda |

**Después, el día a día:**

- **＋ Ingreso** cada vez que entra plata.
- **－ Egreso** cada vez que gastás o retirás.
- **Fijos**: cargá alquiler, servicios, cuotas con su **fecha de vencimiento**. Mientras
  estén *pendientes* se descuentan del disponible; al tocar **Pagar** se registran solos
  como egreso. Los vencidos se marcan en rojo.
- **Editar y borrar**: tocá cualquier gasto fijo o movimiento del listado para modificar
  todos sus campos; el **✕** lo elimina, siempre pidiendo confirmación. Un gasto fijo ya
  pagado no se edita: primero hay que tocar *Deshacer*. En Inicio el listado es solo de
  lectura.
- Cuando cobrás, en Ajustes → **Cobré: cerrar ciclo**: suma el pago como ingreso,
  vuelve a dejar pendientes los gastos fijos, corre sus vencimientos un mes y mueve
  la fecha de cobro al mes siguiente.

## Cómo se calcula el disponible

```
saldo actual   = dinero inicial + ingresos − egresos
ahorro         = % de ahorro × ingresos de la categoría Sueldo
disponible     = saldo actual − ahorro − gastos fijos pendientes
por día        = disponible ÷ días que faltan para el próximo pago
```

El ahorro queda **apartado**: nunca aparece como plata para gastar.

Por defecto **solo el sueldo genera ahorro**: si registrás un ingreso de otra categoría
(Extra, Venta, Devolución…) queda entero disponible para gastar. En Ajustes se puede
cambiar para que el porcentaje se aplique sobre todos los ingresos, o incluso sobre el
saldo inicial más los ingresos.

Al cerrar el ciclo, el pago cobrado se registra como **Sueldo**, así que genera ahorro
igual que cualquier otro sueldo cargado a mano.

Cuando un gasto fijo se marca como pagado deja de contarse como pendiente y pasa a
ser un egreso real, por lo que el disponible no cambia: el dinero ya estaba reservado.

## Datos y respaldo

Los datos viven en el `localStorage` del navegador, es decir, solo en ese iPhone.
No se suben a ningún lado. En Ajustes → **Copiar datos** se copia un respaldo al
portapapeles (guardalo en Notas) y con **Restaurar** se vuelve a cargar.

Borrar el historial de Safari con "datos de sitios web" incluidos elimina la información,
igual que desinstalar la app de la pantalla de inicio.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | La app completa: interfaz, estilos y lógica |
| `manifest.webmanifest` | Metadatos para instalarla como app |
| `sw.js` | Service worker: permite abrirla sin conexión |
| `icon-*.png` | Íconos de la pantalla de inicio |
