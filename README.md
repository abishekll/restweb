# Ex.05 Complex Problem: Restaurant Website
## Date:2/12/2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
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
Publish the website in Localhost.

## PROGRAM:
```
home.html
<html>
<head>
    <title>STAR Restaurant</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>STAR Restaurant</h1>
    <p>Welcome to our Restaurant</p>
</header>

<nav>
    <a href="home.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="contact.html">Contact</a>
    <a href="admin.html">Admin</a>
</nav>

<div class="home">
    <h2>Welcome to STAR Restaurant</h2>
    <p>Enjoy delicious food with your family and friends.</p>
    <p>We serve fresh and tasty food every day.</p>

    <img src="static/restaurant.jpg"
         width="400" alt="Restaurant">

    <h3>Good Food, Good Mood!</h3>
</div>

<footer>
    <p>Copyright © 2026 STAR Restaurant</p>
</footer>

</body>
</html>

menu.html
<html>
<head>
    <title>STAR Restaurant Menu</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>STAR Restaurant</h1>
    <h2>Our Food Menu</h2>
</header>

<nav>
    <a href="home.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="contact.html">Contact</a>
    <a href="admin.html">Admin</a>
</nav>

<div class="content">
    <h2>Our Delicious Foods</h2>

    <div class="food">
        <img src="static/idly.jpg" alt="Idly">
        <h3>Idly</h3>
        <p>Price: ₹30</p>
    </div>

    <div class="food">
        <img src="static/dosa.jpg" alt="Dosa">
        <h3>Dosa</h3>
        <p>Price: ₹50</p>
    </div>
    <div class="food">
        <img src="static/samosa.jpg" alt="samosa">
        <h3>samosa</h3>
        <p>Price: ₹15</p>
    </div>

    <div class="food">
        <img src="static/poori.jpg" alt="Poori">
        <h3>Poori</h3>
        <p>Price: ₹60</p>
    </div>

    <div class="food">
        <img src="static/veg.jpg" alt="Veg Meals">
        <h3>Veg Meals</h3>
        <p>Price: ₹120</p>
    </div>

    <div class="food">
        <img src="static/chicken_biriyani.jpg" alt="Chicken Biryani" width="400">
        <h3>Chicken Biryani</h3>
        <p>Price: ₹180</p>
    </div>

    <div class="food">
        <img src="static/cold_coffee.jpg" alt="Cold Coffee">
        <h3>Cold Coffee</h3>
        <p>Price: ₹70</p>
    </div>
    <div class="food">
        <img src="static/orange_juice.jpg" alt="orange_juice">
        <h3>orange_juice</h3>
        <p>Price: ₹50</p>
    </div>

</div>

<footer>
    <p>Copyright © 2026 STAR Restaurant</p>
</footer>

</body>
</html>

contact.html
<html>
<head>
    <title>Contact Us</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

<header>
    <h1>Contact Us</h1>
</header>

<nav>
    <a href="home.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="contact.html">Contact</a>
    <a href="admin.html">Admin</a>
</nav>

<div class="content">
    <h2>DETAILS</h2>

    <form>
        <label>Name:</label><br>
        <input type="text" placeholder="L.ABISHEK">
        <br><br>

        <label>EmailID:</label><br>
        <input type="email ID" placeholder="starrestaruant@gmail.com">
        <br><br>

        <label>Message:</label><br>
        <textarea placeholder="3/3222, anna nagar, chennai-26"></textarea>
        <br><br>

        <button type="submit">Submit</button>
    </form>

    <h3>Restaurant Details</h3>
    <p>Phone: 9876543210</p>
    <p>Email: STARrestaurant@gmail.com</p>
    <p>Location: Chennai</p>
</div>

<footer>
    <p>Thank You for Visiting!</p>
</footer>

</body>
</html>

admin.html
<html>
<head>
    <title>STAR Restaurant - Admin Panel</title>
    <link rel="stylesheet" href="static/style.css">
</head>
<body>

<header>
    <h1>STAR Restaurant</h1>
    <h2>Admin Panel</h2>
</header>

<nav>
    <a href="home.html">Home</a>
    <a href="menu.html">Menu</a>
    <a href="contact.html">Contact</a>
    <a href="admin.html">Admin</a>
</nav>

<div class="content">
    <h2>STAR Restaurant Team</h2>

    <div class="team">

        <div class="member">
            <img src="static/ABISHEK.jpeg" alt="CEO">
            <h3>CEO</h3>
            <p>ABISHEK</p>
        </div>

        <div class="member">
            <img src="static/manger.jpeg" alt="Manager">
            <h3>Manager</h3>
            <p>SUNDER PICHAI</p>
        </div>

        <div class="member">
            <img src="static/thala.jpeg" alt="Head Chef">
            <h3>Head Chef</h3>
            <p>THALA</p>
            <p>Head Chef</p>
        </div>

        <div class="member">
            <img src="static/guest.jpeg" alt="Celebrity Guest">
            <h3>Celebrity Guest</h3>
            <p>THALAPATHY</p>
            <p>Visited STAR Restaurant</p>
        </div>

    </div>
</div>

<footer>
    <p>Copyright © 2026 STAR Restaurant</p>
</footer>

</body>
</html>


style.css



body {
    font-family: Arial;
    margin: 0;
    background-color: #f5f5f5;
}



header {
    background-color: brown;
    color: white;
    text-align: center;
    padding: 20px;
}



nav {
    background-color: black;
    text-align: center;
    padding: 15px;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 15px;
}



.home {
    text-align: center;
    padding: 30px;
}


.content {
    background-color: white;
    width: 60%;
    margin: 30px auto;
    padding: 25px;
    text-align: center;
}



input, textarea {
    width: 70%;
    padding: 10px;
    border: 1px solid gray;
}

textarea {
    height: 80px;
}



button {
    background-color: brown;
    color: white;
    padding: 10px 25px;
    border: none;
    cursor: pointer;
}



footer {
    background-color: black;
    color: white;
    text-align: center;
    padding: 10px;
    margin-top: 30px;
}




.team {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 20px;
    margin-top: 30px;
}

.member {
    background-color: #fff0e6;
    width: 200px;
    padding: 15px;
    border: 1px solid brown;
    border-radius: 10px;
    text-align: center;
}

.member img {
    width: 150px;
    height: 150px;
    border-radius: 50%;
    object-fit: cover;
}

.member h3 {
    color: brown;
}

.member p {
    font-size: 14px;
}

```
## OUTPUT:

![alt text](<Screenshot 2026-12-02 135601.png>)
![alt text](<Screenshot 2026-12-02 135615.png>)
![alt text](<Screenshot 2026-12-02 135626.png>)
![alt text](<Screenshot 2026-12-03 190108.png>)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
