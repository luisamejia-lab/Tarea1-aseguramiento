# TC-010: Rechazo de tarjeta inválida

## Historia de usuario relacionada

**ID:** HU-05

## Tipo de caso

**Negativo (flujo alterno)**

## Objetivo

Validar que el sistema no procese un pedido cuando la tarjeta o el CVV no cumplen la longitud requerida.

## Precondiciones

- El usuario tiene una sesión activa.
- El carrito contiene al menos un producto.
- El usuario se encuentra en Realizar pedido.

## Datos de prueba

| Campo | Valor |
|---|---|
| Método de pago | Tarjeta |
| Número de tarjeta | 1111 2222 |
| CVV | 12 |
| Hora de retiro | Una hora disponible |

## Pasos

1. Seleccionar una hora de retiro.
2. Elegir Tarjeta.
3. Ingresar el número de tarjeta y CVV inválidos.
4. Pulsar Confirmar y pagar.
5. Verificar los errores y revisar Mis pedidos.

## Resultado esperado

- Se muestran errores asociados a la tarjeta de 16 dígitos y al CVV de 3 dígitos.
- El pedido no se procesa.
- No se genera un número de orden.
- El carrito conserva sus productos.

## Resultado obtenido

Pendiente de ejecución.

## Estado

**Pendiente**

## Notas/Evidencias

Pendiente de completar tras la ejecución.

- Capturas:
- Logs:
- Observaciones:

