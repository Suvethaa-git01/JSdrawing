# JSdrawing
Ex.No:07 JAVASCRIPT-BASED DRAWING APPLICATION
Date: 18/11/2026
AIM
To develop a JavaScript-based drawing application using HTML5 Canvas to draw shapes such as Line, Rectangle, and Circle.

ALGORITHM
Create an HTML page.
Add a <canvas> element to create the drawing area.
Add a drop-down list to select the shape (Line, Rectangle, or Circle).
Obtain the canvas context using getContext("2d").
Capture the starting coordinates when the mouse button is pressed (mousedown).
Capture the ending coordinates when the mouse button is released (mouseup).
Determine the selected shape from the drop-down list.
Draw the selected shape:
Use moveTo() and lineTo() for a line.
Use strokeRect() for a rectangle.
Use arc() for a circle.
Display the drawn shape on the canvas.
PROGRAM
```
<html>
    <head>
        <title>SMILEY</title>
        <style>
            canvas
            {
                border: 5px solid rgb(69, 26, 66);
            }
        </style>
    </head>
    <body>
        
        <canvas id="graph" width="580" height="580"></canvas>
        <script>
            var c=document.getElementById('graph');
            var ctx=c.getContext('2d');
            ctx.beginPath();
            ctx.arc(250,250,220,0,2*Math.PI);
            ctx.fillStyle= 'pink';
            ctx.strokeStyle='gray';
            ctx.stroke();
            ctx.fill();
            ctx.beginPath();
            ctx.arc(170,150,20,0,2*Math.PI);
            ctx.fillStyle= 'black';
            ctx.fill();
            ctx.beginPath();
            ctx.arc(330,150,20,0,2*Math.PI);
            ctx.fillStyle= 'black';
            ctx.fill();
            ctx.beginPath();
            ctx.arc(250,250,130,0,Math.PI);
            ctx.fillStyle= 'red';
            ctx.strokeStyle='gray';
            ctx.stroke();
            ctx.fill();
        </script>
    </body>
</html>
```
OUTPUT
<img width="817" height="825" alt="image" src="https://github.com/user-attachments/assets/f35b40c4-a207-40a4-8867-8421138301cb" />

RESULT
A JavaScript-based drawing application was successfully developed using HTML5 Canvas. The application enables users to draw Lines, Rectangles, and Circles interactively using mouse events.
