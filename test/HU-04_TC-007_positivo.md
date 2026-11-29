# TC-007: Agregar producto válido al carrito

## Historia de usuario relacionada

**ID:** HU-04

## Tipo de caso

**Positivo (flujo normal)**

## Objetivo

Validar que un usuario con sesión activa pueda agregar una cantidad permitida de un producto al carrito.

## Precondiciones

- El usuario tiene una sesión activa.
- El usuario se encuentra en Menú.
- El carrito está vacío.

## Datos de prueba

| Campo | Valor |
|---|---|
| Producto | Cualquier producto disponible |
| Cantidad | 2 |

## Pasos

1. Seleccionar un producto del Menú.
2. Establecer la cantidad en 2.
3. Pulsar Agregar.
4. Verificar el mensaje de confirmación.
5. Revisar el contador y abrir Carrito.

## Resultado esperado

- Se muestra “[producto] × 2 agregado ✔”.
- El contador del carrito aumenta en 2.
- El producto aparece con cantidad 2.
- Subtotal, IVA 15% y total se calculan correctamente.

## Resultado obtenido

Pendiente de ejecución.

## Estado

**Pendiente**

## Notas/Evidencias

Pendiente de completar tras la ejecución.

- Capturas:
- Logs:
- Observaciones:

