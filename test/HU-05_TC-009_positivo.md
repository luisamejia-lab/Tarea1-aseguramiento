# TC-009: Pedido exitoso con tarjeta de prueba

## Historia de usuario relacionada

**ID:** HU-05

## Tipo de caso

**Positivo (flujo normal)**

## Objetivo

Validar la confirmación de un pedido con tarjeta válida, incluida la generación del número de orden y el vaciado del carrito.

## Precondiciones

- El usuario tiene una sesión activa.
- El carrito contiene al menos un producto.
- El usuario se encuentra en Realizar pedido.

## Datos de prueba

| Campo | Valor |
|---|---|
| Método de pago | Tarjeta |
| Número de tarjeta | 1111 2222 3333 4444 |
| CVV | 123 |
| Hora de retiro | Una hora disponible |

## Pasos

1. Revisar el resumen del pedido.
2. Seleccionar una hora de retiro disponible.
3. Elegir Tarjeta.
4. Ingresar la tarjeta y el CVV de prueba.
5. Pulsar Confirmar y pagar.
6. Confirmar el total solicitado.
7. Esperar a que termine “Procesando pago simulado…”.
8. Verificar la confirmación, el carrito y Mis pedidos.

## Resultado esperado

- Durante el proceso el botón de pago queda deshabilitado.
- Se genera una orden con formato LPD-XXXXXXXX.
- Se muestran la hora de retiro y el total.
- El carrito queda vacío.
- La orden aparece en Mis pedidos.

## Resultado obtenido

Pendiente de ejecución.

## Estado

**Pendiente**

## Notas/Evidencias

Pendiente de completar tras la ejecución.

- Capturas:
- Logs:
- Observaciones:

