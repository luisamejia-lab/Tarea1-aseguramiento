# TC-011: Consulta y repetición de pedido anterior

## Historia de usuario relacionada

**ID:** HU-06

## Tipo de caso

**Positivo (flujo normal)**

## Objetivo

Validar que el usuario pueda consultar sus órdenes, buscar una por número y repetirla.

## Precondiciones

- El usuario tiene una sesión activa.
- El usuario posee al menos dos pedidos anteriores.
- Uno de los pedidos contiene productos aún disponibles.

## Datos de prueba

| Campo | Valor |
|---|---|
| Número parcial de orden | Parte del identificador LPD-XXXXXXXX |
| Acción | Repetir pedido |

## Pasos

1. Ingresar a Mis pedidos.
2. Verificar el orden cronológico de las órdenes.
3. Comprobar número, fecha, estado, método de pago, hora de retiro, productos y total.
4. Escribir parte del número de una orden.
5. Abrir la orden filtrada.
6. Pulsar Repetir pedido.
7. Verificar la pantalla y el contenido del carrito.

## Resultado esperado

- Las órdenes se muestran de la más reciente a la más antigua.
- La lista se filtra en tiempo real.
- Los productos de la orden se cargan en el carrito.
- El usuario es llevado a Carrito.

## Resultado obtenido

Pendiente de ejecución.

## Estado

**Pendiente**

## Notas/Evidencias

Pendiente de completar tras la ejecución.

- Capturas:
- Logs:
- Observaciones:

