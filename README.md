# Zot

Zot es un registry OCI que no requiere configuración compleja:

- **URL**: `http://localhost:5001`.
- **Web UI**: en la misma URL (o en `/explore` si la raíz devuelve 404). Imagen full `zot-linux-amd64` para incluir la extensión UI.
- **Imágenes**: `docker push/pull localhost:5001/<repo>/<image>:<tag>`.
- **Charts Helm (OCI)**: `helm push <chart> oci://localhost:5001/<repo>`.

## Configuración

Configuración en `registries/zot/config.json`.
