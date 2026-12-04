# Cómo gestionar pedidos

Guía para personal con rol `ADMIN` en el panel `admin`. Requiere un JWT de administrador — a diferencia de Catalog, **todas** las pantallas de Orders exigen autenticación incluso para leer (no hay vista pública/anónima de pedidos).

## Listado de pedidos

**Orders** en el menú lateral (`/orders`). Filtros disponibles: **status** (desplegable con los 6 estados) y rango de fechas (**From**/**To**). Pulsa **Filter** para aplicar.

La tabla muestra número de pedido, cliente (como "User #N" — no el nombre, solo el ID de usuario), total, estado (con una etiqueta de color), estado de envío, y fecha de creación. **View →** abre el detalle.

## Detalle de un pedido

En `/orders/{id}` verás, en secciones separadas:

- **Items** — productos, SKU, cantidad, precio unitario, descuento y total de línea, más los totales del pedido (subtotal, impuestos, envío, descuento, gran total).
- **Billing address** / **Shipping address**.
- **Payment** — estado, método, ID de transacción, importe (o "No payment recorded.").
- **Shipment** — transportista, número de seguimiento, estado, entrega estimada (o "No shipment yet.").

## Cambiar el estado de un pedido

La sección **Status** solo muestra como opciones los estados a los que **realmente** se puede transicionar desde el estado actual — no un desplegable con los 6 estados siempre. El flujo válido es:

```
PENDING → CONFIRMED → SHIPPED → DELIVERED → REFUNDED
PENDING → CANCELLED
CONFIRMED → CANCELLED
```

Si el pedido ya está en `CANCELLED` o `REFUNDED` verás el mensaje *"This order is in a final state — no further transitions available."* — no hay forma de revertir desde ahí.

Elige el nuevo estado, añade una nota opcional, y pulsa **Update status**.

### "Reembolso" es un cambio de estado, no una devolución de dinero real

Importante: lo que en esta pantalla se etiqueta como pasar un pedido a `REFUNDED` (alcanzable desde `DELIVERED`) **es literalmente un cambio de estado en la base de datos**, no dispara ninguna devolución de dinero real ni libera inventario automáticamente. Es la misma limitación para "cancelar" desde aquí: no hay una operación de negocio de cancelación/reembolso completa conectada a esta acción, solo el flip de estado. Si necesitas que el reembolso tenga efecto real (devolver el dinero, reponer stock), hoy eso no ocurre solo por cambiar el estado desde `admin`.

## Registrar un envío

Si el pedido está en `CONFIRMED` o `SHIPPED` y todavía no tiene envío registrado, aparece la sección **Create shipment**: **Carrier**, **Tracking number**, **Estimated delivery** (opcional). Pulsa **Create shipment**.

## Limitaciones conocidas

- La lista de pedidos no filtra por cliente desde la UI (el backend sí acepta un parámetro `user_id`, pero no hay campo para introducirlo en esta pantalla).
- "Cancelar" y "reembolsar" desde `admin`, como se explica arriba, no son operaciones completas — solo cambian el estado.

## Siguiente paso

[[Admin Gestion de Promociones]] si el pedido tiene un cupón aplicado y necesitas revisar la promoción asociada.
