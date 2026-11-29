# TC-001: Registro exitoso de usuario

## Historia de usuario relacionada

**ID:** HU-01

## Tipo de caso

**Positivo (flujo normal)**

## Objetivo

Validar que un cliente pueda crear una cuenta con nombre, correo electrónico válido no registrado y contraseñas coincidentes.

## Precondiciones

- La aplicación LePetitDep está disponible.
- El correo luisa.pruebas@example.com no está registrado.
- El usuario se encuentra en la pantalla Registro.

## Datos de prueba

| Campo | Valor |
|---|---|
| Nombre | Luisa Mejía |
| Correo electrónico | luisa.pruebas@example.com |
| Contraseña | Petit2026! |
| Confirmación | Petit2026! |

## Pasos

1. Abrir LePetitDep.
2. Ingresar a la pantalla Registro.
3. Escribir el nombre, correo electrónico, contraseña y confirmación definidos en los datos de prueba.
4. Pulsar Crear cuenta.
5. Verificar el mensaje mostrado y la pantalla de destino.

## Resultado esperado

- La cuenta se crea correctamente.
- Se muestra el mensaje “¡Cuenta creada!”.
- El correo se almacena normalizado en minúsculas.
- El usuario es redirigido a Iniciar sesión.

## Resultado obtenido

Pendiente de ejecución.

## Estado

**Pendiente**

## Notas/Evidencias

Pendiente de completar tras la ejecución.

- Capturas:
- Logs:
- Observaciones:

