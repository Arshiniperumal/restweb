# Ex.07 Restaurant Website
## Date:03.12.2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:S
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:
'''

<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>11:11 Restaurant</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            background-color: #fff8ed;
            color: #333;
        }

        header {
            background-color: #493323;
            color: white;
            padding: 20px;
            text-align: center;
        }

        nav {
            background-color: #29221d;
            text-align: center;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 0 15px;
            padding: 12px;
            display: inline-block;
        }

        nav a:hover {
            background-color: #e99b42;
            color: black;
        }

        section {
            padding: 40px;
            text-align: center;
        }

        h2 {
            color: #a65320;
            font-style: italic;
        }

        .menu-grid, .team-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
            max-width: 1000px;
            margin: 20px auto;
        }

        .card {
            background-color: white;
            padding: 15px;
            border-radius: 12px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.15);
            color: #8b4513;
            font-style: italic;
        }

        .card img {
            width: 150px;
            height: 120px;
            object-fit: cover;
            border-radius: 12px;
        }

        .home-img {
            width: 80%;
            max-width: 900px;
            border-radius: 15px;
        }

        .contact-container {
            max-width: 800px;
            margin: auto;
            text-align: left;
            padding: 25px;
            background-color: white;
            border-radius: 12px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        }

        .contact-container p {
            font-size: 18px;
            margin: 15px 0;
        }

        .contact-container b {
            color: #8b4513;
        }

        footer {
            background-color: #29221d;
            color: white;
            text-align: center;
            padding: 15px;
        }

        html {
            scroll-behavior: smooth;
        }
    </style>
</head>

<body>

<header id="home">
    <h1>11:11 Restaurant</h1>
    <p>Every Bite Tells a Story</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#menu">Menu</a>
    <a href="#admin">Administration</a>
    <a href="#contact">Contact Us</a>
</nav>

<!-- HOME SECTION -->

<section>
    <img src="restaurant.png" class="home-img"
    alt="11:11 Restaurant">

    <h2>Welcome to 11:11</h2>

    <p>Enjoy delicious food, amazing taste and a
    wonderful dining experience with us.</p>
</section>

<!-- MENU SECTION -->

<section id="menu">
    <h2>Our Special Menu</h2>

    <div class="menu-grid">

        <div class="card">
            <img src="burger.png" alt="Burger">
            <p>Cheese Burger - ₹180</p>
        </div>

        <div class="card">
            <img src="pizza.png" alt="Pizza">
            <p>Veg Pizza - ₹250</p>
        </div>

        <div class="card">
            <img src="biryani.png" alt="Biryani">
            <p>Chicken Biryani - ₹220</p>
        </div>

        <div class="card">
            <img src="noodles.png" alt="Noodles">
            <p>Chicken Noodles - ₹190</p>
        </div>

        <div class="card">
            <img src="pasta.png" alt="Pasta">
            <p>White Sauce Pasta - ₹200</p>
        </div>

        <div class="card">
            <img src="friedrice.png" alt="Fried Rice">
            <p>Veg Fried Rice - ₹150</p>
        </div>

        <div class="card">
            <img src="sandwich.png" alt="Sandwich">
            <p>Club Sandwich - ₹130</p>
        </div>

        <div class="card">
            <img src="icecream.png" alt="Ice Cream">
            <p>Chocolate Ice Cream - ₹90</p>
        </div>

        <div class="card">
            <img src="juice.png" alt="Juice">
            <p>Fresh Fruit Juice - ₹80</p>
        </div>

    </div>
</section>

<!-- ADMINISTRATION SECTION -->

<section id="admin">
    <h2>Meet Our Team</h2>

    <div class="team-grid">

        <div class="card">
            <img src="chef.png" alt="Chef">
            <p>Mr. Arun - Head Chef</p>
        </div>

        <div class="card">
            <img src="manager.png" alt="Manager">
            <p>Ms. Priya - Restaurant Manager</p>
        </div>

        <div class="card">
            <img src="staff.png" alt="Staff">
            <p>Mr. Rahul - Service Manager</p>
        </div>

    </div>
</section>

<!-- CONTACT SECTION -->

<section id="contact">
    <div class="contact-container">

        <h2>Contact Us</h2>

        <p><b>Address:</b> 25, T Nagar, Chennai,
        Tamil Nadu - 600017</p>

        <p><b>Phone:</b> +91 9876543210</p>

        <p><b>Email:</b> info@1111restaurant.com</p>

        <p><b>Opening Hours:</b> Monday - Sunday</p>

        <p><b>Timings:</b> 11:00 AM - 11:00 PM</p>

    </div>
</section>

<footer>
    © Designed by 11:11 Restaurant
</footer>

</body>
</html>
'''
## OUTPUT:

![alt text](<Screenshot 2026-12-03 110158.png>)
![alt text](<Screenshot 2026-12-03 110215.png>)
![alt text](<Screenshot 2026-12-03 110229.png>)
![alt text](<Screenshot 2026-12-03 110240.png>)


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
