# Mapping San Bartolomé – Fase 2

**Nombre del proyecto:** Mapping San Bartolomé (Fase 2)

**Autor:** Pablo

**Módulo / Práctica:** UT2.A6 – Proyecto Mapping San Bartolomé (Fase 2) – 2.º SMR

**Repositorio:** `mapping-sanbartolome`

## Descripción de la aplicación

**Mapping San Bartolomé** es una aplicación web desarrollada en **WordPress** y desplegada sobre **Docker Compose** cuyo objetivo es difundir el patrimonio histórico, cultural, arquitectónico y paisajístico del municipio de **San Bartolomé** (Lanzarote, Islas Canarias).

El portal cuenta con una página principal estática (`Inicio`) con identidad visual inspirada en los tonos verde bosque, arena y terracota de la propuesta de diseño, junto con fichas individuales para dos puntos de interés (POI) reales del municipio integradas con geolocalización interactiva.

## Arquitectura de los servicios desplegados

La infraestructura se orquesta mediante Docker Compose bajo el proyecto `mapping_sanbartolome`:

* **WordPress (`wordpress:latest`):** servidor web y gestor de contenidos accesible en `http://localhost:8085`, conectado a la base de datos y con persistencia en volumen Docker.

* **Base de datos (`mysql:8.0` / servicio `database`):** almacena la información del sitio en la base de datos `wordpress_sanbartolome` con persistencia en disco.

* **phpMyAdmin (`phpmyadmin`):** herramienta web para la administración visual de la base de datos accesible en `http://localhost:8082`.

## Instrucciones de instalación y ejecución

1. Clona el repositorio y accede al directorio del proyecto:

   ```
   git clone https://github.com/Fosquit0/mapping-sanbartolome.git
   cd mapping-sanbartolome
   
   ```

2. Revisa o ajusta las variables de entorno (`.env` / `docker-compose.yml`) si es necesario y levanta los servicios en segundo plano:

   ```
   docker compose up -d
   
   ```

3. Accede a las aplicaciones desde el navegador:

   * **WordPress:** `http://localhost:8085`

   * **Panel de administración de WordPress:** `http://localhost:8085/wp-admin`

   * **phpMyAdmin:** `http://localhost:8082`

## Tema y extensiones utilizadas

* **Tema de WordPress:** *(Indica aquí el tema utilizado, por ejemplo: Twenty Twenty-Four / Astra / GeneratePress)*, configurado con una paleta cromática basada en tonos verde bosque, arena y terracota para la página principal (`Inicio`) y las fichas de los puntos de interés.

* **Extensiones (plugins) utilizadas:**

  * *Plugin de mapas / geolocalización:* Mapa interactivo basado en Leaflet / OpenStreetMap para mostrar la ubicación geográfica de los POI.

  * *Otras extensiones complementarias:* *(Indica aquí si utilizaste algún plugin adicional, como formularios, caché, seguridad o maquetación)*.

## Descripción de los POI seleccionados

1. **POI 1 – Casa Mayor Guerra:**
   Edificación histórica y cultural emblemática de San Bartolomé con gran valor patrimonial y arquitectónico dentro del municipio, presentada en su ficha individual con información descriptiva y recursos visuales.

2. **POI 2 – Monumento al Campesino:**
   Conjunto escultórico, arquitectónico y cultural dedicado a la tradición agrícola y a la identidad de Lanzarote, con su correspondiente ficha individual dentro del portal.

## Capturas de pantalla de los contenedores en funcionamiento

![Contenedores en funcionamiento](imagenes/01-instalacion.png)

## Captura de la página principal

*(En la carpeta `imagenes` se encuentra `02-personalizacion.png`; si tienes una captura específica de la portada `Inicio`, guárdala y enlázala aquí o revisa su nombre).*

![Página principal y personalización](imagenes/02-personalizacion.png)

## Capturas de las dos páginas individuales

### Página individual del POI 1 – Casa Mayor Guerra

![Página individual Casa Mayor Guerra](imagenes/04-poi1.png)

### Página individual del POI 2 – Monumento al Campesino

![Página individual Monumento al Campesino](imagenes/04-poi2.png)

## Captura del mapa interactivo

![Mapa interactivo](imagenes/05-mapa.png)