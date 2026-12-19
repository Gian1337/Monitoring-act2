# Actividad 2 – Grupo 2

Monitorización y Data Mining (VIU) · Análisis de inicios TCP

**Autores:** Carlini, Gianluca · Gutiérrez, Javier

## Estructura del proyecto

```
Solucion_act2/
├── Act2_Grupo_2.Rmd          # Informe principal (R Markdown → HTML)
├── Diccionario_Datos.md      # Descripción de los campos de cada fichero
├── Solucion_act2.Rproj       # Proyecto de RStudio
├── datos/                    # Datos de entrada (solo lectura)
│   ├── inicios_tcp.csv       # Inicios TCP observados (SYN sin ACK)
│   ├── inventario.csv        # Activos internos: IP, nombre, rol, criticidad
│   └── autorizaciones.csv    # Ventanas de actividad autorizada
└── resultados/               # Salidas generadas por el informe
    ├── resumen_actividad_origen.csv
    └── resumen_actividad_destino.csv
```

## Requisitos

R con los paquetes:

```r
install.packages(c("readr", "dplyr", "tidyr", "lubridate", "knitr", "rmarkdown"))
```

## Ejecución

Abrir `Solucion_act2.Rproj` en RStudio y pulsar **Knit** sobre `Act2_Grupo_2.Rmd`, o desde la consola:

```r
rmarkdown::render("Act2_Grupo_2.Rmd")
```

Las rutas son relativas (`datos/`, `resultados/`); la carpeta `resultados/` se crea si no existe.

## Contenido del informe

### 3.1 Preparación y caracterización de los datos

1. **Configuración y carga de librerías** – `options(digits.secs = 3)` para mostrar fracciones de segundo.
2. **Importación** – los tres CSV se leen con todas las columnas como texto.
3. **Conversión de tipos (UTC)** – fechas con `ymd_hms(..., tz = "UTC")` y puertos a entero.
4. **Número de filas y columnas** de cada fichero.
5. **Nombres y tipos de campos**.
6. **Verificación de la conversión de fechas** – sin NA, zona UTC y comprobación de ida y vuelta texto ↔ fecha conservando milisegundos.
7. **Campos ausentes** – recuento de NA y vacíos (no hay valores ausentes).
8. **Identificadores `id_registro` duplicados** (no hay duplicados).
9. **Valores de dominio** – protocolo, sensor y rango de puertos.
10. **Periodo declarado vs. rango observado** – ventana `[08:00, 10:00)` UTC del 16/11/2026; los 608 registros están dentro.
11. **Equipos del inventario** – qué IP aparecen como origen/destino y cuáles no están inventariadas.
12. **Resumen por IP origen** y **por IP destino** – registros, contrapartes y puertos distintos, primera y última observación, unido al inventario.
13. **Ordenación cronológica** – los datos vienen desordenados; se ordenan por `ip_origen, ip_destino, puerto_destino, protocolo, fecha_hora, id_registro`.
14. **Resultados intermedios** – se escriben `resultados/resumen_actividad_origen.csv` y `resultados/resumen_actividad_destino.csv`.

### 3.2 Implementar y aplicar EV-02 *(pendiente)*

Detección EV-02 con ventanas de 20 segundos sobre el conjunto completo (sin prefiltrar por una IP conocida). Para cada alerta se presentará:

- IP de origen, IP de destino y protocolo
- Inicio y final de la ventana
- Número de registros
- Número de puertos de destino distintos
- Referencias `id_registro` que sustentan la alerta

## Datos

Ver `Diccionario_Datos.md` para la descripción completa de cada campo y las limitaciones del conjunto (solo inicios TCP; sin bytes, duración, respuestas ni contenido de aplicación).
