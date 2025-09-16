
# Observabilidad

- Es la capacidad de medir, supervisar, entender el estado de un sistema de una aplicación.

- En los sistemas, de repente hay un pico de usuarios que impide el uso de la aplicación, o un sistema, base de datos o microservicios deja de funcionar, o puede que sufran de un ataque cibernético.
- No se enteran de los problemas hasta que pasan por algunos de estos problemas.

- Para ser capaces de ser proactivos en escalar el sistema antes de que ocurra un problema, detectar rápido los ataques de hackers, **necesitamos un buen sistema de observabilidad.**

**La observabilidad se sustenta de tres pilares básicos**

1. **Métricas.** Nos dan información de consumos, o como va funcionando el sistema.
2. **Logs.** Nos dan información de todos los eventos que están ocurriendo, o lo que están haciendo nuestras aplicaciones.
3. **Trazabilidad.** Nos dan información de punto a punto sobre como se están haciendo las peticiones o ejecutando las cosas dentro del sistema.

Además de la observabilidad se está ampliando a otros temas

- **Dependencias.** Necesitamos observabilidad de las dependencias para saber si una de ellas ha tenido un bug o alguna vulnerabilidad.

- **Observabilidad del Frontend.** Para tener información que cuan rápido descarga las cosas a los usuarios, como de rápido responde, si va bien la UX de esa aplicación, etc.

# Prometheus

- Es una gran base de datos orientada a series de tiempos.
- Se va a los distintos sistemas a scrappear una API los datos de métricas de cada sistema, y los almacena.

- Con Prometheus podemos almacenar y consultar métricas.
- Luego, usaremos Grafana para graficar y crear Dashboards de las métricas trackeadas













































