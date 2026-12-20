# Actividad 2 – Grupo 2

Monitorización y Data Mining (VIU) · Análisis de inicios TCP

**Autores:** Carlini, Gianluca · Gutiérrez, Javier

## Estructura del proyecto

```
Solucion_act2/
├── Act2_Grupo_2.Rmd          # Informe principal (R Markdown → HTML)
├── Act2_Grupo_2.html         # Informe compilado
├── Diccionario_Datos.md      # Descripción de los campos de cada fichero
├── README.md                 # Este archivo
├── Solucion_act2.Rproj       # Proyecto de RStudio
├── datos/                    # Datos de entrada (solo lectura)
│   ├── inicios_tcp.csv       # Inicios TCP observados (SYN sin ACK)
│   ├── inventario.csv        # Activos internos: IP, nombre, rol, criticidad
│   └── autorizaciones.csv    # Ventanas de actividad autorizada
└── resultados/               # Salidas generadas por el informe
    ├── EV02_20s.csv              # Alertas EV-02 (ventanas de 20 s)
    ├── PER02.csv                 # Alertas PER-02 (periodicidad)
    ├── Evidencias_EV02s.csv      # Registros de EV-02 con cobertura
    ├── Evidencias_PER02.csv      # Registros de PER-02 con cobertura
    ├── resumen_actividad_origen.csv    # Resultado intermedio
    └── resumen_actividad_destino.csv   # Resultado intermedio
```

## Requisitos

R con los paquetes:

```r
install.packages(c("readr", "dplyr", "tidyr", "lubridate", "knitr", "rmarkdown", "ggplot2"))
```

## Ejecución

Abrir `Solucion_act2.Rproj` en RStudio y pulsar **Knit** sobre `Act2_Grupo_2.Rmd`, o desde la consola:

```r
rmarkdown::render("Act2_Grupo_2.Rmd")
```

Las rutas son relativas (`datos/`, `resultados/`); la carpeta `resultados/` se crea si no existe. El documento no depende de objetos previos de la consola.

## Contenido del informe

### 3.1 Preparación y caracterización de los datos

Importación (todo como texto y conversión posterior), fechas en UTC con comprobación de ida y vuelta (milisegundos), filas y columnas, tipos, campos ausentes, `id_registro` duplicados, valores de dominio, periodo declarado `[08:00, 10:00)` UTC del 16/11/2026 frente al rango observado (los 608 registros están dentro), equipos del inventario, resumen por IP de origen y de destino, y ordenación cronológica. Genera `resumen_actividad_origen.csv` y `resumen_actividad_destino.csv`.

### 3.2 EV-02 (posible exploración vertical de puertos)

Ventanas fijas de 20 s alineadas desde 08:00:00 UTC sobre el conjunto completo (sin prefiltrar ninguna IP), agrupando por origen, destino y protocolo, con alerta si hay al menos 20 puertos de destino distintos. Resultado: 3 alertas (EV02-A01 a A03), cada una con 24 puertos consecutivos. Genera `EV02_20s.csv`.

### 3.3 PER-02 (contactos periódicos)

Agrupación por origen, destino, puerto de destino y protocolo; intervalos en segundos entre contactos consecutivos (el primero es NA); alerta con al menos 8 registros, media > 0 y CV <= 0,10. Resultado: 3 alertas (PER02-A01 a A03). Genera `PER02.csv`.

### 3.4 Investigación de las alertas

Contexto del inventario (función y criticidad) y cobertura de cada observación con `autorizaciones.csv` (origen, destino y protocolo iguales; fecha en `[inicio, fin)`; puerto dentro del rango inclusivo). Cada registro cuenta una sola vez y se conservan todas las autorizaciones aplicables. Genera `Evidencias_EV02s.csv` y `Evidencias_PER02.csv` (columnas `cubierto` y `autorizaciones_aplicables`).

| Alerta | Cobertura |
|---|---|
| EV02-A01 | Total (MNT-101, MNT-102) |
| EV02-A02 | Parcial: 12 de 24 (MNT-201) |
| EV02-A03 | Sin cobertura documentada |
| PER02-A01 | Total (MNT-401) |
| PER02-A02 | Sin cobertura documentada |
| PER02-A03 | Total (MNT-402) |

### 3.5 Comunicación de hallazgos

Conclusión por caso (observación, interpretación, decisión provisional y comprobaciones pendientes) y gráficos interpretados.

## Datos y limitaciones

Ver `Diccionario_Datos.md`. Solo hay inicios TCP (SYN sin ACK): no hay bytes, duración, respuestas ni contenido de aplicación. Ni la regularidad ni la falta de autorización demuestran actividad maliciosa o mando y control.
