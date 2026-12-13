# Ex:.03 Design a Website for Server Side Processing
## Date:

## AIM:
 To design a website to calculate the power of a lamp filament in an incandescent bulb in the server side. 


## FORMULA:
P = I<sup>2</sup>R
<br> P --> Power (in watts)
<br> I --> Intensity
<br> R --> Resistance

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Create python programs for views and urls to perform server side processing.

### Step 5:
Create a HTML file to implement form based input and output.

### Step 6:
Publish the website in the given URL.

## PROGRAM :
```python

<!DOCTYPE html>
<html>
<head>
    <title>Cylinder Area Calculator</title>

    <style>
        body {
            background: linear-gradient(135deg, #8e44ad, #3498db);
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
        }

        .container {
            background: white;
            width: 450px;
            padding: 35px;
            border-radius: 25px;
            text-align: center;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
        }

        h1 {
            color: #8e44ad;
            font-size: 30px;
            margin-bottom: 30px;
        }

        label {
            display: block;
            text-align: left;
            margin: 15px 0 8px;
            color: #333;
            font-size: 18px;
            font-weight: bold;
        }

        input {
            width: 90%;
            padding: 12px;
            border: 2px solid #c39bd3;
            border-radius: 10px;
            font-size: 17px;
            outline: none;
        }

        input:focus {
            border-color: #8e44ad;
        }

        button {
            background: linear-gradient(90deg, #8e44ad, #e84393);
            color: white;
            border: none;
            padding: 13px 35px;
            margin: 25px 0;
            border-radius: 25px;
            font-size: 18px;
            cursor: pointer;
        }

        button:hover {
            transform: scale(1.05);
        }

        .result {
            background: #f4ecf7;
            padding: 15px;
            border-radius: 12px;
            color: #8e44ad;
            font-size: 21px;
            font-weight: bold;
        }

        .formula {
            color: #777;
            font-size: 15px;
            margin-top: 20px;
        }
    </style>
</head>

<body>

    <div class="container">

        <h1>🌸 Cylinder Area Calculator</h1>

        <label>Radius (m)</label>
        <input type="number" id="radius" value="4">

        <label>Height (m)</label>
        <input type="number" id="height" value="5">

        <br>

        <button onclick="calculateArea()">Calculate Area</button>

        <div class="result">
            Total Area: <span id="area">0.00</span> m²
        </div>

        <p class="formula">
            Formula: 2 × π × r × (r + h)
        </p>

    </div>

    <script>
        function calculateArea() {

            let r = parseFloat(document.getElementById("radius").value);
            let h = parseFloat(document.getElementById("height").value);

            if (isNaN(r) || isNaN(h) || r <= 0 || h <= 0) {
                alert("Please enter valid values!");
                return;
            }

            let area = 2 * 3.14 * r * (r + h);

            document.getElementById("area").innerHTML =
                area.toFixed(2);
        }
    </script>

</body>
</html>
```

## SERVER SIDE PROCESSING:


## HOMEPAGE:

<img width="1776" height="810" alt="Screenshot 2026-12-13 194621" src="https://github.com/user-attachments/assets/c97c61c6-74e8-49a6-93cb-e50dd62f359c" />

## RESULT:
The program for performing server side processing is completed successfully.
