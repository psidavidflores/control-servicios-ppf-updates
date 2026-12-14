# Actualizaciones de Control Servicios PPF

Repositorio público de distribución de actualizaciones de la aplicación institucional.

## Funcionamiento

La aplicación consulta `version.json` una vez al día cuando hay conexión a internet. Si encuentra una versión superior, ofrece descargar e instalar la APK. Sin internet la aplicación continúa funcionando de forma offline.

## Publicar una nueva versión

1. Incrementar `versionCode` y `versionName` en `app/build.gradle.kts`.
2. Compilar la APK release con la clave institucional.
3. Subir la APK a este repositorio conservando una URL HTTPS estable.
4. Calcular el SHA-256 de la APK.
5. Actualizar `version.json` con la versión, URL, SHA-256 y notas.

Android solicitará confirmación para instalar la actualización; una APK normal no puede instalarse silenciosamente sin administración MDM o modo dispositivo propietario.
