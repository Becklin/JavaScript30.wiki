# Takeaway
* we can't directly draw on canvas element, we draw something called `context`

const canvas = document.querySelector("#draw");
const ctx = canvas.getContext("2d");
canvas.height = window.innerHeight;
canvas.width = window.innerWidth;

ctx.strokeStyle = "blue";
ctx.lineCap = "round";
ctx.lineJoin = "round";

let isDrawing = false;
let lastX = 0; // used to record and track mouse location
let lastY = 0;

function draw(e) {
	
        if(!isDrawing) return; // mouse is up

	ctx.beginPath(); // start to draw

	ctx.moveTo(lastX, lastY); // where to start

	ctx.lineTo(e.offsetX, e.offsetY); // where to end

	ctx.stroke();

	ctx.lineWidth = 100;

	[lastX, lastY] = [e.offsetX, e.offsetY]; // one line to assign multiple value trick
}