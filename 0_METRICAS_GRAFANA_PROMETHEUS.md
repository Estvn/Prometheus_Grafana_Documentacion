
# Grafana

- Es un servicio en contenedor que nos permite fabricar paneles personalizados para visualizar datos.
- Para esto toma como fuente bases de datos externas como **Prometheus** o **ElasticSearch**.

- La idea es que haya una aplicación que está instrumentada con un Endpoint de métricas que Prometheus sabe leer.
- Prometheus la monitorea y cada cierto tiempo va a extraer esos datos para guardarlos.
- Luego el desarrollador crea los paneles personalizados dentro de Grafana para representar esos datos como más convenga.
- **Incluso puedes crear alertas, por si alguno de esos datos tiene algún valor raro en un momento determinado.**

- Grafana permite crear paneles muy completos cruzando los datos de muchas formas.
- **También tiene un repositorio de paneles ya creados por la comunidad para monitorear servicios que se usan mucho.**



















