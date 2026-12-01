# Mapping San Bartolomé – Fase 2

**Autor:** Pablo  
**Módulo / Práctica:** UT2.A6 – Proyecto Mapping San Bartolomé (Fase 2) – 2.º SMR  
**Repositorio:** `mapping-sanbartolome`

---

## Descripción de la aplicación
**Mapping San Bartolomé** es una aplicación web desarrollada en **WordPress** y desplegada sobre **Docker Compose** cuyo objetivo es difundir el patrimonio histórico, cultural, arquitectónico y paisajístico del municipio de **San Bartolomé** (Lanzarote, Islas Canarias).

El portal cuenta con una página principal estática (`Inicio`) con identidad visual inspirada en los tonos verde bosque, arena y terracota de la propuesta de diseño, junto con fichas individuales para dos puntos de interés (POI) reales del municipio integradas con geolocalización interactiva.

---

## Arquitectura de los servicios desplegados
La infraestructura se orquesta mediante Docker Compose bajo el proyecto `mapping_sanbartolome`:

- **WordPress (`wordpress:latest`):** servidor web y gestor de contenidos accesible en `http://localhost:8085`, conectado a la base de datos y con persistencia en volumen Docker.
- **Base de datos (`mysql:8.0` / servicio `database`):** almacena la información del sitio en la base de datos `wordpress_sanbartolome` con persistencia en disco.
- **phpMyAdmin (`phpmyadmin`):** herramienta web para la administración visual de la base de datos accesible en `http://localhost:8082`.

---

## Instrucciones de instalación y ejecución
1. Clona el repositorio y accede al directorio del proyecto:
   ```bash
   git clone [https://github.com/Fosquit0/mapping-sanbartolome.git](https://github.com/Fosquit0/mapping-sanbartolome.git)
   cd mapping-sanbartolome
   docker compose up -d