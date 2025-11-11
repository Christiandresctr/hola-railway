# hola-railway
Proyecto de ejemplo "Hola Mundo" desplegado en Railwey con Docker.

## Instrucciones

### 1. Build local y test
```bash
docker build -t hola-railway:v1 .
docker run -p 3000:3000 hola-railway:v1
