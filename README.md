<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Character AI Tool</title>
</head>

<body style="font-family:Arial;background:#111;color:#fff;padding:16px">

<h2>Character Sheet AI</h2>

<input type="file" id="file" />
<button onclick="run()">Analyze</button>

<img id="img" style="width:100%;margin-top:10px"/>
<pre id="out">Result...</pre>

<script>
let base64 = "";

document.getElementById("file").onchange = function(e){
  const reader = new FileReader();
  reader.onload = function(){
    base64 = reader.result;
    document.getElementById("img").src = base64;
  };
  reader.readAsDataURL(e.target.files[0]);
};

async function run(){
  document.getElementById("out").innerText = "Loading...";

  const res = await fetch("/api/analyze", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ image: base64 })
  });

  const data = await res.json();
  document.getElementById("out").innerText = JSON.stringify(data, null, 2);
}
</script>

</body>
</html>
