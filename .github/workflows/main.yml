<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MR. Niaz AI Studio</title>
<link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">
<style>
body{
background: linear-gradient(to right,#0f2027,#203a43,#2c5364);
color:white;
}
</style>
</head>

<body>

<!-- Header -->
<header class="flex justify-between p-6">
<h1 class="text-2xl font-bold text-blue-400">MR. Niaz AI Studio</h1>
<nav>
<a href="#" class="px-3">Home</a>
<a href="#" class="px-3">Create</a>
<a href="#" class="px-3">AI Tools</a>
<a href="#" class="px-3">Login</a>
</nav>
</header>

<!-- Hero Section -->
<section class="text-center mt-20">
<h2 class="text-4xl font-bold">Create Stunning AI Videos in Seconds</h2>
<p class="mt-4 text-gray-300">Text to Video | Image to Video | AI Voice | Auto Subtitle</p>

<div class="mt-8">
<button onclick="showGenerator()" class="bg-blue-500 px-6 py-3 rounded-lg hover:bg-blue-700">
Start Creating
</button>
</div>
</section>

<!-- Generator Section -->
<section id="generator" class="hidden text-center mt-16">
<h3 class="text-2xl mb-4">Text to Video Generator</h3>

<input id="prompt" type="text" placeholder="Write your video idea..."
class="w-1/2 p-3 rounded text-black">

<br><br>

<button onclick="generateVideo()" 
class="bg-green-500 px-6 py-3 rounded-lg hover:bg-green-700">
Generate Video
</button>

<div id="result" class="mt-8"></div>

</section>

<script>
function showGenerator(){
document.getElementById("generator").classList.remove("hidden");
}

function generateVideo(){
let prompt = document.getElementById("prompt").value;

if(prompt === ""){
alert("Please write something!");
return;
}

document.getElementById("result").innerHTML =
"<p class='text-yellow-400'>Generating AI Video for: "+prompt+"...</p>" +
"<br><video controls width='500'>" +
"<source src='sample.mp4' type='video/mp4'>" +
"</video>";
}
</script>

</body>
</html>
