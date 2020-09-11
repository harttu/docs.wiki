### Basic skeleton
```html
<!DOCTYPE html>
<html>
<body>

<canvas id="myCanvas" width="200" height="100" style="border:1px solid #d3d3d3;">
Your browser does not support the HTML canvas tag.</canvas>

<script>
var c = document.getElementById("myCanvas");
var ctx = c.getContext("2d");
ctx.beginPath();
ctx.arc(95,50,40,0,2*Math.PI);
ctx.stroke();
</script> 

</body>
</html>
```
Draw line
```javascript
ctx.moveTo(0, 0);
ctx.lineTo(200, 100);
ctx.stroke();
```
Insert text
```javascript
ctx.font = "30px Arial";
ctx.fillText("Hello World", 10, 50);
```
Display image
```javascript
var img = document.getElementById("scream");
ctx.drawImage(img,10,10);
```
Fill rect
```javascript
ctx.fillStyle = "#FF0000";
ctx.fillRect(20, 20, 150, 100);
```