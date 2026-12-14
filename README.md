# El Negrito Compilador

Este repositorio auxiliar compila APK de los proyectos privados de El Negrito.
El desarrollo continúa en cada repositorio original; este repositorio contiene
únicamente los flujos de compilación y no copia ni publica el código fuente.

## Seguridad

- Los flujos solo se ejecutan manualmente (`workflow_dispatch`).
- Los repositorios privados se descargan con tokens de solo lectura.
- Las credenciales se guardan en GitHub Actions Secrets.
- Nunca escribas contraseñas, tokens, llaves ni valores secretos en archivos,
  incidencias, registros o mensajes.
- No habilites ejecuciones automáticas por `pull_request`.

## Compilar El Negrito Delivery

Workflow: **Compilar El Negrito Delivery**.

Secretos necesarios:
- `SOURCE_REPO_READ_TOKEN`: token fine-grained con acceso al repositorio privado
  `americo7510-collab/el-negrito-delivery-android` y permiso **Contents: Read-only**.
- `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`: firma original de Delivery.
- `SUPABASE_URL` y `SUPABASE_PUBLISHABLE_KEY`: configuración de Supabase de Delivery.

No regeneres ni sustituyas el keystore de Delivery: sus actualizaciones deben
conservar la misma llave de firma.

## Compilar El Negrito Repartidores

Workflow: **Compilar El Negrito Repartidores**.

Crear en **Settings → Secrets and variables → Actions → New repository secret**:

- Nombre: `REPARTIDORES_SOURCE_READ_TOKEN`.
- Valor: token fine-grained con acceso únicamente al repositorio privado
  `americo7510-collab/el-negrito-repartidores-android` y permiso **Contents: Read-only**.

Este flujo compila el APK Debug, no necesita keystore ni credenciales de Supabase
para la pantalla inicial. El artefacto se publica como
`El-Negrito-Repartidores-APK` y se conserva durante 7 días.

## Ejecución

1. Abrir **Actions** en este repositorio.
2. Elegir el workflow de la aplicación que se desea compilar.
3. Pulsar **Run workflow** y dejar `main` como `source_ref`.
4. Cuando termine correctamente, abrir la ejecución y descargar su artefacto.

Un workflow exitoso confirma que Gradle generó el APK; todavía hay que instalarlo
en un teléfono y probarlo antes de considerarlo listo para entrega.
