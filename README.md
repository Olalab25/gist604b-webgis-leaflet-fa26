# Tempe, Arizona Interactive Web GIS Application

**Student:** Ibrahim Oladeni

**Course:** GIST 604B – Open Source GIS

**Module:** Web GIS and Leaflet

**University of Arizona**

## Project Description

This project focuses on developing an interactive web GIS application for Tempe, Arizona, using the open-source Leaflet JavaScript mapping library. The application integrates point, line, and polygon GeoJSON datasets representing public amenities, roads, and parks, allowing users to explore geographic information through interactive layers, customized symbology, and attribute-based popups.

## Tools and Technologies

- **Leaflet.js** – Open-source JavaScript library for interactive web mapping.
- **HTML5** – Webpage structure and map container.
- **CSS3** – Webpage layout, map styling, and visual presentation.
- **JavaScript** – Map functionality, data loading, and user interaction.
- **GeoJSON** – Spatial data storage and exchange format.
- **OpenStreetMap (OSM)** – Basemap and geographic data source.
- **Python, GeoPandas, and OSMnx** – Spatial data preparation and processing.
- **Git and GitHub** – Version control and repository management.
- **GitHub Codespaces** – Cloud-based development environment.
- **GitHub Pages** – Web application hosting and deployment.

## What I Did

- Prepared point, line, and polygon GeoJSON datasets representing public amenities, roads, and parks within Tempe, Arizona, using WGS84 (EPSG:4326).
- Developed the web GIS application using HTML, CSS, JavaScript, and Leaflet, with an OpenStreetMap basemap centered on Tempe.
- Applied distinct symbology to each spatial dataset and implemented attribute-based popups to display geographic information.
- Integrated zoom controls, a scale bar, layer groups, and an interactive layer visibility control to improve map usability.
- Used GitHub Codespaces for application development, Git for version control, and GitHub Pages for web application deployment.

## Spatial Datasets

| Dataset | Geometry Type | Description |
| --- | --- | --- |
| Public Amenities | Point | Public facilities and amenities within Tempe |
| Roads and Streets | LineString | Transportation infrastructure and street networks |
| Public Parks | Polygon / MultiPolygon | Parks and recreational areas |

All spatial datasets are intended to use the WGS84 coordinate reference system (EPSG:4326) and contain a minimum of ten features per dataset, in accordance with the assignment requirements.

## Web Map Features

- Interactive OpenStreetMap basemap.
- Zooming and panning controls.
- Metric and imperial scale bar.
- Multiple GeoJSON spatial layers.
- Customized point, line, and polygon symbology.
- Interactive attribute-based popups.
- Layer visibility controls.
- Responsive webpage design.

## How to View / Run

### View the Live Web Map

GitHub Pages:

https://olalab25.github.io/gist604b-webgis-leaflet-fa26/

### View the GitHub Repository

https://github.com/Olalab25/gist604b-webgis-leaflet-fa26

### Run the Application Locally

1. Clone the repository:

   ```bash
   git clone https://github.com/Olalab25/gist604b-webgis-leaflet-fa26.git
   ```

2. Navigate to the project directory:

   ```bash
   cd gist604b-webgis-leaflet-fa26
   ```

3. Start a local HTTP server:

   ```bash
   python -m http.server 8000
   ```

4. Open the following address in a web browser:

   http://localhost:8000

5. Explore the interactive map, toggle spatial layers, zoom into geographic features, and select features to view their attribute information.

### Run Using GitHub Codespaces

1. Open the GitHub repository.
2. Click the green **Code** button.
3. Select **Codespaces** and create or open a Codespace.
4. Start the local HTTP server from the integrated terminal.
5. Open the forwarded port 8000 in a web browser.

## Repository Structure

```text
gist604b-webgis-leaflet-fa26/
├── index.html
├── style.css
├── script.js
├── data/
│   ├── tempe_amenities.geojson
│   ├── tempe_roads.geojson
│   └── tempe_parks.geojson
└── README.md
```

- `index.html` – Main webpage containing the map container and connections to Leaflet, CSS, and JavaScript.
- `style.css` – Custom styling for the webpage, map interface, and interactive elements.
- `script.js` – Map initialization, basemap configuration, GeoJSON loading, symbology, popups, and layer controls.
- `data/` – GeoJSON spatial datasets representing the study area.
- `README.md` – Project description, documentation, and application execution instructions.

## Data Sources and References

- OpenStreetMap: https://www.openstreetmap.org/
- Leaflet Documentation: https://leafletjs.com/reference.html
- GeoJSON Specification: https://geojson.org/
- GeoPandas Documentation: https://geopandas.org/
- OSMnx Documentation: https://osmnx.readthedocs.io/
- GitHub Pages Documentation: https://docs.github.com/en/pages

## Data Attribution

OpenStreetMap data is provided by OpenStreetMap contributors under the Open Database License (ODbL).

## Acknowledgments

This project was developed as part of the GIST 604B – Open Source GIS course at the University of Arizona to demonstrate the integration of open-source geospatial technologies into an interactive web mapping application.
