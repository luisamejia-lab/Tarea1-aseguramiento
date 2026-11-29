# TC-002: Rechazo de registro con email inválido

## Historia de usuario relacionada

**ID:** HU-01

## Tipo de caso

**Negativo (flujo alterno)**

## Objetivo

Validar que el sistema impida crear una cuenta cuando el correo electrónico no tiene un formato válido.

## Precondiciones

- La aplicación LePetitDep está disponible.
- El usuario se encuentra en la pantalla Registro.

## Datos de prueba

| Campo | Valor |
|---|---|
| Nombre | Luisa Mejía |
| Correo electrónico | ana@ |
| Contraseña | Petit2026! |
| Confirmación | Petit2026! |

## Pasos

1. Abrir LePetitDep.
2. Ingresar a la pantalla Registro.
3. Completar el formulario con el correo inválido ana@ y los demás datos válidos.
4. Pulsar Crear cuenta.
5. Verificar el mensaje y confirmar que no se creó la cuenta.

## Resultado esperado

- La cuenta no se crea.
- Se muestra el error “Email no válido.”.
- El usuario permanece en Registro y puede corregir el correo.

## Resultado obtenido

Pendiente de ejecución.

## Estado

**Pendiente**

## Notas/Evidencias

Pendiente de completar tras la ejecución.

- Capturas:
- Logs:
- Observaciones:

