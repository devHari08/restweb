# Ex.05 Complex Problem: Restaurant Website
## Date:24.11.26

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
    <title>experiment-5</title>
            <link href="home.css" rel="stylesheet">


   </head> 
   <body background="hhfinal.jpg">
        <div class="header">
            <div class="nav1">
                <a href="home.html">home</a>
            </div>
            <div class="nav2">
                <a href="menu.html">menu</a>
            </div>
            <div class="nav3">
                <a href="contact.html">about us</a>
            </div>
            <div class="nav4">
                <a href="admin.html">admin</a>
            </div>
        </div>
            <h1 style="text-align: left; font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif;font-size: 100px; color: bisque;"><b>Eat fresh!</h1><b>
            <h2><i>Where every bowl brings crisp, garden-fresh flavor.</i></h1>
            <h3><i>A vibrant fresh-food spot that brings crisp salads, wholesome grain bowls, artisan wraps, and cold-pressed juices straight from local farms to your table.</i></h3>
            <img src="subway.jpg">

            <footer>&copy; Hari Haran R (26018618)</footer>
                </body>  

</html>

home.css

footer {
  width: 100%;
  left: 0;
  bottom: 0;
  position: fixed;
  background-color: #2d472c;
  color: #ffffff;
  text-align: center;
}

.header {
  top: 0;
  right: 0;
  position: fixed;
  display: flex;
  gap: 100px;
  padding-top: 14px;
  padding-bottom: 14px;
  padding-left: 35px;
  padding-right: 35px;
  background: linear-gradient(90deg, #4b7f3a, #82b366);
}



menu.html

<html>
   <head>
    <title>experiment-5</title>
            <link href="menu.css" rel="stylesheet">


   </head> 
   <body background="hhfinal.jpg">
        <div class="header">
            <div class="nav1">
                <a href="home.html">home</a>
            </div>
            <div class="nav2">
                <a href="menu.html">menu</a>
            </div>
            <div class="nav3">
                <a href="contact.html">about us</a>
            </div>
            <div class="nav4">
                <a href="admin.html">admin</a>
            </div>
        </div>
            <br><br>
            <h1 style="font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif; font-size: 100px;">Menu</h1>
        
    <div class="menu">
        <div class="card">
                <img src="food/sandwic.png">
                <h3>sandwich</h3>
                <h4>120rs</h4>
        </div>

        <div class="card">
                <img src="food/burger.png">
                <h3>burger</h3>
                <h4>140rs</h4>
        </div>

        <div class="card">
            <img src="food/rosemilk.png">
            <h3>rosemilk</h3>
            <h4>40rs</h4>
        </div>

        <div class="card">
            <img src="food/coldwater.png">
            <h3>coldwater</h3>
            <h4>20rs</h4>
        </div>

        <div class="card">
            <img src="food/grillchicken.png">
            <h3>grillchicken</h3>
            <h4>200rs</h4>
        </div>      
        
        <div class="card">
            <img src="food/shawarma.png">
            <h3>shawarma</h3>
            <h4>90rs</h4>
        </div>
    </div>




        </div>
            
            <footer>&copy; Hari Haran R (26018618)</footer>
                </body>  

</html>

menu.css

.card {
  width: 260px;            
  padding: 15px;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  background: #f1f8e9;      
  border: 2px solid #82b366;
  border-radius: 15px;
}

.menu
{
    display: flex;
    gap: 50px;
}

.card img {
  width: 100%;
  height: 180px;
  object-fit: cover;       
  border-radius: 14px;
}
footer {
  width: 100%;
  left: 0;
  bottom: 0;
  position: fixed;
  background-color: #2d472c;
  color: #ffffff;
  text-align: center;
}

.header {
  top: 0;
  right: 0;
  position: fixed;
  display: flex;
  gap: 100px;
  padding-top: 14px;
  padding-bottom: 14px;
  padding-left: 35px;
  padding-right: 35px;
  background: linear-gradient(90deg, #4b7f3a, #82b366);
}



admin.html

<html>
   <head>
    <title>experiment-5</title>
            <link href="menu.css" rel="stylesheet">


   </head> 
   <body background="hhfinal.jpg">
        <div class="header">
            <div class="nav1">
                <a href="home.html">home</a>
            </div>
            <div class="nav2">
                <a href="menu.html">menu</a>
            </div>
            <div class="nav3">
                <a href="contact.html">about us</a>
            </div>
            <div class="nav4">
                <a href="admin.html">admin</a>
            </div>
        </div>
            <br><br>
            <h1 style="font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif; font-size: 100px;">Administration Team</h1>
        
    <div class="menu">
        <div class="card">
                <img src="admin/hari.png">
                <h3><b>Hari Haran R</b></h3>
                <h4>CEO</h4>
        </div>

        <div class="card">
                <img src="admin/armin.png">
                <h3><b>Armin arlert</b></h3>
                <h4>Marketing manager</h4>
        </div>

        <div class="card">
            <img src="admin/mikasa.png">
            <h3><b>Mikasa ackerman</b></h3>
            <h4>Operations manager</h4>
        </div>

        <div class="card">
            <img src="admin/naruto.png">
            <h3><b>Naruto uzumaki</b></h3>
            <h4>HR manager</h4>
        </div>

        
        <div class="card">
            <img src="admin/naslen.png">
            <h3><b>Naslen</b></h3>
            <h4>Executive chief</h4>
        </div>


        
        <div class="card">
            <img src="admin/yeager.png">
            <h3><b>Eren yeager</b></h3>
            <h4>customer service manager</h4>
        </div>
    </div>





        </div>
            
            <footer>&copy; Hari Haran R (26018618)</footer>
                </body>  

</html>

admin.css

.card {
  width: 260px;            
  padding: 15px;
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  background: #f1f8e9;      
  border: 2px solid #82b366;
  border-radius: 15px;
}

.menu
{
    display: flex;
    gap: 50px;
}

.card img {
  width: 100%;
  height: 180px;
  object-fit: cover;       
  border-radius: 14px;
}
footer {
  width: 100%;
  left: 0;
  bottom: 0;
  position: fixed;
  background-color: #2d472c;
  color: #ffffff;
  text-align: center;
}

.header {
  top: 0;
  right: 0;
  position: fixed;
  display: flex;
  gap: 100px;
  padding-top: 14px;
  padding-bottom: 14px;
  padding-left: 35px;
  padding-right: 35px;
  background: linear-gradient(90deg, #4b7f3a, #82b366);
}


contact.html

<html>
   <head>
    <title>experiment-5</title>
            <link href="contact.css" rel="stylesheet">


   </head> 
   <body background="hhfinal.jpg">
        <div class="header">
            <div class="nav1">
                <a href="home.html">home</a>
            </div>
            <div class="nav2">
                <a href="menu.html">menu</a>
            </div>
            <div class="nav3">
                <a href="contact.html">about us</a>
            </div>
            <div class="nav4">
                <a href="admin.html">admin</a>
            </div>
        </div>

        <h1 style="font-family: 'Gill Sans', 'Gill Sans MT', Calibri, 'Trebuchet MS', sans-serif; font-size: 100px;"><b>CONTACT</b></h1>
        <h2><b>Visit Us at:</b></h2>
        <h3>127, Grand Southern Trunk Rd, Lakshmi Nagar,<br> Chromepet,
             Tambaram,<br> Tamil Nadu Chennai 600044</h3>
            <br><br>
        <h2><b>Phone:</b></h2>
        <h3>8796803092</h3>
        <br><br>
        <h2><b>Email: </b></h2>
        <h3>customercare@subway.in</h3>
            <footer>&copy; Hari Haran R (26018618)</footer>
                </body>  

</html>

contact.css

footer {
  width: 100%;
  left: 0;
  bottom: 0;
  position: fixed;
  background-color: #2d472c;
  color: #ffffff;
  text-align: center;
}

.header {
  top: 0;
  right: 0;
  position: fixed;
  display: flex;
  gap: 100px;
  padding-top: 14px;
  padding-bottom: 14px;
  padding-left: 35px;
  padding-right: 35px;
  background: linear-gradient(90deg, #4b7f3a, #82b366);
}

```
## OUTPUT:
![home.html](image.png)

![menu.html](image-1.png)

![contact.html](image-2.png)

![admin.html](image-3.png)

## RESULT:
The program for designing static Restaurant website using HTML and CSS is completed successfully.
