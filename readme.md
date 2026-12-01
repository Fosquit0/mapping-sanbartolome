# Mapping San Bartolomé – Fase 2

Proyecto de despliegue y personalización de una aplicación web en **WordPress** sobre **Docker Compose** para dar a conocer el municipio de **San Bartolomé** (Lanzarote, Islas Canarias) y dos de sus puntos de interés (POI) con geolocalización interactiva.

## Autor y contexto
- **Autor:** Pablo
- **Práctica:** UT2.A6 – Proyecto Mapping San Bartolomé (Fase 2) – 2.º SMR
- **Repositorio:** `mapping-sanbartolome`

## Descripción del proyecto y diseño
Aplicación web desarrollada en WordPress con una portada (`Inicio`) adaptada a ordenador y dispositivo móvil, junto con dos páginas dedicadas a puntos de interés reales de San Bartolomé (**Casa Mayor Guerra** y **Monumento al Campesino**) y mapas interactivos mediante **Leaflet Map**.

- **Diseño y estética:** basado en la propuesta de diseño en Figma (tema, paleta cromática en tonos verde bosque y arena, tipografía, cabecera y menú de navegación).

## Arquitectura de servicios desplegados
La infraestructura se orquesta mediante Docker Compose con el nombre de proyecto `mapping_sanbartolome`:

- **WordPress (`wordpress:latest`):** servidor web y CMS accesible en `http://localhost:8085` (`WP_PORT`), conectado a la base de datos y con persistencia en el volumen `wp_data`.
- **Base de datos (`mysql8` / servicio `database`):** almacena los datos de WordPress en la base de datos `wordpress_sanbartolome` (`WP_DB_NAME`) con persistencia en disco.
- **phpMyAdmin (`phpmyadmin`):** administración visual de base de datos en `http://localhost:8082`.
- **Servicios adicionales del entorno:** servidor web auxiliar, Redis y utilidades heredadas del entorno LAMP base.

## Instalación y ejecución
1. Clona el repositorio y entra en la carpeta del proyecto:
   ```bash
   git clone [https://github.com/Fosquit0/mapping-sanbartolome.git](https://github.com/Fosquit0/mapping-sanbartolome.git)
   cd mapping-sanbartolome
   docker compose up -d