<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Button with Animation</title>
<style>
#myButton {
padding: 15px 30px;
background-color: #4CAF50;
color: white;
border: none;
border-radius: 10px;
font-size: 18px;
cursor: pointer;
transition: transform 0.3s, opacity 0.3s;
}

#myButton.animate {
transform: scale(0.9);
opacity: 0.5;
}
</style>
</head>
<body>

<button id="myButton">Click here</button>

<script>
const button = document.getElementById('myButton');

button.addEventListener('click', () => {
button.classList.add('animate');

setTimeout(() => {
window.location.href = 'https://google.com'; //Your link here
}, 300);
});
</script>

</body>
</html>
