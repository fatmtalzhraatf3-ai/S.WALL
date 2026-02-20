<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Integrated Survey Project 3D</title>
<script src="https://cdnjs.cloudflare.com/ajax/libs/xlsx/0.18.5/xlsx.full.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>
<style>
body { font-family: Arial,sans-serif; background:#e8f0f2; text-align:center; }
h1 { color:#1c2833; margin-top:20px; font-size:32px; font-weight:bold; }
input, button, select { margin:10px; padding:10px; font-size:16px; border-radius:6px; border:1px solid #ccc; }
button { background:#28a745; color:white; cursor:pointer; }
button:hover { background:#218838; }
#map, #render3D { margin:20px auto; border:3px solid #333; border-radius:8px; }
table { margin:20px auto; border-collapse:collapse; }
th, td { border:1px solid #333; padding:5px 10px; }
</style>
</head>
<body>
<h1>Integrated Survey Project 3D</h1>

<label for="projectType">Choose Project Type:</label>
<select id="projectType">
<option value="Stadium">Stadium</option>
<option value="School">School</option>
<option value="Building">Building</option>
</select>

<input type="file" id="fileInput">
<button onclick="uploadFile()">Upload & Process</button>

<a id="downloadLink" style="display:none">Download Results</a>
<div id="map" style="width:80%; height:400px;"></div>
<div id="render3D" style="width:80%; height:600px;"></div>
<div id="tableContainer"></div>

<script>
// Google Maps
function initMap() {
  const center = { lat: 26.1648, lng: 32.7168 };
  new google.maps.Map(document.getElementById("map"), { zoom: 16, center });
}

// Read Excel and process
function uploadFile() {
  const fileInput = document.getElementById('fileInput');
  const projectType = document.getElementById('projectType').value;
  const file = fileInput.files[0];
  if(!file) return alert("Please select a file!");
  
  const reader = new FileReader();
  reader.onload = function(e){
    const data = new Uint8Array(e.target.result);
    const workbook = XLSX.read(data, {type:'array'});
    const firstSheet = workbook.Sheets[workbook.SheetNames[0]];
    const jsonData = XLSX.utils.sheet_to_json(firstSheet, {header:1});
    
    // Process traverse & angles (simple example)
    const headers = jsonData[0];
    const dataRows = jsonData.slice(1).map(row=>{
      return {
        Point: row[0],
        Angle: row[1],
        Elevation: row[2],
        Distance: row[3],
        Notes: row[4] || '',
        CorrectedAngle: row[1], // placeholder
        CorrectedElevation: row[2],
        CorrectedDistance: row[3],
        CutFill: 0 // placeholder
      };
    });
    
    displayTable(headers, dataRows);
    createProject3D(projectType);
    
    // Create downloadable Excel
    const newWB = XLSX.utils.book_new();
    const wsData = [Object.keys(dataRows[0])].concat(dataRows.map(r=>Object.values(r)));
    const ws = XLSX.utils.aoa_to_sheet(wsData);
    XLSX.utils.book_append_sheet(newWB, ws, "Processed");
    XLSX.writeFile(newWB, "output.xlsx");
    document.getElementById('downloadLink').href = "output.xlsx";
    document.getElementById('downloadLink').style.display = 'block';
    document.getElementById('downloadLink').innerText = "Download Results";
  };
  reader.readAsArrayBuffer(file);
}

function displayTable(headers, rows){
  const container = document.getElementById('tableContainer');
  container.innerHTML = '';
  const table = document.createElement('table');
  const trHead = document.createElement('tr');
  headers.concat(['CorrectedAngle','CorrectedElevation','CorrectedDistance','CutFill']).forEach(h=>{
    const th = document.createElement('th'); th.innerText=h; trHead.appendChild(th);
  });
  table.appendChild(trHead);
  
  rows.forEach(r=>{
    const tr = document.createElement('tr');
    Object.values(r).forEach(v=>{
      const td = document.createElement('td'); td.innerText=v; tr.appendChild(td);
    });
    table.appendChild(tr);
  });
  container.appendChild(table);
}

// Three.js 3D Visualization
let scene, camera, renderer, controls;
function initThreeJS(){
  scene = new THREE.Scene();
  scene.background = new THREE.Color(0xbfd1e5);
  camera = new THREE.PerspectiveCamera(75, window.innerWidth*0.8/600, 0.1, 1000);
  renderer = new THREE.WebGLRenderer({antialias:true});
  renderer.setSize(window.innerWidth*0.8,600);
  const container = document.getElementById('render3D');
  container.innerHTML='';
  container.appendChild(renderer.domElement);
  const light = new THREE.DirectionalLight(0xffffff,1); light.position.set(50,50,50); scene.add(light);
  scene.add(new THREE.AmbientLight(0x404040));
  camera.position.set(40,30,40);
  controls = new THREE.OrbitControls(camera, renderer.domElement);
  animate();
}
function animate(){ requestAnimationFrame(animate); renderer.render(scene,camera); controls.update(); }

function createProject3D(type){
  initThreeJS();
  if(type==='Stadium'){
    const field = new THREE.Mesh(new THREE.BoxGeometry(20,0.5,40), new THREE.MeshPhongMaterial({color:0x1abc9c}));
    scene.add(field);
    const pool = new THREE.Mesh(new THREE.BoxGeometry(10,0.3,20), new THREE.MeshPhongMaterial({color:0x3498db}));
    pool.position.set(15,0.15,0); scene.add(pool);
    const tennis = new THREE.Mesh(new THREE.BoxGeometry(5,0.3,15), new THREE.MeshPhongMaterial({color:0xf1c40f}));
    tennis.position.set(-15,0.15,0); scene.add(tennis);
    const treeGeo = new THREE.ConeGeometry(1,3,8);
    const treeMat = new THREE.MeshLambertMaterial({color:0x27ae60});
    for(let i=-8;i<=8;i+=8){ for(let j=-15;j<=15;j+=10){ const tree=new THREE.Mesh(treeGeo,treeMat); tree.position.set(i,1.5,j); scene.add(tree); } }
  } else if(type==='School'){ const building = new THREE.Mesh(new THREE.BoxGeometry(30,10,20), new THREE.MeshPhongMaterial({color:0xe74c3c})); scene.add(building);
  } else if(type==='Building'){ const building = new THREE.Mesh(new THREE.BoxGeometry(20,15,20), new THREE.MeshPhongMaterial({color:0x9b59b6})); scene.add(building); }
}

initMap();
</script>
<script async
src="https://maps.googleapis.com/maps/api/js?key=YOUR_GOOGLE_MAPS_API_KEY&callback=initMap">
</script>
</body>
</html>
