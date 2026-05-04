# chomik-app
aplikacja o chomikach 
https://github.com/BartoszTraskowski/chomik-app/tree/main
<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<title>🐹 Chomiki App</title>

<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="theme-color" content="#a0522d">

<style>
body {
    font-family: Arial;
    text-align: center;
    background: #f5f5dc;
    margin: 0;
    padding: 20px;
}

h1 {
    color: #a0522d;
}

button {
    padding: 10px;
    margin: 5px;
    border: none;
    background: #a0522d;
    color: white;
    border-radius: 10px;
    cursor: pointer;
}

button:hover {
    background: #7a3d1f;
}

ul {
    list-style: none;
    padding: 0;
    font-size: 18px;
}
</style>
</head>

<body>

<h1>🐹 Świat chomików</h1>

<button onclick="dodaj('Syryjski')">Syryjski</button>
<button onclick="dodaj('Dżungarski')">Dżungarski</button>
<button onclick="dodaj('Roborowski')">Roborowski</button>

<h2>📊 Ranking:</h2>
<ul id="lista"></ul>

<script>
// ====== DANE ======
let dane = JSON.parse(localStorage.getItem("chomiki")) || {};

// ====== DODAJ ======
function dodaj(rasa){
    if(!dane[rasa]) dane[rasa] = 0;
    dane[rasa]++;
    zapisz();
    pokaz();
}

// ====== ZAPIS ======
function zapisz(){
    localStorage.setItem("chomiki", JSON.stringify(dane));
}

// ====== POKAŻ ======
function pokaz(){
    let ul = document.getElementById("lista");
    ul.innerHTML = "";

    for(let r in dane){
        ul.innerHTML += `<li>${r} ⭐ ${dane[r]}</li>`;
    }
}

// ====== PWA SERVICE WORKER ======
if ("serviceWorker" in navigator) {
    navigator.serviceWorker.register("data:application/javascript," + encodeURIComponent(`
        self.addEventListener('fetch', function(e){
            e.respondWith(fetch(e.request));
        });
    `));
}

// start
pokaz();
</script>

</body>
</html>
