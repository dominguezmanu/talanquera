# talanquera

## Version con control de accesos

Esta version agrega una capa de sistema para la barrera inteligente:

- Base de datos SQLite local: `talanquera_accesos.sqlite3`.
- 5 placas guatemaltecas autorizadas de ejemplo.
- Registro de entradas y salidas autorizadas o rechazadas.
- Generacion de reporte PDF por rango de fecha.
- Interfaz Tkinter para operar el sistema manualmente.
- Integracion con `detectar_video.py` para registrar placas detectadas por camara.

Para abrir la interfaz:

```bash
python app_control_accesos.py
```

Para ejecutar la deteccion por camara:

```bash
python detectar_video.py
```

Placas autorizadas de demostracion:

- `P123ABC`
- `P456DEF`
- `P789GHI`
- `P321JKL`
- `P654MNO`

Nota tecnica: la deteccion de placa en este repositorio usa un modelo Keras
tipo heatmap para ubicar la zona probable de la placa. La lectura del texto se
hace con Tesseract sobre el recorte preprocesado.
