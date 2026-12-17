# Actualizaciones de Control Servicios PPF

Repositorio público de distribución de actualizaciones de la aplicación institucional.

## Funcionamiento

La aplicación consulta `version.json` silenciosamente al abrirse o regresar a primer plano y vuelve a comprobarlo periódicamente mientras está abierta y conectada a internet. Si encuentra una versión superior, muestra únicamente el aviso de actualización; no muestra mensajes cuando no hay internet o no existe una versión nueva. Sin internet la aplicación continúa funcionando de forma offline.

Android solicitará confirmar la instalación de la APK. Una aplicación Android normal no puede instalarse silenciosamente sin administración MDM o modo dispositivo propietario.

## Publicar una nueva versión

1. Incrementar `versionCode` y `versionName` en `app/build.gradle.kts`.
2. Compilar la APK release con la clave institucional.
3. Subir la APK a este repositorio conservando una URL HTTPS estable.
4. Calcular el SHA-256 de la APK.
5. Actualizar `version.json` con la versión, URL, SHA-256 y notas.
