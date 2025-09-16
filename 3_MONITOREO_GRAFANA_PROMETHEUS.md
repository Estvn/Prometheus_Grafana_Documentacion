
- Resources monitoring 
- Metrics monitoring
- Logs monitoring

- Before to follow to the next steps, need to know how to work with Docker.

- Is important understand the Docker workflow to work with Prometheus and Grafana, because is as easy as copy and paste an archive or several archives from a repository, y ya tener toda la configuración completa para poder monitorear nuestro servidor y nuestros recursos.

# Tipos de Monitoreo

En nuestro ejercicio de monitoreo con Docker, vamos a abarcar tres vistas de monitoreo:

1. **Monitoreo a nivel de servidor.** Cuanta RAM, CPU, red, disco se está ocupando.
2. **Monitoreo a nivel de contenedores.**  Que contenedores se están corriendo en X servidor, y cuántos recursos están siendo usados por cada contenedor.

3. **Monitoreo a nivel de aplicaciones.** Dentro de cada contenedor está corriendo un servicio, y necesitamos controlar ese servicio además del contenedor como tal.

	- Supongamos que tenemos una aplicación que se conecta a una base de datos, si solamente monitoreo el contenedor de la aplicación, no me voy a estar enterando de datos, como, cuántas conexiones está haciendo el servicio del contenedor a la base de datos, o cuántas Request por segundo estám recibiendo.

4. **Monitoreo de Logs.** Logs a nivel de servidores y Logs a nivel de aplicaciones.

# Contenedores Monitoreo

![[Pasted image 20250831214736.png]]

- Todos los servicios que usaremos van a ser creados con Docker

- Con **node_exporter** vamos a obtener las métricas del servidor (consumo RAM, CPU, disco, etc.)
- Con **cAdvisor** obtendremos las métricas de los contenedores (consumo RAM, CUP, disco, etc., pero de cada contenedor).
	- Tendremos segregada la información de cada contenedor, de cuantos recursos consume un servidor.

- Con **app_example** es solo una aplicación de ejemplo, pero con el Endpoint de Prometheus activado.
	- El Endpoint se usa de una librería que ofrece Prometheus
	- Prometheus tiene publicados Endpoints para diferentes tipos de lenguajes.
	- El Endpoint devuelve información de la API

- **Prometheus** es el encargado de recolectar todas las métricas y las almacena en su base de datos.
	- Es la herramienta por excelencia para el almacenamiento de métricas.

- **Grafana** será usado para visualizar los datos de todos los servicios.

- La frecuencia de scrapping es configurable
- El tiempo de persistencia de información histórica también es configurable.

# Construyendo Docker Compose

```
  GNU nano 6.2                                                                                                 docker-compose.yaml                                                                                                          
volumes:
  grafana-data:
  prometheus-data:


networks:
  monitoreo-recursos:
    driver: bridge


services:

  grafana:
    image: grafana/grafana:8.0.6
    container_name: 'grafana'
    restart: unless-stopped
    volumes:
      - ./data/grafana:/var/lib/grafana
    ports:
      - 3000:3000
    networks:
      - monitoreo-recursos


  prometheus:
    image: prom/prometheus:v2.28.1
    container_name: 'prometheus'
    restart: unless-stopped
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - ./data/prometheus:/prometheus
    ports:
      - 9090:9090
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
      - '--storage.tsdb.retention.time=1y'
      - '--web.enable-lifecycle'
    networks:
      - monitoreo-recursos


  node_exporter:
    image: quay.io/prometheus/node-exporter:latest
    container_name: 'node_exporter'
    restart: unless-stopped
    ports:
      - 9100:9100
    command:
      - '--path.rootfs=/host'
    pid: host
    volumes:
      - ./data/node_exporter:/host:ro,rslave
    networks:
      - monitoreo-recursos


  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    container_name: 'cadvisor'
    restart: unless-stopped
    ports:
      - 8080:8080      # para acceder desde host
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:rw
      - ./data/docker:/var/lib/docker:ro
      - /sys:/sys:ro

    pid: "host"
    networks:
      - monitoreo-recursos


  app_example:
    image: quay.io/brancz/prometheus-example-app:v0.3.0
    container_name: 'app_example'
    restart: unless-stopped
    ports:
      - 81:8080
    networks:
      - monitoreo-recursos
```

# Construyendo Archivo YAML de Prometheus

```
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']

  - job_name: 'app_example'
    static_configs:
      - targets: ['app_example:8080']
      # metrics_path: '/metrics'
      # metrics_path: '/prometheus' # Habilitar si el Endpoint no está en /metrics

  - job_name: 'node_exporter'
    static_configs:
      - targets: ['node_exporter:9100']

  - job_name: 'grafana'
    static_configs:
      - targets: ['grafana:3000']

  - job_name: 'prometheus'
    static_configs:
      - targets: ['prometheus:9090']
```

- Todos los servicios dentro de docker-compose se crean en una mismta red interna de Docker.
- Esta red interna tiene su propio **DNS interno**, por eso podemos referenciar a otros servicios de la red de Docker por sus nombres y no direcciones IP

- Si quiere tener dos archivos docker-compose, es recomendable crear una vNetwork compartida entre los dos archivos, para que los servicios puedan verse entre ellos.

- Los puertos que usa para referenciar entre servicios, son los puertos usados desde la red interna de Docker.
- Los puertos externos al contenedor son usados para acceder a los servicios desde un navegador.

Puerto interno de contenedor:

```
- targets: ['app_example:8080']
```

# Correr docker-compose

Use este comando para descargar las imagenes necesarias:

```
sudo docker-compose pull
```

- Este comando se encarga de leer el archivo de docker-compose y desacargar cada imagen dentro del archivo.

Comando para levantar los contenedores del archivo docker-compose:

```
sudo docker-compose up -d
```

## Revisando servicio de app_server

Mostrando las métricas del servicio de la API:

![[Pasted image 20250901082157.png]]

- Prometheus segmenta cada propiedad con cada atributo diferente.
- Despues los datos los podemos usar para realizar cálculos matemáticos sobre ellos.

## Revisando servicio de Prometheus

- En la siguiente ruta tiene información de los servicios que Prometheus está escuchando

```
http://localhost:9090/targets
```

![[Pasted image 20250901100932.png]]

- En la UI puede ver las labels de los serivicios.

# Revisando node_exporter

- Revisa las métricas del servidor
- El Endpoint de Prometheus se actualiza cada vez que se consulta

- La idea es no consultar el Endpoint cada segundo, porque se sobrecarga el monitoreo.
- **Este servicio monitorea el servidor físico donde corren los contenedores.**

# Revisando Grafana

- Luego de conectar Prometheus con Grafana puede ir a la sección **explore** para crear Dashboards.
- En la sección de explore aparecerán todas las métricas de todos los servicios que Scrapea Prometheus.

- Puede filtrar por **jobs** para ver los servicios que lee Prometheus y ver las métricas de un solo servicio en específico.

![[Pasted image 20250901110304.png]]

> [!IMPORTANT] Página de Dashboards
> https://grafana.com/grafana/dashboards/

## Importar Dashboards

- Dirígase al sitio y copie el ID del Dashboard que contruye las gráficas a partir de las métricas del servicio que scrapea.
- Desde Grafana importe el Dashboard con el ID y agregar la fuente de datos, en este caso Prometheus

![[Pasted image 20250901111843.png]]

**Este es un Dashboard que revisa las métricas de cada contenedor con cAdvisor:**

![[Pasted image 20250901115411.png]]

> [!NOTE]
> Tuve problemas con el uso de directorios de cAdvisor

- https://grafana.com/grafana/dashboards/13946-docker-cadvisor/

Refresqué muchas veces el servicio de de la app, y estos son los resultados:

![[Pasted image 20250901115819.png]]

> [!IMPORTANT]
> Los Dshboards pueden ser customizables para modificarlos a gusto

```
sudo docker-compose logs cadvisor
```




















































































