# PERLACONGAN_PERAK

<!DOCTYPE html>
<html lang="ms">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Perak Tourism 3D GeoPortal</title>

<link href="https://unpkg.com/maplibre-gl@6.22.0/dist/maplibre-gl.css" rel="stylesheet">

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Arial, sans-serif;
}

body {
  background: #101b1b;
  color: white;
  overflow: hidden;
}

/* HEADER */
header {
  height: 65px;
  background: #102e27;
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 22px;
  border-bottom: 1px solid #36594a;
  position: relative;
  z-index: 5;
}

.logo {
  font-size: 19px;
  font-weight: bold;
  color: #a9e8bd;
}

.header-buttons {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

button {
  cursor: pointer;
  border: none;
  border-radius: 6px;
  padding: 9px 12px;
  background: #275744;
  color: white;
}

button:hover {
  background: #39815e;
}

/* MAIN LAYOUT */
.main {
  display: flex;
  height: calc(100vh - 65px);
}

.sidebar {
  width: 310px;
  min-width: 280px;
  background: #172722;
  overflow-y: auto;
  padding: 18px;
  border-right: 1px solid #36594a;
  z-index: 3;
}

.sidebar h2 {
  color: #a9e8bd;
  font-size: 18px;
  margin-bottom: 15px;
}

.section {
  border-bottom: 1px solid #40534b;
  padding: 15px 0;
}

.section h3 {
  font-size: 13px;
  color: #a9e8bd;
  margin-bottom: 12px;
}

input, select {
  width: 100%;
  padding: 11px;
  border-radius: 6px;
  border: 1px solid #52675d;
  background: #243b31;
  color: white;
  margin-bottom: 9px;
}

label {
  display: block;
  font-size: 13px;
  margin: 11px 0;
  color: #d8e6dd;
}

input[type="checkbox"] {
  width: auto;
  margin-right: 8px;
}

.info {
  background: #233d31;
  padding: 12px;
  border-radius: 8px;
  font-size: 12px;
  line-height: 1.8;
}

/* MAP */
.map-container {
  flex: 1;
  position: relative;
}

#map {
  width: 100%;
  height: 100%;
}

.map-title {
  position: absolute;
  top: 18px;
  left: 18px;
  background: #142d26e8;
  padding: 14px 18px;
  border-radius: 8px;
  z-index: 2;
  pointer-events: none;
}

.map-title h2 {
  font-size: 17px;
  color: #a9e8bd;
}

.map-title p {
  font-size: 11px;
  margin-top: 5px;
}

.map-controls {
  position: absolute;
  bottom: 25px;
  left: 50%;
  transform: translateX(-50%);
  display: flex;
  gap: 8px;
  z-index: 2;
  background: #142d26e8;
  padding: 10px;
  border-radius: 10px;
}

.maplibregl-popup-content {
  color: #263b32;
  border-radius: 9px;
  padding: 14px;
  line-height: 1.6;
}

.maplibregl-popup-content h3 {
  color: #174c38;
}

.maplibregl-ctrl-group button {
  color: #222;
  background: white;
}

.status {
  color: #9de4ad;
  font-size: 12px;
  margin-top: 10px;
}

@media(max-width: 700px) {
  .sidebar {
    width: 220px;
    min-width: 200px;
    padding: 10px;
  }

  .logo {
    font-size: 14px;
  }

  header {
    padding: 0 10px;
  }

  .map-title {
    left: 8px;
    top: 8px;
  }

  .map-controls {
    bottom: 12px;
  }
}
</style>
</head>

<body>

<header>
  <div class="logo">🌿 PERAK TOURISM 3D GEOPORTAL</div>

  <div class="header-buttons">
    <button onclick="toggle3D()">3D / 2D</button>
    <button onclick="startTour()">▶ Urban Tour</button>
    <button onclick="resetMap()">⟳ Reset</button>
    <button onclick="fullScreen()">⛶</button>
  </div>
</header>

<div class="main">

<!-- SIDEBAR -->
<aside class="sidebar">

<h2>🗺 Navigasi & Layer</h2>

<div class="section">
  <h3>CARIAN LOKASI</h3>

  <input
    type="text"
    id="search"
    placeholder="Cari tempat pelancongan..."
  >

  <button onclick="searchPlace()" style="width:100%">
    Cari Lokasi
  </button>
</div>

<div class="section">

  <h3>LAYER MANAGEMENT</h3>

  <label>
    <input type="checkbox" checked
    onchange="toggleMarkers(this.checked)">
    Lokasi Pelancongan
  </label>

  <label>
    <input type="checkbox" checked
    onchange="filterCategory('Alam Semula Jadi',this.checked)">
    Alam Semula Jadi
  </label>

  <label>
    <input type="checkbox" checked
    onchange="filterCategory('Sejarah',this.checked)">
    Warisan & Sejarah
  </label>

  <label>
    <input type="checkbox" checked
    onchange="filterCategory('Rekreasi',this.checked)">
    Rekreasi
  </label>

  <label>
    <input type="checkbox" checked
    onchange="filterCategory('Ekopelancongan',this.checked)">
    Ekopelancongan
  </label>

</div>

<div class="section">

  <h3>JENIS PETA</h3>

  <select id="basemap" onchange="changeMap(this.value)">
    <option value="bright">Peta Standard</option>
    <option value="liberty">Peta Liberty</option>
  </select>

</div>

<div class="section">

  <h3>STATISTIK PELANCONGAN</h3>

  <div class="info">
    <p>Negeri: Perak</p>
    <p>Lokasi contoh: <span id="total">8</span></p>
    <p>Daerah: Pelbagai daerah</p>
    <p>Kategori: 4</p>
    <p class="status">● Sistem Peta Aktif</p>
  </div>

</div>

<div class="section">

  <h3>MAKLUMAT PROJEK</h3>

  <div class="info">
    Perak Tourism 3D GeoPortal

    Sistem Maklumat Geografi untuk
    memaparkan lokasi pelancongan
    di Negeri Perak secara interaktif.
  </div>

</div>

</aside>

<!-- MAP -->
<div class="map-container">

  <div class="map-title">
    <h2>PERAK 3D MAP</h2>
    <p>Tourism & Destination Intelligence</p>
  </div>

  <div id="map"></div>

  <div class="map-controls">
    <button onclick="toggle3D()">3D</button>
    <button onclick="resetMap()">Reset</button>
    <button onclick="stopTour()">Stop Tour</button>
  </div>

</div>

</div>

<script type="module">

import maplibregl from
'https://unpkg.com/maplibre-gl@6.22.0/dist/maplibre-gl.mjs';

/* MAP INITIALIZATION */

const map = new maplibregl.Map({

  container: 'map',

  style: 'https://tiles.openfreemap.org/styles/bright',

  center: [101.05, 4.65],

  zoom: 8,

  pitch: 45,

  bearing: -15,

  maxPitch: 85

});

map.addControl(
  new maplibregl.NavigationControl(),
  'top-right'
);

map.addControl(
  new maplibregl.ScaleControl(),
  'bottom-right'
);

/* TOURISM DATA */

const places = [

{
 name: "Gua Tempurung",
 district: "Gopeng",
 category: "Alam Semula Jadi",
 lat: 4.469,
 lng: 101.176,
 description: "Gua batu kapur yang terkenal dengan keindahan formasi gua."
},

{
 name: "Istana Kellie",
 district: "Batu Gajah",
 category: "Sejarah",
 lat: 4.471,
 lng: 101.044,
 description: "Bangunan warisan bersejarah yang mempunyai seni bina unik."
},

{
 name: "Taman Tasik Taiping",
 district: "Taiping",
 category: "Rekreasi",
 lat: 4.851,
 lng: 100.744,
 description: "Kawasan rekreasi terkenal di Taiping."
},

{
 name: "Pulau Pangkor",
 district: "Manjung",
 category: "Alam Semula Jadi",
 lat: 4.213,
 lng: 100.557,
 description: "Destinasi pulau peranginan di Negeri Perak."
},

{
 name: "Royal Belum",
 district: "Hulu Perak",
 category: "Ekopelancongan",
 lat: 5.550,
 lng: 101.350,
 description: "Hutan hujan tropika yang kaya dengan biodiversiti."
},

{
 name: "Menara Condong Teluk Intan",
 district: "Teluk Intan",
 category: "Sejarah",
 lat: 4.022,
 lng: 101.021,
 description: "Mercu tanda terkenal di Teluk Intan."
},

{
 name: "Gunung Lang",
 district: "Ipoh",
 category: "Rekreasi",
 lat: 4.617,
 lng: 101.090,
 description: "Taman rekreasi yang mempunyai tasik dan bukit batu kapur."
},

{
 name: "Tasik Cermin",
 district: "Ipoh",
 category: "Alam Semula Jadi",
 lat: 4.548,
 lng: 101.101,
 description: "Tasik yang dikelilingi landskap batu kapur."
}

];

/* MARKER MANAGEMENT */

let markers = [];
let visibleCategories = [
  "Alam Semula Jadi",
  "Sejarah",
  "Rekreasi",
  "Ekopelancongan"
];

let markerVisible = true;

function displayMarkers() {

  markers.forEach(marker => marker.remove());
  markers = [];

  if (!markerVisible) return;

  places.forEach(place => {

    if (!visibleCategories.includes(place.category)) return;

    const popup = new maplibregl.Popup({
      offset: 25
    }).setHTML(`
      <h3>${place.name}</h3>
      <b>Daerah:</b> ${place.district}<br>
      <b>Kategori:</b> ${place.category}<br>
      <p>${place.description}</p>
    `);

    const marker = new maplibregl.Marker({
      color: "#16834e"
    })
    .setLngLat([place.lng, place.lat])
    .setPopup(popup)
    .addTo(map);

    markers.push(marker);

  });

}

/* MAP LOAD */

map.on('load', () => {

  displayMarkers();

  // 3D BUILDINGS
  map.addSource('openfreemap', {
    type: 'vector',
    url: 'https://tiles.openfreemap.org/planet'
  });

  const layers = map.getStyle().layers;

  let labelLayer;

  for (const layer of layers) {
    if (
      layer.type === 'symbol' &&
      layer.layout &&
      layer.layout['text-field']
    ) {
      labelLayer = layer.id;
      break;
    }
  }

  map.addLayer({

    id: '3d-buildings',

    source: 'openfreemap',

    'source-layer': 'building',

    type: 'fill-extrusion',

    minzoom: 14,

    filter: ['!=', ['get', 'hide_3d'], true],

    paint: {

      'fill-extrusion-color': '#b8c8bb',

      'fill-extrusion-height': [
        'interpolate',
        ['linear'],
        ['zoom'],
        14, 0,
        16, ['coalesce', ['get', 'render_height'], 8]
      ],

      'fill-extrusion-base': [
        'coalesce',
        ['get', 'render_min_height'],
        0
      ],

      'fill-extrusion-opacity': 0.8

    }

  }, labelLayer);

});

/* 2D / 3D */

let is3D = true;

window.toggle3D = function() {

  is3D = !is3D;

  map.easeTo({

    pitch: is3D ? 60 : 0,

    bearing: is3D ? -20 : 0,

    duration: 1200

  });

};

/* FILTER CATEGORY */

window.filterCategory = function(category, checked) {

  if (checked) {
    visibleCategories.push(category);
  } else {
    visibleCategories =
      visibleCategories.filter(c => c !== category);
  }

  displayMarkers();

};

window.toggleMarkers = function(checked) {

  markerVisible = checked;

  displayMarkers();

};

/* SEARCH */

window.searchPlace = function() {

  const keyword =
    document.getElementById('search')
    .value.toLowerCase();

  const result = places.find(place =>
    place.name.toLowerCase().includes(keyword) ||
    place.district.toLowerCase().includes(keyword)
  );

  if (!result) {
    alert('Lokasi tidak dijumpai.');
    return;
  }

  map.flyTo({

    center: [result.lng, result.lat],

    zoom: 14,

    pitch: 60,

    speed: 1.2

  });

};

document.getElementById('search')
.addEventListener('keydown', event => {

  if (event.key === 'Enter') {
    window.searchPlace();
  }

});

/* URBAN TOUR */

let tourIndex = 0;
let tourTimer = null;

window.startTour = function() {

  window.stopTour();

  tourIndex = 0;

  function nextLocation() {

    const place = places[tourIndex];

    map.flyTo({

      center: [place.lng, place.lat],

      zoom: 13,

      pitch: 60,

      bearing: -20,

      speed: 0.8

    });

    tourIndex++;

    if (tourIndex >= places.length) {
      window.stopTour();
    }

  }

  nextLocation();

  tourTimer = setInterval(nextLocation, 6000);

};

window.stopTour = function() {

  if (tourTimer) {
    clearInterval(tourTimer);
    tourTimer = null;
  }

};

/* RESET */

window.resetMap = function() {

  window.stopTour();

  map.flyTo({

    center: [101.05, 4.65],

    zoom: 8,

    pitch: 45,

    bearing: -15,

    duration: 1500

  });

};

/* FULLSCREEN */

window.fullScreen = function() {

  const element = document.querySelector('.map-container');

  if (!document.fullscreenElement) {
    element.requestFullscreen();
  } else {
    document.exitFullscreen();
  }

};

/* BASEMAP */

window.changeMap = function(type) {

  const styles = {

    bright: 'https://tiles.openfreemap.org/styles/bright',

    liberty: 'https://tiles.openfreemap.org/styles/liberty'

  };

  map.setStyle(styles[type]);

  map.once('style.load', () => {

    // Rebuild 3D buildings after style changes
    const layers = map.getStyle().layers;

    let labelLayer;

    for (const layer of layers) {
      if (
        layer.type === 'symbol' &&
        layer.layout &&
        layer.layout['text-field']
      ) {
        labelLayer = layer.id;
        break;
      }
    }

    map.addSource('openfreemap', {
      type: 'vector',
      url: 'https://tiles.openfreemap.org/planet'
    });

    map.addLayer({

      id: '3d-buildings',

      source: 'openfreemap',

      'source-layer': 'building',

      type: 'fill-extrusion',

      minzoom: 14,

      filter: ['!=', ['get', 'hide_3d'], true],

      paint: {
        'fill-extrusion-color': '#b8c8bb',
        'fill-extrusion-height': [
          'interpolate',
          ['linear'],
          ['zoom'],
          14, 0,
          16, ['coalesce', ['get', 'render_height'], 8]
        ],
        'fill-extrusion-base': [
          'coalesce',
          ['get', 'render_min_height'],
          0
        ]
      }

    }, labelLayer);

    displayMarkers();

  });

};

</script>

</body>
</html>
