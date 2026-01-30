<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Grocery World</title>
    < style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            background-color: #f4f4f4;
        }
        header {
            background-color: #2e8b57;
            color: white;
            padding: 20px;
            text-align: center;
        }
        nav {
            background-color: #333;
            padding: 10px;
            text-align: center;
        }
        nav a {
            color: white;
            margin: 0 15px;
            text-decoration: none;
            font-weight: bold;
        }
        .container {
            padding: 20px;
        }
        .products {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
        }
        .card {
            background: white;
            padding: 15px;
            border-radius: 5px;
            text-align: center;
        }
        footer {
            background-color: #333;
            color: white;
            text-align: center;
            padding: 10px;
            margin-top: 20px;
        }
    </style>
</head>
<body>

<header>
    <h1>Grocery World</h1>
    <p>Your daily needs, fresh and affordable</p>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#">Products</a>
    <a href="#">About</a>
    <a href="#">Contact</a>
</nav>

<div class="container">
    <h2>Our Products</h2>
    <div class="products">
        <div class="card">
            <h3>Fresh Fruits</h3>
            <p>Apples, bananas, oranges & more</p>
        </div>
        <div class="card">
            <h3>Vegetables</h3>
            <p>Fresh and organic vegetables</p>
        </div>
        <div class="card">
            <h3>Dairy Products</h3>
            <p>Milk, cheese, butter</p>
        </div>
        <div class="card">
            <h3>Groceries</h3>
            <p>Rice, wheat, pulses</p>
        </div>
    </div>
</div>

<footer>
    <p>© 2026 Grocery World | All Rights Reserved</p>
</footer>

</body>
</html>
