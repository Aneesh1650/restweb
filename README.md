# Ex.05 Complex Problem: Restaurant Website
## Date:13/12/2026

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

### `index.html` (Home Page)
```html
<!DOCTYPE html>
<html>
<head>
    <title>Home - Little Lemon Restaurant</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <img src="logo.png" alt="Little Lemon Logo" class="logo">
        <h1>LITTLE LEMON</h1>
    </header>

    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <div class="banner">
        <h2>30% Off This Weekend</h2>
        <p>Experience the authentic taste of Little Lemon with 30% off on all dine-in orders this Saturday and Sunday. Handcrafted recipes made with fresh, locally sourced ingredients.</p>
    </div>

    <div class="row">
        <div class="card">
            <h3>Our New Menu</h3>
            <img src="menu.jpg" alt="Our New Menu">
            <p>Explore our newly introduced Mediterranean-inspired dishes featuring fresh seafood, citrus-marinated meats, and house-made pasta crafted daily.</p>
            <a href="menu.html">See our new menu</a>
        </div>

        <div class="card">
            <h3>Book a table</h3>
            <img src="table.jpg" alt="Book a Table">
            <p>Reserve your spot for an unforgettable dining experience. Whether celebrating a special occasion or enjoying a family meal, we look forward to hosting you.</p>
            <a href="contact.html">Book your table now</a>
        </div>

        <div class="card">
            <h3>Opening Hours</h3>
            <img src="chef.jpg" alt="Opening Hours">
            <p>We are open throughout the week to satisfy your cravings. Come join us for lunch, dinner, or weekend specials.</p>
            <p>Mon - Fri: 2pm - 10pm<br>Sat: 2pm - 11pm<br>Sun: 2pm - 9pm</p>
        </div>
    </div>

    <footer>
        <p>Designed and Developed by ANEESH R (26019673)</p>
    </footer>
</body>
</html>
```

### `menu.html` (Menu Page - 12 Items)
```html
<!DOCTYPE html>
<html>
<head>
    <title>Menu - Little Lemon Restaurant</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>LITTLE LEMON - MENU</h1>
    </header>

    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <div class="grid">
        <div class="item"><img src="food1.jpg"><h4>1. Greek Salad - $12</h4></div>
        <div class="item"><img src="food2.jpg"><h4>2. Bruschetta - $9</h4></div>
        <div class="item"><img src="food3.jpg"><h4>3. Grilled Fish - $18</h4></div>
        <div class="item"><img src="food4.jpg"><h4>4. Lemon Herb Chicken - $16</h4></div>
        <div class="item"><img src="food5.jpg"><h4>5. Pasta Alfredo - $14</h4></div>
        <div class="item"><img src="food6.jpg"><h4>6. Margherita Pizza - $13</h4></div>
        <div class="item"><img src="food7.jpg"><h4>7. Chicken Shawarma - $11</h4></div>
        <div class="item"><img src="food8.jpg"><h4>8. Falafel Wrap - $10</h4></div>
        <div class="item"><img src="food9.jpg"><h4>9. Garlic Prawns - $19</h4></div>
        <div class="item"><img src="food10.jpg"><h4>10. Hummus & Pita - $8</h4></div>
        <div class="item"><img src="food11.jpg"><h4>11. Lemon Dessert - $7</h4></div>
        <div class="item"><img src="food12.jpg"><h4>12. Mint Lemonade - $5</h4></div>
    </div>

    <footer>
        <p>Designed and Developed by ANEESH R (26019673)</p>
    </footer>
</body>
</html>
```

### `administration.html` (Administration Page - 6 People)
```html
<!DOCTYPE html>
<html>
<head>
    <title>Administration - Little Lemon Restaurant</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>LITTLE LEMON - ADMINISTRATION</h1>
    </header>

    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <div class="grid">
        <div class="item"><img src="admin1.jpg"><h4>Aneesh R</h4><p>CEO & Founder</p></div>
        <div class="item"><img src="admin2.jpg"><h4>Karthik S</h4><p>Executive Head Chef</p></div>
        <div class="item"><img src="admin3.jpg"><h4>Priya M</h4><p>Operations Manager</p></div>
        <div class="item"><img src="admin4.jpg"><h4>Vignesh K</h4><p>Sous Chef</p></div>
        <div class="item"><img src="admin5.jpg"><h4>Divya R</h4><p>Customer Relations Head</p></div>
        <div class="item"><img src="admin6.jpg"><h4>Rohan P</h4><p>Finance Manager</p></div>
    </div>

    <footer>
        <p>Designed and Developed by ANEESH R (26019673)</p>
    </footer>
</body>
</html>
```

### `contact.html` (Contact Us Page)
```html
<!DOCTYPE html>
<html>
<head>
    <title>Contact Us - Little Lemon Restaurant</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>LITTLE LEMON - CONTACT US</h1>
    </header>

    <nav>
        <a href="index.html">Home</a>
        <a href="menu.html">Menu</a>
        <a href="administration.html">Administration</a>
        <a href="contact.html">Contact Us</a>
    </nav>

    <div class="contact-box">
        <h2>Get In Touch</h2>
        <p><b>Address:</b> No. 45, Anna Salai, Chennai, Tamil Nadu - 600002</p>
        <p><b>Phone:</b> +91 98765 43210</p>
        <p><b>Email:</b> contact@littlelemon.com</p>
    </div>

    <footer>
        <p>Designed and Developed by ANEESH R (26019673)</p>
    </footer>
</body>
</html>
```

### `style.css`
```css
body {
    font-family: Arial, sans-serif;
    background-color: #f9f7f2;
    margin: 0;
    padding: 0 40px;
}

header {
    text-align: center;
    color: #1b3c1e;
    padding: 20px 0;
}

.logo {
    width: 60px;
}

nav {
    background-color: #1b3c1e;
    border-radius: 12px;
    padding: 12px;
    display: flex;
    justify-content: space-around;
}

nav a {
    color: white;
    text-decoration: none;
    font-weight: bold;
    font-size: 18px;
}

.banner {
    background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), url('banner.jpg');
    background-size: cover;
    color: white;
    padding: 35px;
    border-radius: 15px;
    margin: 20px 0;
}

.row {
    display: flex;
    gap: 20px;
}

.card {
    background-color: #efe6dc;
    padding: 20px;
    border-radius: 15px;
    flex: 1;
}

.card img {
    width: 100%;
    height: 180px;
    object-fit: cover;
}

.grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 20px;
    margin: 25px 0;
}

.item {
    background-color: #efe6dc;
    padding: 15px;
    border-radius: 12px;
    text-align: center;
}

.item img {
    width: 100%;
    height: 150px;
    object-fit: cover;
    border-radius: 8px;
}

.contact-box {
    background-color: #efe6dc;
    padding: 30px;
    border-radius: 15px;
    margin: 30px auto;
    width: 50%;
    text-align: center;
}

footer {
    text-align: center;
    padding: 20px;
    margin-top: 20px;
    border-top: 2px solid #1b3c1e;
    color: #1b3c1e;
    font-weight: bold;
}
```


## OUTPUT:
<img width="2688" height="1512" alt="FWAD EXP 5" src="https://github.com/user-attachments/assets/9ecd963b-f5bb-4750-b127-495466b77a66" />


## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
