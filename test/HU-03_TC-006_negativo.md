# TC-006: Intento de agregar producto sin sesión

## Historia de usuario relacionada

**ID:** HU-03

## Tipo de caso

**Negativo (flujo alterno)**

## Objetivo

Validar que un visitante pueda consultar el menú, pero no agregar productos sin iniciar sesión.

## Precondiciones

- El usuario no tiene una sesión activa.
- Existe al menos un producto disponible en el Menú.

## Datos de prueba

| Campo | Valor |
|---|---|
| Producto | Cualquier producto disponible |
| Cantidad | 1 |

## Pasos

1. Abrir LePetitDep sin iniciar sesión.
2. Ingresar a Menú.
3. Seleccionar cantidad 1 en un producto.
4. Pulsar Agregar.
5. Verificar la respuesta del sistema y el carrito.

## Resultado esperado

- El catálogo permanece visible.
- El producto no se agrega al carrito.
- El sistema solicita iniciar sesión o redirige a Iniciar sesión.

## Resultado obtenido

Pendiente de ejecución.

## Estado

**Pendiente**

## Notas/Evidencias

Pendiente de completar tras la ejecución.

- Capturas:
- Logs:
- Observaciones:

