# telecom-analysis

Este repositorio contiene el análisis realizado durante el caso ConnectaTel, una empresa de telecomunicaciones con operaciones en México y Colombia.

El dataset incluye tres fuentes de datos:

plans.csv: los planes actuales (precio, minutos incluidos, GB incluidos, costo por extra).
users_latam.csv: información de clientes: edad, ciudad, fecha de registro, plan contratado.
usage.csv: el detalle de uso real: llamadas (duración) y mensajes (longitud).

📂 Contenido del repositorio

notebooks/telecom-analysis.ipynb → Notebook principal con limpieza, distribuciones, outliers y conclusiones.

📘 Cómo reproducir el análisis

Abre notebooks/telecom-analysis.ipynb
Ejecuta las celdas en orden
El notebook carga automáticamente el dataset desde /data/ o desde un enlace público (según corresponda)

🧠 Objetivo del análisis

Identificar problemas de calidad de datos
Integrar y limpiar bases de datos provenientes de tres fuentes distintas.
Aplicar técnicas de validación, estandarización de tipos de datos y detección de valores inconsistentes.
Construir un perfil estadístico del uso (llamadas y mensajes) por cliente y por segmentos demográficos.
Detectar outliers y comportamientos atípicos mediante métodos estadísticos y visuales.
Crear segmentaciones de clientes basadas en edad, país y comportamiento de uso.
Visualizar diferencias entre segmentos y extraer insights comerciales relevantes.
