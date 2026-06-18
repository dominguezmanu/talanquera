# talanquera

## Version con control de parqueo

Esta version agrega una capa de sistema para la barrera inteligente:

- Base de datos SQLite local: `talanquera_accesos.sqlite3`.
- 5 placas guatemaltecas autorizadas de ejemplo.
- 5 movimientos de parqueo de demostracion sembrados automaticamente.
- Registro automatico de entrada y salida por placa.
- Calculo de tiempo dentro del estacionamiento.
- Reporte PDF operativo por rango de fecha/hora.
- Interfaz Tkinter para ver placas, movimientos y generar el reporte.
- Integracion con `detectar_video.py` para registrar placas detectadas por camara.

La primera lectura de una placa autorizada registra la entrada. Si la misma
placa vuelve a pasar y tiene una entrada abierta, el sistema registra la salida
y calcula la duracion.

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
