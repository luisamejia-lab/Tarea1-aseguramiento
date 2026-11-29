# TC-004: Rechazo de credenciales incorrectas

## Historia de usuario relacionada

**ID:** HU-02

## Tipo de caso

**Negativo (flujo alterno)**

## Objetivo

Validar que el sistema rechace el inicio de sesión con una contraseña incorrecta sin revelar cuál credencial falló.

## Precondiciones

- Existe una cuenta para luisa.pruebas@example.com.
- El usuario no tiene una sesión activa.

## Datos de prueba

| Campo | Valor |
|---|---|
| Correo electrónico | luisa.pruebas@example.com |
| Contraseña | Incorrecta123! |

## Pasos

1. Abrir LePetitDep.
2. Ir a Iniciar sesión.
3. Ingresar el correo registrado y una contraseña incorrecta.
4. Pulsar Ingresar.
5. Verificar el mensaje y confirmar que no se inició sesión.

## Resultado esperado

- No se inicia la sesión.
- Se muestra el mensaje genérico “Email o contraseña incorrectos.”.
- No se indica cuál dato es incorrecto.
- El usuario permanece en Iniciar sesión.

## Resultado obtenido

Pendiente de ejecución.

## Estado

**Pendiente**

## Notas/Evidencias

Pendiente de completar tras la ejecución.

- Capturas:
- Logs:
- Observaciones:

