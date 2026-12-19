# Diccionario de datos de la PEC2

## Contexto de recogida

Un sensor pasivo simulado recibe una copia de tráfico en un punto de distribución que permite observar las comunicaciones incluidas en el conjunto de datos. La fuente conserva únicamente inicios TCP con SYN activo y ACK inactivo. Una fila representa un inicio observado. Este conjunto controlado no incluye retransmisiones, duplicados ni respuestas. El archivo no constituye una captura completa del tráfico del equipo ni prueba establecimiento de conexión, intercambio de aplicación, autenticación o compromiso.

La cobertura declarada del conjunto de datos es [08:00, 10:00) UTC del 16 de noviembre de 2026. La fecha de la primera observación y la de la última, una vez odenadas cronológicamente, no tienen por qué coincidir con los límites de cobertura. Los registros de inicios_tcp.csv se proporcionan sin orden cronológico.

## inicios_tcp.csv 

| Campo | Significado |
|------------------------------------|------------------------------------|
| id_registro | Identificador estable de la evidencia. No es un número de trama ni un identificador de flujo de Suricata. |
| fecha_hora | Instante del inicio observado, ISO 8601 con fracciones de segundo. Z indica UTC. |
| ip_origen | Equipo que envía el SYN inicial. No implica que sea un atacante. |
| ip_destino | Dirección a la que se dirige esa solicitud. |
| puerto_origen | Puerto del iniciador. Puede cambiar entre contactos de un mismo proceso. |
| puerto_destino | Puerto al que se dirige el inicio TCP. No demuestra qué aplicación atiende. |
| protocolo | TCP en este conjunto. |
| sensor | Identificador del sensor sintético. |

No hay campos de bytes, paquetes agregados, duración de flujo, respuestas TCP, DNS ni contenido de aplicación. No deben inventarse.

## inventario.csv

| Campo | Significado |
|------------------------------------|------------------------------------|
| ip | Dirección interna registrada. Una fila por dirección. |
| nombre_equipo | Nombre ficticio asignado al activo. |
| rol | Función declarada del equipo. Orienta, pero no autoriza una actividad. |
| criticidad | Clasificación del activo: baja, media o alta. |
| ambito | Interno para los activos de este inventario. |

Las IP que no aparecen no son automáticamente maliciosas. Las redes 203.0.113.0/24 y 198.51.100.0/24 representan destinos externos ficticios en este escenario.

## autorizaciones.csv

| Campo | Significado |
|------------------------------------|------------------------------------|
| id_autorizacion | Referencia que debe citarse cuando se utiliza como evidencia. |
| ip_origen e ip_destino | Extremos exactos de la actividad autorizada. |
| inicio_utc y fin_utc | Periodo autorizado: incluye el inicio y excluye el final. |
| puerto_desde y puerto_hasta | Rango inclusivo de puertos de destino. Pueden ser iguales para autorizar un solo puerto. |
| protocolo | Protocolo cubierto. |
| descripcion | Finalidad declarada de la tarea. |
| responsable | Equipo funcional ficticio que registra la autorización. |

Una fila está cubierta si coinciden origen, destino y protocolo, su fecha pertenece al periodo y su puerto queda dentro del rango. Basta una autorización que cumpla todas esas condiciones. Varias autorizaciones pueden cubrir diferentes partes de un mismo episodio. No basta con encontrar la IP en una orden de trabajo. Una misma observación puede estar cubierta por varias autorizaciones. Conserva todos sus identificadores, pero cuenta esa observación una sola vez al calcular la cobertura de una alerta.

Las autorizaciones documentan el alcance de las tareas, no la identidad del proceso que las ejecutó. Una coincidencia permite describir actividad compatible con una tarea prevista, sin descartar otros riesgos no observables con estos datos. La falta de cobertura en este archivo significa que debemos solicitar más contexto, no que se haya confirmado un ataque.

## Criterios comunes

**EV-02 versión 1.0.** Contar puertos de destino distintos por pareja origen-destino y protocolo en ventanas fijas de 20 segundos, alineadas desde 2026-11-16 08:00:00 UTC. Generar una alerta por cada grupo y ventana que reúna al menos 20 puertos destinos distintos. Cada ventana incluye su inicio y excluye su final.

**PER-02 versión 1.0.** Sobre el conjunto de datos completo, agrupar por origen, destino, puerto de destino y protocolo. Ordenar por fecha y calcular los intervalos entre inicios consecutivos. Seleccionar grupos con al menos 8 registros, media de intervalos positiva y coeficiente de variación no mayor de 0,10. CV = desviación estándar muestral / media. La primera fila de cada grupo no tiene intervalo. Se emplean segundos. Un CV bajo indica regularidad, no actividad maliciosa.
