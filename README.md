# Ex.05 Restaurant Website
# Date:04.11.2026
# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Spice & Flame Restaurant</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <div class="logo">Spice & Flame</div>
        <nav>
            <a href="#home">Home</a>
            <a href="#menu">Menu</a>
            <a href="#services">Services</a>
            <a href="#contact">Contact</a>
        </nav>
    </header>

    <section id="home" class="hero">
        <h1>Authentic Flavors, Unforgettable Experience</h1>
        <p>Freshly prepared traditional and contemporary dishes served daily.</p>
        <a href="#menu" class="btn">Explore Menu</a>
    </section>

    <section id="menu" class="container">
        <h2>Our Popular Menu</h2>
        <div class="grid">
            <div class="card">
                <h3>Butter Chicken</h3>
                <p>Tender chicken simmered in a rich, creamy tomato gravy.</p>
                <span class="price">₹320</span>
            </div>
            <div class="card">
                <h3>Paneer Tikka</h3>
                <p>Marinated cottage cheese cubes grilled to perfection in a tandoor.</p>
                <span class="price">₹260</span>
            </div>
            <div class="card">
                <h3>Masala Dosa</h3>
                <p>Crispy golden crepe stuffed with spiced potato masala and chutneys.</p>
                <span class="price">₹140</span>
            </div>
        </div>
    </section>

    <section id="services" class="container dark-bg">
        <h2>Our Services</h2>
        <div class="grid">
            <div class="service-box">
                <h3>Fine Dine-In</h3>
                <p>Comfortable family seating with warm ambiance and quick service.</p>
            </div>
            <div class="service-box">
                <h3>Express Takeaway</h3>
                <p>Hygienically packed hot meals ready for quick pickup.</p>
            </div>
            <div class="service-box">
                <h3>Event Catering</h3>
                <p>Customized menu packages for weddings, parties, and corporate events.</p>
            </div>
        </div>
    </section>

    <footer id="contact">
        <p>123 Main Road, Anna Nagar | Open: 11:00 AM – 11:00 PM | Phone: +91 98765 43210</p>
        <p>&copy; 2026 Spice & Flame Restaurant. All rights reserved.</p>
    </footer>

</body>
</html>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body {
    background-color: #fdfaf6;
    color: #2c1e16;
    line-height: 1.6;
}

header {
    background-color: #2c1e16;
    color: #f4b41a;
    padding: 15px 50px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

.logo {
    font-size: 24px;
    font-weight: bold;
}

nav a {
    color: #ffffff;
    text-decoration: none;
    margin-left: 25px;
    font-weight: 500;
}

nav a:hover {
    color: #f4b41a;
}

.hero {
    background: linear-gradient(rgba(44, 30, 22, 0.8), rgba(44, 30, 22, 0.8)), #4a2c18;
    color: #ffffff;
    text-align: center;
    padding: 90px 20px;
}

.hero h1 {
    font-size: 38px;
    color: #f4b41a;
    margin-bottom: 10px;
}

.btn {
    display: inline-block;
    margin-top: 20px;
    padding: 10px 25px;
    background-color: #f4b41a;
    color: #2c1e16;
    text-decoration: none;
    font-weight: bold;
    border-radius: 5px;
}

.container {
    padding: 50px;
    text-align: center;
}

.container h2 {
    font-size: 28px;
    margin-bottom: 30px;
    color: #2c1e16;
}

.dark-bg {
    background-color: #f3ece1;
}

.grid {
    display: flex;
    justify-content: center;
    gap: 25px;
    flex-wrap: wrap;
}

.card, .service-box {
    background: #ffffff;
    border: 1px solid #e0d5c5;
    border-radius: 8px;
    padding: 25px;
    width: 280px;
    box-shadow: 0 4px 8px rgba(0, 0, 0, 0.05);
}

.card h3, .service-box h3 {
    color: #8b3a1e;
    margin-bottom: 10px;
}

.price {
    display: block;
    margin-top: 15px;
    font-size: 18px;
    font-weight: bold;
    color: #2c1e16;
}

footer {
    background-color: #2c1e16;
    color: #cccccc;
    text-align: center;
    padding: 20px;
    font-size: 14px;
}

```
# OUTPUT:
<img width="820" height="442" alt="Screenshot 2026-12-19 133132" src="https://github.com/user-attachments/assets/df527e69-0951-4698-9834-80ca0af206f5" />


# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
