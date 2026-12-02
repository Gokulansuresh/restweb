# Ex.06 Complex Problem: Restaurant Website
## Date:2/12/26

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
Home:

<html>
    <head>
        <title>HAPPY HOUSE</title>
        <link href="style.css" rel="stylesheet">
    </head>

    <body>
        <nav class="id1">

            <a href="rest.html">HOME</a>

            
            <a href="menu.html">MENU</a>

            <a href="admin.html">ADMIN</a>

            <a href="contact.html">CONTACT</a>
        </nav>

        <h1 class="homehead">VANAKKAM MAKKALE</h1>
        <h1 class="quote">COME WITH HUNGRY,GO WITH HAPPY</h1>
        <div class="spac">


            <img src="paratto.jpg" class="img">
            <img src="non veg.jpg" class="img">
        </div>
        <footer class="footer"> 
            
            &copy; Gokulan.S.S(26018286) 
        </footer>
    </body>
</html>

home.css:

body
{
    background-image: url("rst back ground.avif");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    margin: 0;
    padding: 0;
}

.id1
{
    background:rgb(228, 8, 8);
    padding: 15px 5px;
    justify-content: space-evenly;
    flex-direction: row;
    margin: auto;
    color: black;
     width: 100%;
    border: solid 3px black;
    border-radius: 5px;
    display: flex;
}

.id1 a
{
    color: black;
    text-decoration: none;
    font-weight: bold;
    font-size: 20px;
}

.homehead
{
    text-align: center;
    font-size: 80px;
    color: rgb(0, 51, 255);
    margin-bottom: 10px;
}

.quote
{
    text-align: center;
    font-size: 45px;
    color: rgb(0, 255, 136);
    margin-top: 0;
}

.spac
{
    display: flex;
    justify-content: space-evenly;
    gap: 30px;
    margin: 40px;
}

.img
{
    width: 350px;
    height: 250px;
    border: 3px;
    border-radius: 10px;
}

.footer
{
    background: rgb(8, 45, 228);
    color: black;
    text-align: center;
    bottom: 0;
    left: 0;
    width: 100%;
    position: fixed;
     border: 3px solid black;
    padding: 10px;
    border-top: 3px solid black;
    font-weight: bold;
    margin-top: 50px;
}

menu:

<html>
    <head>
        <title>MENU</title>
        <link href="style2.css" rel="stylesheet">
    </head>

    <body>
        <nav class="id1">
        <a href="rest.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    
    </nav>
        <h1 class="foodhead">OUR UNIQUE MENU</h1>
        <div class="mainbox">
            <div class="box">
            <img src="Mutton-biryani.jpg" class="food">
            <h3> AMBUR Mutton Biriyani</h3>
            <h4>RS :300</h4>
        </div>


        <div class="box">
            <img src="ch br.jpg" class="food">
            <h3>HYDERABAD Chicken Biriyani</h3>
            <h4>RS : 150</h4>
        </div>

        <div class="box">
            <img src="leg piece.jpg" class="food">
            <h3>4-LEG PIECE</h3>
            <h4>RS :200</h4>
        </div>

        <div class="box">
            <img src="fish meals.jpg" class="food">
            <h3>fish meals</h3>
            <h4>RS : 200</h4>
        </div>
        
        
         <div class="box">
            <img src="meen pollichathu.jpg" class="food">
            <h3>meen pollichathu</h3>
            <h4>RS : 350</h4>
        </div>
      
        <div class="box">
            <img src="mutton chops.jpg" class="food">
            <h3>mutton chops</h3>
            <h4>RS : 250</h4>
        </div>
      

        <footer class="footer"> 
            &copy;  Gokulan.S.S(26018286) 
        </footer>
    </body>
</html>

css:

body
{
    background-image: url("rst back ground.avif");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    margin: 0;
    padding: 0;
}

.id1
{
    background: rgb(228, 8, 8);
    padding: 15px 5px;
    width: 100%;
    justify-content: space-evenly;
    flex-direction: row;
    margin: auto;
    color: black;
    box-sizing: border-box;
    border: solid 3px rgb(167, 11, 11);
    border-radius: 5px;
    display: flex;
    
}

.id1 a
{
    color: black;
    text-decoration: none;
    font-weight: bold;
    font-size: 20px;
}

.foodhead
{
    text-align: center;
    font-size: 45px;
    color: rgb(34, 0, 255);
    margin-top: 85px;
    margin-bottom: 100px;
}

.mainbox
{
    display: flex;
    justify-content: space-evenly;
    flex-wrap: nowrap;
    gap: 10px;
    margin: 20px 10px;
}

.box
{
    background: rgb(200, 212, 24);
    width: 18%;
    text-align: center;
    border: 3px solid rgb(0, 0, 0);
    border-radius: 30px 10px;
    padding: 8px;
}

.food
{
    width: 100%;
    height: 160px;
    border: 3px solid black;
   border-radius: 30px 30px;
    
    box-sizing: border-box;
}

.box h3
{
    font-size: 20px;
    color: black;
    margin: 10px 2px;
}

.box h4
{
    font-size: 18px;
    color: rgb(26, 2, 2);
    margin: 10px;
}

.footer
{
    background: rgb(228, 8, 8);
    color: black;
    text-align: center;
    border: 3px solid black;
    padding: 10px;
    border-top: 3px solid black;
    bottom: 0;
    left: 0;
    width: 100%;
    box-sizing: border-box;
    position: fixed;
}

admin:

<html>
    <head>
        <title>MY SUPPORTERS</title>
        <link href="style3.css" rel="stylesheet">
    </head>
    <body>

        <nav class="id1">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </nav>

        <h1 class="adminhead">Administration Team</h1>
        <div class="adminbox">
            <div class="admin">
                <img src="myself.jpeg">
                <h3>Gokulan.S.S</h3>
                <h3>Chairman</h3>
            </div>

            <div class="admin">
                <img src="goku.png">
                <h3>Son Goku</h3>
                <h3>CEO</h3>
            </div>

            <div class="admin">
                <img src="kakashi.jpg">
                <h3>Kakashi Hatake</h3>
                <h3> Manager</h3>
            </div>

            <div class="admin">
                <img src="satoru gojo.webp">
                <h3>satoru gojo</h3>
                <h3>Operation Manager</h3>
            </div>

            <div class="admin">
                <img src="kiyotaka ayanokoji.jpg">
                <h3>kiyotaka ayanokoji</h3>
                <h3>accountant</h3>
            </div>
           
        </div><br><br>
        
        <footer class="footer"> 
            &copy;  Gokulan.S.S(26018286) 
        </footer>
    </body>
</html>

css:

body
{
    background-image: url("best.avif");
    background-size: cover;
    background-repeat: no-repeat;
    background-position: center;
    margin: 0;
    padding: 0;
}

.id1
{
    background: rgb(239, 49, 74);
    padding: 15px 5px;
    width: 100%;
    border: solid 6px black;
    border-radius: 3px;
    display: flex;
    justify-content: space-evenly;
    flex-direction: row;
    margin: auto;
    color: rgb(72, 1, 1);
}

.id1 a
{
    color: rgb(0, 0, 0);
    text-decoration: none;
    font-weight: bold;
    font-size: 30px;
}



.adminbox
{
    display: flex;
    justify-content: space-evenly;
    flex-wrap: wrap;
    gap: 30px;
    margin: 40px;
}

.adminhead
{
    text-align: center;
    font-size: 60px;
    color: rgb(146, 8, 251);
    margin-bottom: 30px;
}


.admin img
{
    width: 260px;
    height: 250px;
    border: 3px solid black;
    border-radius:20px 10px;
    object-fit: cover;
}

.admin
{
    background: rgb(207, 17, 17);
    width: 350px;
    text-align: center;
    border: 7px solid rgb(81, 13, 190);
    border-radius:20px 20px;
    padding: 8px;
}
.admin h3
{
    font-size: 50px;
    color: black;
    text-align: center;
}
.footer
{
    background: rgb(90, 239, 49);
    color: black;
    text-align: center;
    border: 8px solid black;
    padding: 10px;
    border-top: 6px solid black;
    font-weight: bold;
    margin-top: 50px;
    bottom: 0;
    left: 0;
    width: 100%;
    position: fixed;
}

contact:

<html>
    <head>
        <title>WELCOME U ALL</title>
        <link href="style4.css" rel="stylesheet">
    </head>
    <body>
        <nav class="id1">
        <a href="home.html">HOME</a>
        <a href="menu.html">MENU</a>
        <a href="admin.html">ADMIN</a>
        <a href="contact.html">CONTACT</a>
    </nav>
            <h1 class="Contact">Contact US WITH A TRUST</h1>
            <div>
            <table class="table">
                <tr>
                    <td><h1>OUR LOCATION:</h1></td>
                </tr>
                <tr>
                    <td><h3>NO.4 SHANTHI NAGAR ,CHENNAI 602502</h3></td>
                </tr>
                <tr>
                    <td><h1>mobile number:</h1></td>
                </tr>
                <tr>
                    <td><h1>91+ xxxxx xxxxx</h1></td>
                </tr>
                <tr>
                    <td><h1>Email ID:</h1></td>
                </tr>
                <tr>
                    <td><h1>gokulansuresh2008@gmail.com</h1></td>
                </tr>
            </table>
        </div>
        <footer class="footer"> 
            &copy;  Gokulan.S.S(26018286) 
        </footer>
    </body>
</html>

css:
body
{
    background-image: url("contact.avif");
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    margin: 0;
    padding: 0;
}


.id1 
{
    color: black;
    text-decoration: none;
    font-weight: bold;
    font-size: 30px;
}

.id1
{
    background: rgb(8, 228, 92);
    padding: 15px 5px;
    width: 100%;
    flex-direction: row;
    margin: auto;
    color: rgb(171, 133, 133);
    border: solid 10PX 3px rgb(208, 13, 13);
    border-radius: 5px;
    display: flex;
    justify-content: space-evenly;
}    
.Contact
{
    text-align: center;
    font-size: 80px;
    color: rgb(43, 200, 218);
    margin-bottom:30PX 30px;
}
.table
{
    margin-left: 50px;
    text-align: right;
    width: auto;
    border: none;
    background: transparent;
}
.table td
{
    padding: 5px;
}
.table h1
{
    font-size: 50px;
    color: rgb(0, 8, 5);
    margin: 30px;
}
.table h3
{
    font-size: 30px;
    color: rgb(3, 22, 6);
    margin: 30px;
}
.footer
{
    background: rgb(228, 8, 8);
    color: black;
    bottom: 0;
    left: 0;
    width: 100%;
    position: fixed;
    text-align: center;
    border: 10 20px solid black;
    padding: 10px;
    border-top: 3px solid black;
    font-weight: bold;
    margin-top: 50px;
}
```

## OUTPUT:
HOME:
![alt text](image-2.png)
MENU:
![alt text](image-3.png)
ADMIN:
![alt text](image-4.png)
CONTACT:
![alt text](image-5.png)
## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
