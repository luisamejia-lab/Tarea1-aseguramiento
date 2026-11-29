# TC-008: Rechazo de cantidad mayor al máximo

## Historia de usuario relacionada

**ID:** HU-04

## Tipo de caso

**Negativo (flujo alterno)**

## Objetivo

Validar que el sistema impida agregar más de 20 unidades de un producto.

## Precondiciones

- El usuario tiene una sesión activa.
- El usuario se encuentra en Menú.

## Datos de prueba

| Campo | Valor |
|---|---|
| Producto | Cualquier producto disponible |
| Cantidad | 21 |

## Pasos

1. Seleccionar un producto del Menú.
2. Ingresar la cantidad 21.
3. Pulsar Agregar.
4. Verificar el mensaje mostrado.
5. Abrir Carrito y comprobar que la cantidad no fue añadida.

## Resultado esperado

- Se muestra “Cantidad entre 1 y 20”.
- La cantidad inválida no se agrega.
- El contador y los totales del carrito no cambian.

## Resultado obtenido

Pendiente de ejecución.

## Estado

**Pendiente**

## Notas/Evidencias

Pendiente de completar tras la ejecución.

- Capturas:
- Logs:
- Observaciones:
