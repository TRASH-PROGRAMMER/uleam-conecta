# ULEAM Empleo & Centro de Negocios

## Descripción del proyecto

La **Plataforma Integral de Empleo y Centro de Negocios ULEAM** es un prototipo web de la Universidad Laica Eloy Alfaro de Manabí, orientado a conectar el talento universitario con oportunidades laborales e impulsar iniciativas de emprendimiento.

La plataforma permite explorar ofertas de empleo, realizar postulaciones, publicar vacantes, consultar emprendimientos y conocer servicios y oportunidades de vinculación empresarial.

Está dirigida a estudiantes, graduados, empresas y emprendedores, con funcionalidades diferenciadas según el tipo de usuario.

## Tecnologías

- HTML5
- CSS3
- JavaScript
- LocalStorage para almacenar datos de demostración.

**Importante:** Es un prototipo frontend. No utiliza backend, base de datos remota ni autenticación real. Los datos se almacenan localmente en el navegador.

## Ejecución local

### Opción 1: Visual Studio Code

1. Descarga o clona el repositorio.
2. Abre la carpeta del proyecto en Visual Studio Code.
3. Instala la extensión **Live Server**, si todavía no la tienes.
4. Abre `uleam-connect-menu-iconos.html`.
5. Haz clic derecho y selecciona **Open with Live Server**.

La plataforma se abrirá en el navegador.

### Opción 2: PowerShell

Abre PowerShell en la carpeta del proyecto y ejecuta:

```powershell
py -m http.server 5500
```

Después abre en el navegador:

http://localhost:5500/uleam-connect-menu-iconos.html

Para detener el servidor, presiona `Ctrl + C` en PowerShell.

## Cuentas de demostración

| Rol | Correo | Contraseña |
|---|---|---|
| Administrador | admin@uleam.edu.ec | DemoAdmin123 |

La cuenta de administrador se encuentra preconfigurada.

### Crear usuarios de prueba

Los usuarios de tipo Estudiante, Graduado y Empresa pueden registrarse desde la plataforma.

- Estudiantes y graduados deben utilizar un correo `@uleam.edu.ec`.
- La verificación de correo es simulada.
- Código de verificación: `123456`.
- La contraseña debe tener al menos 10 caracteres, una mayúscula, una minúscula, un número y un símbolo.

No existe una contraseña predeterminada para estudiantes, graduados o empresas: cada usuario establece la suya durante el registro.

## Almacenamiento de datos

El prototipo utiliza `localStorage` del navegador:

- `uleam-users`: usuarios registrados.
- `uleam-session`: sesión activa.

Los datos permanecen en el navegador utilizado y no se sincronizan entre diferentes dispositivos.

## Limitaciones

- No existe autenticación real ni servicio de recuperación de contraseñas.
- Los códigos de verificación son simulados.
- Las contraseñas se almacenan localmente y no están cifradas.
- Los datos son de demostración y no deben utilizarse como información real.

**Este proyecto tiene fines académicos y de demostración. No está preparado para gestionar usuarios o información sensible en producción.**