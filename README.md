# Ex.05 Complex Problem: Restaurant Website
## Date:05-12-2026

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
index.html

<html>
    <head>
        <title>Sindhu Restaurant</title>
        <link rel="stylesheet" href="shop.css">
    </head>

    <body>
        <br><br><br>

        <h1 class="rus">SINDHU RESTAURANT</h1>

        <h2 class="rus">Taste the Happiness in Every Bite!</h2>

        <h3 class="rus">We Prepare Best, Serve Fresh!</h3>

        <img src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=1000"
        class="rest">

        <div class="header">
            <div class="head-child1">
                <a href="shop.html">Home</a>
            </div>

            <div class="head-child2">
                <a href="menu.html">Menu</a>
            </div>

            <div class="head-child3">
                <a href="admin.html">Administration</a>
            </div>

            <div class="head-child4">
                <a href="contact.html">Contact</a>
            </div>
        </div>

        <p class="description">
            Welcome to Sindhu Restaurant!
            Enjoy delicious Chicken Biryani, Fried Rice,
            Noodles, Pizza, Burger, Pasta and Milkshakes.
            We serve tasty food with love and care.
        </p>

        <footer>
            <p>Designed by Shejashri</p>
            <a href="index.html">Home</a>
        </footer>
    </body>
</html>

shop.css


.header
{
    display: flex;
    border: 2px solid #783d20;
    padding: 12px;
    background-color: #8b451f;
    position: fixed;
    width: 100%;
    top: 0;
    left: 0;
    justify-content: space-evenly;
}

footer
{
    position: fixed;
    bottom: 0;
    background: #8b451f;
    color: white;
    width: 100%;
    left: 0;
    text-align: center;
    padding: 10px;
}

body
{
    background: linear-gradient(-45deg, #fff1df, #d9a06d, #f5d6b5);
    text-align: center;
}

a
{
    text-decoration: none;
    color: white;
    font-weight: bold;
}

.head-child1, .head-child2,
.head-child3, .head-child4
{
    background-color: #b96836;
    padding: 8px;
    border-radius: 5px;
}

.rus
{
    color: #783d20;
}

.rest
{
    width: 65%;
    height: 350px;
    object-fit: cover;
    border-radius: 15px;
}

.description
{
    font-size: 20px;
    color: #5a2e1b;
    margin: 25px;
    padding-bottom: 40px;
}

menu.html


<html>
    <head>
        <title>Sindhu Food Menu</title>
        <link rel="stylesheet" href="menu.css">
    </head>

    <body>

        <br><br><br>

        <h1 class="menu">SINDHU FOOD MENU</h1>

        <div class="header">
            <div class="head-child1">
                <a href="shop.html">Home</a>
            </div>

            <div class="head-child2">
                <a href="menu.html">Menu</a>
            </div>

            <div class="head-child3">
                <a href="admin.html">Administration</a>
            </div>

            <div class="head-child4">
                <a href="contact.html">Contact</a>
            </div>
        </div>

        <div class="parent-card">

            <div class="card">
                <div class="card-child1">
                    <img src="https://images.unsplash.com/photo-1563379091339-03246963d96c?w=500" class="img">
                </div>
                <div class="card-child2">
                    <h3>Chicken Biryani</h3>
                </div>
                <div class="card-child3">
                    <h3>Rs.220</h3>
                </div>
            </div>

            <div class="card">
                <div class="card-child1">
                    <img src="https://images.unsplash.com/photo-1603133872878-684f208fb84b?w=500" class="img">
                </div>
                <div class="card-child2">
                    <h3>Chicken Fried Rice</h3>
                </div>
                <div class="card-child3">
                    <h3>Rs.180</h3>
                </div>
            </div>

            <div class="card">
                <div class="card-child1">
                    <img src="https://images.unsplash.com/photo-1569718212165-3a8278d5f624?w=500" class="img">
                </div>
                <div class="card-child2">
                    <h3>Chicken Noodles</h3>
                </div>
                <div class="card-child3">
                    <h3>Rs.170</h3>
                </div>
            </div>

            <div class="card">
                <div class="card-child1">
                    <img src="https://images.unsplash.com/photo-1572490122747-3968b75cc699?w=500" class="img">
                </div>
                <div class="card-child2">
                    <h3>Oreo Milkshake</h3>
                </div>
                <div class="card-child3">
                    <h3>Rs.130</h3>
                </div>
            </div>

            <div class="card">
                <div class="card-child1">
                    <img src="https://images.unsplash.com/photo-1577805947697-89e18249d767?w=500" class="img">
                </div>
                <div class="card-child2">
                    <h3>Butterscotch Milkshake</h3>
                </div>
                <div class="card-child3">
                    <h3>Rs.120</h3>
                </div>
            </div>

            <div class="card">
                <div class="card-child1">
                    <img src="https://images.unsplash.com/photo-1579954115545-a95591f28bfc?w=500" class="img">
                </div>
                <div class="card-child2">
                    <h3>Vanilla Milkshake</h3>
                </div>
                <div class="card-child3">
                    <h3>Rs.110</h3>
                </div>
            </div>

            <div class="card">
                <div class="card-child1">
                    <img src="https://images.unsplash.com/photo-1473093295043-cdd812d0e601?w=500" class="img">
                </div>
                <div class="card-child2">
                    <h3>White Sauce Pasta</h3>
                </div>
                <div class="card-child3">
                    <h3>Rs.190</h3>
                </div>
            </div>

            <div class="card">
                <div class="card-child1">
                    <img src="https://images.unsplash.com/photo-1571407970349-bc81e7e96d47?w=500" class="img">
                </div>
                <div class="card-child2">
                    <h3>Cheese Pizza</h3>
                </div>
                <div class="card-child3">
                    <h3>Rs.250</h3>
                </div>
            </div>

            <div class="card">
                <div class="card-child1">
                    <img src="https://images.unsplash.com/photo-1568901346375-23c9450c58cd?w=500" class="img">
                </div>
                <div class="card-child2">
                    <h3>Chicken Burger</h3>
                </div>
                <div class="card-child3">
                    <h3>Rs.150</h3>
                </div>
            </div>

            <div class="card">
                <div class="card-child1">
                    <img src="https://images.unsplash.com/photo-1603894584373-5ac82b2ae398?w=500" class="img">
                </div>
                <div class="card-child2">
                    <h3>Chicken 65</h3>
                </div>
                <div class="card-child3">
                    <h3>Rs.200</h3>
                </div>
            </div>

            <div class="card">
                <div class="card-child1">
                    <img src="https://images.unsplash.com/photo-1573080496219-bb080dd4f877?w=500" class="img">
                </div>
                <div class="card-child2">
                    <h3>French Fries</h3>
                </div>
                <div class="card-child3">
                    <h3>Rs.100</h3>
                </div>
            </div>

            <div class="card">
                <div class="card-child1">
                    <img src="https://images.unsplash.com/photo-1606313564200-e75d5e30476c?w=500" class="img">
                </div>
                <div class="card-child2">
                    <h3>Chocolate Brownie</h3>
                </div>
                <div class="card-child3">
                    <h3>Rs.140</h3>
                </div>
            </div>

        </div>

        <footer>
            <p>Designed by Shejashri</p>
            <a href="menu.html">Menu</a
        </footer>

    </body>
</html>

<link rel="stylesheet" href="menu.css">
<a href="menu.html">Menu</a>

menu.css

.header
{
    display: flex;
    border: 2px solid #783d20;
    padding: 12px;
    background-color: #8b451f;
    position: fixed;
    width: 100%;
    top: 0;
    left: 0;
    justify-content: space-evenly;
}

footer
{
    background: #8b451f;
    color: white;
    text-align: center;
    padding: 10px;
    margin-top: 30px;
}

body
{
    background: linear-gradient(-45deg, #fff1df, #d9a06d, #f5d6b5);
    margin: 0;
}

a
{
    text-decoration: none;
    color: white;
    font-weight: bold;
}

.head-child1, .head-child2,
.head-child3, .head-child4
{
    background-color: #b96836;
    padding: 8px;
    border-radius: 5px;
}

.menu
{
    color: #783d20;
    text-align: center;
}

.parent-card
{
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    padding-top: 25px;
    padding-bottom: 20px;
}

.card
{
    margin: 15px;
    display: flex;
    flex-direction: column;
    border: 1px solid white;
    background: #fff8ef;
    border-radius: 15px;
    padding: 15px;
    width: 220px;
    text-align: center;
}

.img
{
    height: 150px;
    width: 100%;
    object-fit: cover;
    border-radius: 10px;
}

.card-child2
{
    color: #783d20;
}

.card-child3
{
    color: #b45309;
}

admin.html

<html>
    <head>
        <title>Sindhu Administration</title>
        <link rel="stylesheet" href="admin.css">
    </head>

    <body>

        <br><br><br>

        <h1 class="ad">ADMINISTRATION TEAM</h1>

        <div class="header">
            <div class="head-child1">
                <a href="shop.html">Home</a>
            </div>

            <div class="head-child2">
                <a href="menu.html">Menu</a>
            </div>

            <div class="head-child3">
                <a href="admin.html">Administration</a>
            </div>

            <div class="head-child4">
                <a href="contact.html">Contact</a>
            </div>
        </div>

        <div class="parent-card">

            <div class="card">
                <div class="circle">S</div>
                <h3>Shejashri</h3>
                <h3>Restaurant Manager</h3>
            </div>

            <div class="card">
                <div class="circle">H</div>
                <h3>Harini</h3>
                <h3>Head Chef</h3>
            </div>

            <div class="card">
                <div class="circle">J</div>
                <h3>Jeevesh</h3>
                <h3>Operations Manager</h3>
            </div>

            <div class="card">
                <div class="circle">P</div>
                <h3>Priya</h3>
                <h3>Finance Manager</h3>
            </div>

            <div class="card">
                <div class="circle">R</div>
                <h3>Ragul</h3>
                <h3>Marketing Manager</h3>
            </div>

            <div class="card">
                <div class="circle">K</div>
                <h3>Kayal</h3>
                <h3>Customer Service Manager</h3>
            </div>

        </div>

        <footer>
            <p>Designed by Shejashri</p>
            <a href="admin.html">Administration</a>
        </footer>

    </body>
</html>

admin.css

.header
{
    display: flex;
    border: 2px solid #783d20;
    padding: 12px;
    background-color: #8b451f;
    position: fixed;
    width: 100%;
    top: 0;
    left: 0;
    justify-content: space-evenly;
}

footer
{
    background: #8b451f;
    color: white;
    text-align: center;
    padding: 10px;
}

body
{
    background: linear-gradient(-45deg, #fff1df, #d9a06d, #f5d6b5);
    margin: 0;
}

a
{
    text-decoration: none;
    color: white;
    font-weight: bold;
}

.head-child1, .head-child2,
.head-child3, .head-child4
{
    background-color: #b96836;
    padding: 8px;
    border-radius: 5px;
}

.ad
{
    color: #783d20;
    text-align: center;
}

.parent-card
{
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    padding: 20px;
}

.card
{
    margin: 20px;
    display: flex;
    flex-direction: column;
    border: 1px solid white;
    background: #fff8ef;
    border-radius: 20px;
    padding: 25px;
    width: 250px;
    text-align: center;
    color: #783d20;
}

.circle
{
    background-color: #8b451f;
    color: white;
    height: 80px;
    width: 80px;
    border-radius: 50%;
    line-height: 80px;
    font-size: 30px;
    margin: auto;
}

contact.html

<html>
    <head>
        <title>Sindhu Contact</title>
        <link rel="stylesheet" href="contact.css">
    </head>

    <body>

        <div class="header">
            <div class="head-child1">
                <a href="shop.html">Home</a>
            </div>

            <div class="head-child2">
                <a href="menu.html">Menu</a>
            </div>

            <div class="head-child3">
                <a href="admin.html">Administration</a>
            </div>

            <div class="head-child4">
                <a href="contact.html">Contact</a>
            </div>
        </div>

        <br><br><br><br>

        <h1 class="cont">CONTACT SINDHU RESTAURANT</h1>

        <div class="contact-box">

            <img src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?w=1000"
            class="contact-img">

            <h2>Visit Us At:</h2>

            <h3>Sindhu Restaurant</h3>
            <h3>12, Main Road</h3>
            <h3>Tambaram, Chennai</h3>
            <h3>Tamil Nadu - 600045</h3>
            <h3>India</h3>

            <br>

            <h2>Phone Number</h2>
            <h3>8015396803</h3>

            <br>

            <h2>Email Address</h2>
            <h3>sheja0301@gmail.com</h3>

        </div>

        <footer>
            <p>Designed by Shejashri</p>
            <a href="contact.html">Contact</a>
        </footer>

    </body>
</html>

contact.css

.header
{
    display: flex;
    border: 2px solid #783d20;
    padding: 12px;
    background-color: #8b451f;
    position: fixed;
    width: 100%;
    top: 0;
    left: 0;
    justify-content: space-evenly;
}

footer
{
    background: #8b451f;
    color: white;
    width: 100%;
    text-align: center;
    padding: 10px;
}

body
{
    background: linear-gradient(-45deg, #fff1df, #d9a06d, #f5d6b5);
    margin: 0;
    text-align: center;
}

a
{
    text-decoration: none;
    color: white;
    font-weight: bold;
}

.cont
{
    color: #783d20;
}

.head-child1, .head-child2,
.head-child3, .head-child4
{
    background-color: #b96836;
    padding: 8px;
    border-radius: 5px;
}

.contact-box
{
    background-color: #fff8ef;
    margin: 30px;
    padding: 25px;
    border-radius: 15px;
}

.contact-img
{
    width: 80%;
    height: 250px;
    object-fit: cover;
    border-radius: 10px;
}

.contact-box h2
{
    color: #783d20;
}

.contact-box h3
{
    color: #8b451f;
}

```


## OUTPUT:
![alt text](<Screenshot 2026-12-03 091123.png>)
![alt text](<Screenshot 2026-12-03 091525.png>)
![alt text](<Screenshot 2026-12-03 091551.png>)
![alt text](<Screenshot 2026-12-03 091617.png>)


## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
