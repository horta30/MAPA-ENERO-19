# 🚴 Mapa Interactivo MTB - Guardianes del Bosque

Plataforma web interactiva para visualizar rutas de Mountain Bike en el sur de Chile, desarrollada para el proyecto **Guardianes del Bosque** de ARAUCO Renovables.

![Cobertura](https://img.shields.io/badge/Regiones-Maule%20a%20Los%20Lagos-green)
![Pistas](https://img.shields.io/badge/Pistas-23-blue)
![Disciplinas](https://img.shields.io/badge/Disciplinas-XC%20%7C%20DH%20%7C%20Enduro-orange)

## 🗺️ Demo

[Ver Mapa en Vivo](https://tu-usuario.github.io/mapa-mtb-arauco/)

## ✨ Características

- **Mapa interactivo** con Leaflet.js y OpenStreetMap
- **23 rutas MTB** desde Maule hasta Los Lagos
- **Filtros** por disciplina (XC, DH, Enduro) y dificultad
- **Navegación GPS** integrada con Google Maps y Waze
- **Descarga GPX** para apps de ciclismo (Strava, Garmin, Komoot)
- **Diseño responsive** optimizado para móvil
- **Menú desplegable** para seleccionar app de descarga

## 📁 Estructura

```
├── index.html          # Página principal
├── css/
│   └── styles.css      # Estilos del mapa
├── js/
│   └── app.js          # Lógica de la aplicación
├── data/
│   └── trails.js       # Configuración de rutas
├── gpx/                # Archivos GPS para descarga (20 rutas)
├── kmz/                # Archivos originales Google Earth (23 rutas)
├── DEPLOYMENT.md       # Guía de despliegue
├── GUIA-MOVIL.md       # Instrucciones para usuarios
└── KMZ_REPORT.md       # Estado de depuración de archivos
```

## 🚀 Despliegue Rápido

### GitHub Pages

```bash
# 1. Crear nuevo repositorio en GitHub
# 2. Subir archivos
git init
git add .
git commit -m "Initial commit - Mapa MTB Arauco"
git branch -M main
git remote add origin https://github.com/tu-usuario/mapa-mtb-arauco.git
git push -u origin main

# 3. Activar GitHub Pages en Settings > Pages > Branch: main
```

### Local

```bash
# Servidor simple con Python
python -m http.server 8000

# O con Node.js
npx serve .
```

## 📍 Regiones Cubiertas

| Región | Pistas | Disciplinas |
|--------|--------|-------------|
| Maule | 5 | XC, DH |
| Biobío | 5 | DH |
| Arauco | 4 | XC, DH |
| Araucanía | 3 | XC, DH |
| Los Ríos | 4 | XC, DH |
| Los Lagos | 2 | DH |

## 🔧 Agregar Nuevas Rutas

1. Exportar ruta desde Strava/Garmin como KMZ o GPX
2. Colocar archivo en `/kmz/` o `/gpx/`
3. Agregar entrada en `data/trails.js`:

```javascript
{
  id: "nueva-ruta",
  name: "Nombre de la Ruta",
  club: "Club MTB",
  location: "Comuna, Región",
  discipline: "XC", // XC, DH, o Enduro
  difficulty: "blue", // green, blue, black
  coordinates: [-37.1234, -73.5678],
  gpxFile: "gpx/nueva-ruta.gpx"
}
```

## 📱 Uso en Terreno

1. Abrir el mapa en el navegador móvil
2. Seleccionar una ruta en el mapa
3. Tocar **"Navegar"** para abrir en Google Maps/Waze
4. Tocar **"Descargar GPX"** → Elegir app (Garmin, Komoot, Strava)

## 🛠️ Tecnologías

- [Leaflet.js](https://leafletjs.com/) - Mapas interactivos
- [OpenStreetMap](https://www.openstreetmap.org/) - Tiles del mapa
- HTML5/CSS3/JavaScript vanilla

## 📄 Licencia

Este proyecto es parte de la iniciativa Guardianes del Bosque de ARAUCO Renovables.

## 👥 Créditos

- **Desarrollo:** Gravitas Marketing Solutions
- **Datos de rutas:** Clubes MTB de Chile
- **Proyecto:** ARAUCO Renovables - Guardianes del Bosque

---

*Versión 6.0 - Enero 2026*
