# El Negrito Compilador

Este repositorio auxiliar compila el APK Release del proyecto privado
`americo7510-collab/el-negrito-delivery-android`.

**El desarrollo continúa en el repositorio original privado.** Este repositorio
solo contiene el flujo de compilación y no copia ni publica el código fuente.

## Seguridad

- El flujo solo se ejecuta manualmente (`workflow_dispatch`).
- El repositorio privado se descarga con un token de solo lectura.
- La llave de firma y las credenciales se guardan en GitHub Actions Secrets.
- Nunca escribas contraseñas, tokens, llaves ni valores secretos en archivos,
  incidencias, registros o mensajes.
- No habilites ejecuciones automáticas por `pull_request` ni ejecutes cambios
  de workflows de terceros con secretos.

## Configuración necesaria

En **Settings → Secrets and variables → Actions → New repository secret**,
crear estos secretos:

| Nombre | Contenido |
|---|---|
| `SOURCE_REPO_READ_TOKEN` | Fine-grained personal access token con acceso únicamente al repositorio privado original y permiso **Contents: Read-only** |
| `KEYSTORE_BASE64` | Contenido Base64 del archivo original `app/release-keystore.jks` |
| `KEYSTORE_PASSWORD` | Contraseña original del almacén de firma |
| `KEY_ALIAS` | Alias original de la llave |
| `SUPABASE_URL` | URL de proyecto Supabase usada por la app |
| `SUPABASE_PUBLISHABLE_KEY` | Clave publishable usada por la app |

No regeneres ni sustituyas el keystore: las actualizaciones deben conservar
la misma llave de firma de la aplicación ya distribuida.

## Ejecutar

1. Abrir la pestaña **Actions**.
2. Elegir **Compilar El Negrito Delivery**.
3. Pulsar **Run workflow**.
4. Dejar `main` como `source_ref` para compilar la rama principal privada.
5. Cuando termine correctamente, descargar el artefacto APK de esa ejecución.

El artefacto se conserva durante 7 días. El APK de este repositorio público
puede quedar accesible a personas con acceso al repositorio; no lo uses como
distribución oficial hasta que el propietario decida publicar esa versión.

## Importante

Un workflow exitoso confirma que Gradle generó el APK, pero todavía hay que
instalarlo en un teléfono y probarlo antes de considerarlo listo para entrega.
