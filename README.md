# Ex.06 Complex Problem: Restaurant Website
## Date: 05-12-2026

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
        <title>Hannah's Restuarent </title>
        <link rel="stylesheet" href="home.css">
    </head>
    <body>
        <header>
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>

        </header>

        <div class="content">
            <h1>Hannah's Restuarent</h1>
            <h2>Good food, happy moment!</h2>
            <p>“Nourish your body today for a thriving tomorrow.”</p>

            <div class="gallery">
                <img src="noth indian.png" >
                <img src="south indian.png">


            </div>

        </div>

    <footer>
            &copy; Hannah Vasanthi A [26019069]
        </footer>


           



        </div>
    </body>
</html>

home.css

body
{
    margin: 0;
    background-image: url(hotel-bg.png);
    background-attachment: fixed;
    min-height: 100vh;
    font-family: Verdana, Geneva, Tahoma, sans-serif;
}

header
{    
    display: flex; 
    position: fixed;
    justify-content: space-evenly;
    padding: 2%;
    background-color: rgb(17, 19, 19);
    color: black;
    width: 100%;
    box-sizing: border-box;
    top: 0;
    left: 0;
}
a
{
    text-decoration: none;
    color: red;
    font-weight: bold;
}
a:hover
{
    color: blue;
}
.content
{
    text-align: center;
    color: aliceblue;
    padding: 100px 20px 60px;
}
h1
{

    font-size: 50px;

}
.gallery
{
    display: flex;
    flex-wrap: wrap;
    justify-content: space-evenly;
    gap: 20px;
   
}
.gallery img
{
    width: 40%;
    border-radius: 20px;

}
footer
{
    position: fixed;
    text-align: center;
    bottom: 0;
    left: 0;
    width: 100%;
    background-color:  rgb(17, 19, 19);
    color: rgb(209, 194, 194);
    font-family:"Times New Roman";

}


menu.html
<html>
    <head>
        <title>Hannah's Restuarent </title>
        <link rel="stylesheet" href="menu.css">
    </head>
    <body>
        <header>
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>

        </header>

        <h2>MENU</h2>

        <div class="parent-card">
            <div class="card">
                <div class="card-child1">
                    <img src="dosa.png" alt="Dosa">
                </div>
                <div class="card-child2">
                    <h2>Dosa</h2>
                    <h3>Price &#8377;70</h3>
                </div>
            </div>

            <div class="card">
                <div class="card-child1">
                    <img src="chapati.png" alt="Chapati">
                </div>
                <div class="card-child2">
                    <h2>Chapati</h2>
                    <h3>Price &#8377;180</h3>
                </div>
            </div>

            <div class="card">
                <div class="card-child1">
                    <img src="briyani.png" alt="Biryani">
                </div>
                <div class="card-child2">
                    <h2>Biryani</h2>
                    <h3>Price &#8377;240</h3>
                </div>
            </div>

            <div class="card">
                <div class="card-child1">
                    <img src="juice,png.webp" alt="Juice">
                </div>
                <div class="card-child2">
                    <h2>Juice</h2>
                    <h3>Price &#8377;100</h3>
                </div>
            </div>

            <div class="card">
                <div class="card-child1">
                    <img src="dessert.png" alt="Dessert">
                </div>
                <div class="card-child2">
                    <h2>Dessert</h2>
                    <h3>Price &#8377;110</h3>
                </div>
            </div>
        </div>

<footer>
            &copy; Hannah Vasanthi A [26019069]
        </footer>
    </body>
</html>

menu.css

body
{
    margin: 0;
    background-image: url(hotel-bg.png);
    background-attachment: fixed;
    min-height: 100vh;
    font-family: Verdana, Geneva, Tahoma, sans-serif;
}

header
{    
    display: flex; 
    position: fixed;
    justify-content: space-evenly;
    padding: 2%;
    background-color: rgb(17, 19, 19);
    color: black;
    width: 100%;
    box-sizing: border-box;
    top: 0;
    left: 0;
}
a
{
    text-decoration: none;
    color: red;
    font-weight: bold;
}
a:hover
{
    color: blue;
}
.content
{
    text-align: center;
    color: aliceblue;
    padding: 100px 20px 60px;
}
h1
{

    font-size: 50px;

}
h2
{
    text-align: center;
    color: white;
    font-size: 50px;
    padding-top: 100px;
    margin: 0;
}

.parent-card
{
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 20px;
    padding: 30px 20px 80px;
}

.card
{
    display: flex;
    flex-direction: column;
    align-items: center;
    border: 1px solid white;
    background: rgb(112, 89, 93);
    border-radius: 20px;
    padding: 20px;
}

.card img
{
    width: 160px;
    height: 180px;
    object-fit: cover;
    border-radius: 15px;
}

.card-child2
{
    text-align: center;
}
footer
{
    position: fixed;
    text-align: center;
    bottom: 0;
    left: 0;
    width: 100%;
    background-color:  rgb(17, 19, 19);
    color: rgb(209, 194, 194);
    font-family:"Times New Roman";

}

admin.html
<html>
    <head>
        <title>Hannah's Restuarent </title>
        <link rel="stylesheet" href="admin.css">
    </head>
    <body>
        <header>
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>

        </header>

        
        <h1>ADMINISTRATION</h1>

        <div class="parent-card">
            <div class="card">
                <div class="card-child1">
                    <img src="hannah.png.jpeg">
                </div>
                <div class="card-child2">
                    <h2>Hannah Vasanthi </h2>
                    <h3>Proprietor</h3>
                </div>
            </div>

            <div class="card">
                <div class="card-child1">
                    <img src="harold.png.jpeg" >
                </div>
                <div class="card-child2">
                    <h2>     Harold    Sam  </h2>
                    <h3>Manager</h3>
                </div>
            </div>

            
        </div>

    <footer>
            &copy; Hannah Vasanthi A [26019069]
        </footer>


     </body>
</html>

admin.css

body
{
    margin: 0;
    background-image: url(hotel-bg.png);
    background-attachment: fixed;
    min-height: 100vh;
    font-family: Verdana, Geneva, Tahoma, sans-serif;
}

header
{    
    display: flex; 
    position: fixed;
    justify-content: space-evenly;
    padding: 2%;
    background-color: rgb(17, 19, 19);
    color: black;
    width: 100%;
    box-sizing: border-box;
    top: 0;
    left: 0;
}
a
{
    text-decoration: none;
    color: red;
    font-weight: bold;
}
a:hover
{
    color: blue;
}
h1
{
    text-align: center;
    color: white;
    font-size: 50px;
    padding-top: 100px;
    margin: 0;
}

.parent-card
{
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 30px;
    padding: 30px 20px 80px;
}

.card
{
    display: flex;
    flex-direction: column;
    align-items: center;
    border: 1px solid white;
    background: rgb(112, 89, 93);
    border-radius: 20px;
    padding: 20px;
    width: 280px;
}

.card img
{
    width: 160px;
    height: 180px;
    object-fit: cover;
    border-radius: 50%;
}

.card-child2
{
    text-align: center;
}
.content
{
    text-align: center;
    color: aliceblue;
    padding: 100px 20px 60px;
}


footer
{
    position: fixed;
    text-align: center;
    bottom: 0;
    left: 0;
    width: 100%;
    background-color:  rgb(17, 19, 19);
    color: rgb(209, 194, 194);
    font-family:"Times New Roman";

}

contact.html
<html>
    <head>
        <title>Hannah's Restuarent </title>
        <link rel="stylesheet" href="contact.css">
    </head>
    <body>
        <header>
            <a href="home.html">HOME</a>
            <a href="menu.html">MENU</a>
            <a href="admin.html">ADMIN</a>
            <a href="contact.html">CONTACT</a>

        </header>

<h1>CONTACT</h1>

        <div class="details">
            <h2>Visit us at:</h2>
            <p>
                Hannah's Restaurant<br>
                12, South Street,<br>
                Chennai, India
            </p>

            <h2>Phone:</h2>
            <p>+91 1234567890 </p>

            <h2>Email ID:</h2>
            <p>hannahs.restaurant@gmail.com</p>
        




        <footer>
            &copy; Hannah Vasanthi A [26019069]
        </footer>
    </body>
</html>

contact.css

body
{
    margin: 0;
    background-image: url(hotel-bg.png);
    background-attachment: fixed;
    min-height: 100vh;
    font-family: Verdana, Geneva, Tahoma, sans-serif;
}

header
{    
    display: flex; 
    position: fixed;
    justify-content: space-evenly;
    padding: 2%;
    background-color: rgb(17, 19, 19);
    color: black;
    width: 100%;
    box-sizing: border-box;
    top: 0;
    left: 0;
}
a
{
    text-decoration: none;
    color: red;
    font-weight: bold;
}
a:hover
{
    color: blue;
}
.content
{
    text-align: center;
    color: aliceblue;
    padding: 100px 20px 60px;
}

h1
{
    text-align: center;
    color: white;
    font-size: 50px;
    padding: 100px 0  30px 0;
    margin: 0;
}
.details
{
    display: block;
    width: fit-content;
    margin: 0 auto 80px auto;
    padding: 20px 50px;
    text-align: center;
    background: rgba(248, 246, 246, 0.948);
    border-radius: 20px;
    line-height: 1.6;
    
}

footer
{
    position: fixed;
    text-align: center;
    bottom: 0;
    left: 0;
    width: 100%;
    background-color:  rgb(17, 19, 19);
    color: rgb(209, 194, 194);
    font-family:"Times New Roman";

}

```


## OUTPUT:
![alt text](image.png)
![alt text](image-1.png)
![alt text](image-2.png)
![alt text](image-3.png)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
