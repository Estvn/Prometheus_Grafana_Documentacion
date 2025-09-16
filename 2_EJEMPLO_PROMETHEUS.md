
- https://prometheus.io/

# Ejemplo práctico de Prometheus

# Configuración de Docker Compose

Creando directorio de trabajo y docker-compose:

```
mkdir prometheus
```

```
nano docker-compose.yaml
```

Código docker-compose:

```
version: "3.8"

services:
  prometheus:
    image: prom/prometheus
    ports:
      - 9090:9090
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml

  grafana:
    image: grafana/grafana
    ports:
      - 3000:3000
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=12345678

  cadvisor:
    image: gcr.io/cadvisor/cadvisor
    ports:
      - 8080:8080
    volumes:
      - /:rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
```

- Prometheus tiene un fichero de configuración, donde configuramos los distintos hosts donde tienen que ir a scrappear información de métricas.

- **cadvisor** es un proyecto de Google que nos permite sacar métricas de Docker, de los distintos contenedores que tenemos.

- **Lo siguiente es crear el archivo de configuración de Prometheus.**

# Archivo Configuración Prometheus 

```
global:
  scrape_interval: 15s # Cada 15s prometheus lee métricas    

scrape_configs:

  - job_name: 'prometheus'
    static_configs:
      - targets: ['prometheus:9090']

  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']
```

- Prometheus tiene librerías y extractores para capturar información de cantidad de sistemas 
- No solo Docker y Kubernetes, sino también Bases de Datos, leer datos de distintos lenguajes de programación, runtimes, etc.

-  Crear el API para exportar métricas es simple.

Correr los docker-compose

```
docker compose up
```

--------------------------------
# Resultados

## Viendo métricas de cAdvisor

- Desde cadvisor, en la URL con el parámetro metrics puede ver texto con cada métrica donde está el nombre de la métrica y las labels
- Se pueden filtrar estas labels para obtener información importante del funcionamiento de los contenedores.

![[Pasted image 20250831163838.png]]

- Cada métrica mostrada puede tener diferentes labels.
- Se pueden filtrar las labels con información relevante.

- En el fichero de configuración de Prometheus hemos indicado que cada 15 segundos se dirija a esta URL de cAdvisor para obtener todos los datos de las métricas.

## Viendo servicio de Prometheus

- Lo primero que vemos al entrar a la URL de Prometheus, es un sistema donde podemos hacer querys a las métricas.
- **El sistema de Prometheus trabaja con el lenguaje PromQL**

- Podemos filtrar lás métricas por valores, su identificadores, etc.
- También podemos consultar todas nuestras métricas indexadas.

- En el panel de Prometheus puede ver una sección con todas las métricas que se encuentran en la sección de metrics de cAdvisor
- En esa sección se encuentras las métricas que se scrappean cada 15 segundos en cAdvisor

Los tipos de métricas mostradas son:

- Gauges/indicador -> Valor que sube o baja
- Counter -> Valor que sube
- Summary -> Mediana de los resultados

**Revisando uso de memoria en bytes de los contenedores:**

![[Pasted image 20250831165644.png]]

### Mostrando algunos parámetros añadibles en PromQL

**Prompt para consulta de métricas de uso de memoria en bytes de Grafana:**

```
container_memory_usage_bytes{container_label_com_docker_compose_service="grafana"}
```

Revisando uso de memoria en bytes del contenedor de cAdvisor:

![[Pasted image 20250831165829.png]]

Revisando uso de memoria en bytes del contenedor de Grafana:

![[Pasted image 20250831165907.png]]

**Agregando un parámetro más al PromQL, hace una división entre 1024 para ver el uso de memoria en megas:**

```
container_memory_usage_bytes{container_label_com_docker_compose_service="grafana"}/1024
```

![[Pasted image 20250831170016.png]]

Parámetro en el PromQL para obtener las métricas de los últimos 60 segundos

```
container_memory_usage_bytes{container_label_com_docker_compose_service="grafana"}[60s]
```

![[Pasted image 20250831170300.png]]

Aplicando funciones en los PromQLs sacando el rate:

```
rate(container_memory_usage_bytes{container_label_com_docker_compose_service="grafana"}[60s])
```

![[Pasted image 20250831170508.png]]

> [!DANGER] PromQL
> https://prometheus.io/docs/prometheus/latest/querying/basics/

-----------------------------------------

# Grafana

- En lugar de ver los datos en crudo desde Prometheus, podemos ir a Grafana y armar las gráficas que representen los datos.

- **Lo primero que debemos hacer en Grafana es conectar los Data Sources,** en este caso, Prometheus.

URL con la que Grafana identifica a Prometheus:

```
http://prometheus:9090
```

- El siguiente paso es crear los Dashboards

En la siguiente imagen se muestra un ejemplo de las configuraciones hechas durante la construcción de un Dashboard:

![[Pasted image 20250831172607.png]]

Gráfica hecha:

![[Pasted image 20250831173237.png]]























































































