## Secretos en GitHub Actions

A menudo los workflows necesitan información sensible (tokens, credenciales). GitHub proporciona "Secrets" para almacenarlos de forma segura.

Para crear un secret:

1. Ve a tu repositorio GitHub.
2. Navega a `Settings > Secrets and variables > Actions`.
3. Haz clic en "New repository secret".
4. Añade el nombre del secret (por ejemplo, `DOCKER_PASSWORD`) y su valor.

Usar un secret en un workflow:

```yaml
- name: Login to Docker
  run: echo ${{ secrets.DOCKER_PASSWORD }} | docker login -u myuser --password-stdin
```

Los secrets nunca se muestran en los logs del workflow.