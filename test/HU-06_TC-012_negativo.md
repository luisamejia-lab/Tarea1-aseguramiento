# TC-012: Privacidad del historial de pedidos

## Historia de usuario relacionada

**ID:** HU-06

## Tipo de caso

**Negativo (flujo alterno)**

## Objetivo

Validar que un usuario no pueda visualizar pedidos pertenecientes a otra cuenta.

## Precondiciones

- Existen dos cuentas distintas: usuario A y usuario B.
- El usuario A tiene pedidos registrados.
- La sesión activa pertenece al usuario B.

## Datos de prueba

| Campo | Valor |
|---|---|
| Sesión activa | usuarioB@example.com |
| Pedido existente | Pedido perteneciente al usuario A |

## Pasos

1. Iniciar sesión como usuario B.
2. Ingresar a Mis pedidos.
3. Buscar visualmente pedidos del usuario A.
4. Escribir parte del número de una orden del usuario A en el buscador.
5. Verificar la lista y cualquier detalle disponible.

## Resultado esperado

- No se muestra ningún pedido del usuario A.
- La búsqueda no expone la orden ajena.
- Solo se presentan pedidos asociados al usuario B; si no tiene pedidos, aparece “No hay pedidos para mostrar.” y Hacer mi primer pedido.

## Resultado obtenido

Pendiente de ejecución.

## Estado

**Pendiente**

## Notas/Evidencias

Pendiente de completar tras la ejecución.

- Capturas:
- Logs:
- Observaciones:

