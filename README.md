# Hola Mundo - Prueba de Despliegue

## Ejecutar localmente

```bash
pip install -r requirements.txt
python app.py
```

Abrir http://localhost:5000

## Ejecutar pruebas

```bash
pytest test_app.py -v
```

## Ejecutar con Docker

```bash
docker build -t hola-mundo .
docker run -p 5000:5000 hola-mundo
```

## Despliegue automatico

Al hacer push a `main`, el pipeline:
1. Ejecuta las pruebas
2. Sube la imagen a Docker Hub
3. Despliega en Render
