# Práctica de CI/CD con GitHub Actions y Kubernetes

Práctica guiada de la materia de Sistemas Distribuidos. Una aplicación Node.js mínima se prueba, se empaqueta en una imagen Docker, se publica en GitHub Container Registry y se despliega en Kubernetes con actualización progresiva.

## Aplicación

Servidor Express con tres rutas:

- `GET /`: página que muestra la versión desplegada y el nombre del pod.
- `GET /health`: devuelve `200` o, si `SIMULATE_FAILURE=true`, un error `500` para probar las sondas de Kubernetes.
- `GET /version`: devuelve en JSON la versión, el color y el hostname.

Variables de entorno: `PORT` (por defecto 3000), `APP_VERSION`, `APP_COLOR` y `SIMULATE_FAILURE`.

## Tecnologías

- Node.js 20 y Express
- Docker con build multietapa que ejecuta las pruebas antes de generar la imagen final
- GitHub Actions y GitHub Container Registry
- Kubernetes: Deployment con 4 réplicas, RollingUpdate, sondas de readiness y liveness, y Service NodePort

## Pipeline

El workflow `.github/workflows/ci-cd.yml` se ejecuta con cada push a `main`:

1. `build-test`: instala dependencias con `npm ci` y ejecuta `npm test`.
2. `build-push`: si las pruebas pasan, construye la imagen y la publica en `ghcr.io/jordyandressse/cicd-practica-sd` con las etiquetas del commit y `latest`.

## Ejecución local

```bash
npm ci
npm test
npm start
```

La aplicación queda disponible en `http://localhost:3000`.

## Despliegue en Kubernetes

```bash
kubectl apply -f k8s/
kubectl get pods -l app=cicd-practica-sd
```
