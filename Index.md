<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Tropical Fruit Shake</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700;800&display=swap" rel="stylesheet">

<style>

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Poppins',sans-serif;
}

body{
    background:#fff8e7;
    color:#333;
    overflow-x:hidden;
}

/* HEADER */

header{
    width:100%;
    padding:20px 8%;
    display:flex;
    justify-content:space-between;
    align-items:center;
    background:#ffffff;
    position:fixed;
    top:0;
    z-index:1000;
    box-shadow:0 5px 20px rgba(0,0,0,.08);
}

.logo{
    display:flex;
    align-items:center;
    gap:12px;
    font-size:25px;
    font-weight:800;
    color:#ff8c00;
}

.logo img{
    width:55px;
    height:55px;
    border-radius:50%;
    object-fit:cover;
}

nav a{
    text-decoration:none;
    color:#333;
    margin-left:25px;
    font-weight:600;
    transition:.3s;
}

nav a:hover{
    color:#ff8c00;
}


/* HERO */

.hero{

    min-height:100vh;
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding:120px 8% 50px;
    background:
    linear-gradient(
    135deg,
    rgba(255,193,7,.25),
    rgba(76,175,80,.25)
    );

}


.hero-text{
    width:50%;
    animation:slideLeft 1s ease;
}


.hero-text h1{

    font-size:60px;
    line-height:1.1;
    color:#ff7b00;

}


.hero-text h1 span{
    color:#4caf50;
}


.hero-text p{

    margin:25px 0;
    font-size:18px;
    color:#555;

}


.btn{

    display:inline-block;
    padding:15px 35px;
    background:#ff8c00;
    color:white;
    border-radius:50px;
    text-decoration:none;
    font-weight:700;
    transition:.3s;

}


.btn:hover{

    transform:scale(1.05);
    background:#e66f00;

}


/* HERO IMAGE */

.hero-image{

    width:45%;
    position:relative;
    animation:float 3s infinite ease-in-out;

}


.hero-image img{

    width:100%;
    border-radius:30px;
    box-shadow:0 20px 40px rgba(0,0,0,.2);

}



/* FLOATING EFFECT */

.fruit{

    position:absolute;
    font-size:50px;
    animation:float 4s infinite ease-in-out;

}


.fruit.one{
    top:10%;
    left:-10%;
}


.fruit.two{
    bottom:10%;
    right:-5%;
}


@keyframes float{

    0%,100%{
        transform:translateY(0);
    }

    50%{
        transform:translateY(-20px);
    }

}


@keyframes slideLeft{

    from{
        opacity:0;
        transform:translateX(-50px);
    }

    to{
        opacity:1;
        transform:translateX(0);
    }

}


</style>

</head>


<body>


<header>

<div class="logo">

<img src="YOUR_LOGO_IMAGE_HERE">

Tropical Fruit Shake

</div>


<nav>

<a href="#">Home</a>
<a href="#">Menu</a>
<a href="#">About</a>
<a href="#">Contact</a>

</nav>

</header>



<section class="hero">


<div class="hero-text">

<h1>
Fresh Tropical
<span>Fruit Shakes</span>
Everyday
</h1>


<p>
Enjoy delicious and refreshing fruit shakes made from fresh tropical fruits.
Perfect for every mood and every moment.
</p>


<a href="#" class="btn">
Order Now
</a>

<!-- MENU SECTION -->

<section class="menu" id="menu">

<h2>
Our Tropical <span>Fruit Shakes</span>
</h2>

<p class="subtitle">
Freshly blended shakes made with delicious tropical fruits.
</p>


<div class="product-container">


<div class="product-card">

<img src="https://images.unsplash.com/photo-1546173159-315724a31696?auto=format&fit=crop&w=800&q=80">

<div class="product-info">

<h3>Mango Fruit Shake</h3>

<p>
A creamy and refreshing mango shake made from sweet tropical mangoes.
</p>

<h4>₱00.00</h4>

<button>
Order Now
</button>

</div>

</div>




<div class="product-card">

<img src="https://images.unsplash.com/photo-1579954115545-a95591f28bfc?auto=format&fit=crop&w=800&q=80">

<div class="product-info">

<h3>Strawberry Fruit Shake</h3>

<p>
A sweet and refreshing strawberry blend perfect for hot days.
</p>

<h4>₱00.00</h4>

<button>
Order Now
</button>

</div>

</div>





<div class="product-card">

<img src="https://images.unsplash.com/photo-1600271886742-f049cd451bba?auto=format&fit=crop&w=800&q=80">

<div class="product-info">

<h3>Mixed Tropical Shake</h3>

<p>
A flavorful combination of different tropical fruits blended together.
</p>

<h4>₱00.00</h4>

<button>
Order Now
</button>

</div>

</div>




</div>

</section>



<!-- WHY CHOOSE US -->


<section class="features">


<h2>
Why Choose <span>Us?</span>
</h2>


<div class="feature-box">


<div>

🍓

<h3>Fresh Fruits</h3>

<p>
We use fresh and quality tropical fruits.
</p>

</div>



<div>

🥤

<h3>Premium Shakes</h3>

<p>
Made fresh with every order.
</p>

</div>



<div>

🌴

<h3>Tropical Taste</h3>

<p>
A refreshing flavor you will love.
</p>

</div>



</div>


</section>




<style>


/* MENU */

.menu{

padding:80px 8%;
text-align:center;
background:#ffffff;

}


.menu h2,
.features h2{

font-size:42px;
color:#ff8c00;

}


.menu h2 span,
features h2 span

.subtitle{

margin:15px 0 50px;
color:#666;

}



.product-container{

display:grid;
grid-template-columns:repeat(3,1fr);
gap:30px;

}



.product-card{

background:white;
border-radius:25px;
overflow:hidden;
box-shadow:0 10px 30px rgba(0,0,0,.12);
transition:.4s;

}



.product-card:hover{

transform:translateY(-15px);

}



.product-card img{

width:100%;
height:260px;
object-fit:cover;

}



.product-info{

padding:25px;

}



.product-info h3{

font-size:24px;
color:#ff8c00;

}



.product-info p{

color:#666;
margin:15px 0;

}



.product-info h4{

font-size:22px;
color:#4caf50;
margin-bottom:15px;

}



.product-info button{

border:none;
padding:12px 30px;
background:#ff8c00;
color:white;
border-radius:50px;
font-weight:bold;
cursor:pointer;
transition:.3s;

}



.product-info button:hover{

background:#4caf50;

}





/* FEATURES */


.features{

padding:80px 8%;
text-align:center;
background:#fff8e7;

}



.feature-box{

display:flex;
justify-content:center;
gap:40px;
margin-top:50px;

}



.feature-box div{

background:white;
padding:35px;
border-radius:25px;
width:300px;
box-shadow:0 10px 25px rgba(0,0,0,.1);
transition:.3s;

}



.feature-box div:hover{

transform:scale(1.05);

}



.feature-box div:first-child{

font-size:50px;

}



.feature-box h3{

color:#ff8c00;
margin:15px 0;

}



.feature-box p{

color:#666;

}





@media(max-width:900px){


.product-container{

grid-template-columns:1fr;

}


.feature-box{

flex-direction:column;
align-items:center;

}


.hero{

flex-direction:column;

}


.hero-text,
.hero-image{

width:100%;

}


.hero-text h1{

font-size:42px;

}


}

</style>

</div>



<div class="hero-image">

<div class="fruit one">🥭</div>
<div class="fruit two">🍓</div>

<img src="YOUR_MAIN_PRODUCT_IMAGE_HERE">


</div>



</section>

<!-- ABOUT SECTION -->

<section class="about" id="about">

<div class="about-image">

<img src="https://images.unsplash.com/photo-1502741338009-cac2772e18bc?auto=format&fit=crop&w=800&q=80">

</div>


<div class="about-text">

<h2>
About Our <span>Tropical Shake</span>
</h2>

<p>
Tropical Fruit Shake brings refreshing and delicious drinks made from fresh tropical fruits.
Our goal is to provide high-quality shakes with amazing flavors that everyone can enjoy.
</p>

<p>
Every shake is prepared fresh to give customers a satisfying and refreshing experience.
</p>

<a href="#" class="btn">
Learn More
</a>

</div>

</section>





<!-- CUSTOMER REVIEW SECTION -->


<section class="reviews">


<h2>
What Our <span>Customers Say</span>
</h2>


<div class="review-container">


<div class="review-card">

⭐ ⭐ ⭐ ⭐ ⭐

<p>
"Refreshing and delicious! The perfect drink for a hot day."
</p>

<h3>
- Customer
</h3>

</div>



<div class="review-card">

⭐ ⭐ ⭐ ⭐ ⭐

<p>
"The tropical flavors taste fresh and amazing. Highly recommended!"
</p>

<h3>
- Customer
</h3>

</div>



<div class="review-card">

⭐ ⭐ ⭐ ⭐ ⭐

<p>
"Great quality shakes with a beautiful tropical vibe."
</p>

<h3>
- Customer
</h3>

</div>



</div>


</section>






<!-- CONTACT SECTION -->


<section class="contact" id="contact">


<h2>
Visit <span>Us</span>
</h2>


<p>
📍 Santa Maria, Bulacan
</p>

<p>
📞 Contact: 09XX-XXX-XXXX
</p>

<p>
⏰ Open Daily: 9:00 AM - 8:00 PM
</p>


<button>
Order Your Shake Now
</button>


</section>





<!-- FOOTER -->


<footer>

<h2>
Tropical Fruit Shake
</h2>


<p>
Fresh • Sweet • Refreshing
</p>


<p>
© 2026 Tropical Fruit Shake. All Rights Reserved.
</p>


</footer>





<style>


/* ABOUT */


.about{

padding:90px 8%;
display:flex;
align-items:center;
gap:50px;
background:white;

}


.about-image{

width:45%;

}


.about-image img{

width:100%;
border-radius:30px;
box-shadow:0 15px 35px rgba(0,0,0,.15);

}



.about-text{

width:55%;

}


.about-text h2{

font-size:42px;
color:#ff8c00;

}


.about-text h2 span{

color:#4caf50;

}


.about-text p{

margin:20px 0;
color:#666;
line-height:1.8;

}





/* REVIEWS */


.reviews{

padding:80px 8%;
background:#fff8e7;
text-align:center;

}


.reviews h2{

font-size:42px;
color:#ff8c00;

}


.reviews h2 span{

color:#4caf50;

}


.review-container{

display:grid;
grid-template-columns:repeat(3,1fr);
gap:30px;
margin-top:50px;

}



.review-card{

background:white;
padding:35px;
border-radius:25px;
box-shadow:0 10px 25px rgba(0,0,0,.1);
transition:.3s;

}


.review-card:hover{

transform:translateY(-10px);

}


.review-card p{

margin:20px 0;
color:#666;

}


.review-card h3{

color:#ff8c00;

}





/* CONTACT */


.contact{

padding:80px 8%;
text-align:center;
background:white;

}


.contact h2{

font-size:42px;
color:#ff8c00;

}


.contact h2 span{

color:#4caf50;

}


.contact p{

font-size:18px;
margin:15px;
color:#555;

}


.contact button{

margin-top:25px;
padding:15px 35px;
border:none;
border-radius:50px;
background:#ff8c00;
color:white;
font-size:16px;
font-weight:bold;
cursor:pointer;
transition:.3s;

}


.contact button:hover{

background:#4caf50;

}





/* FOOTER */


footer{

background:#ff8c00;
color:white;
text-align:center;
padding:35px;

}


footer h2{

margin-bottom:10px;

}





/* MOBILE */


@media(max-width:900px){


.about{

flex-direction:column;

}


.about-image,
.about-text{

width:100%;

}


.review-container{

grid-template-columns:1fr;

}


}


</style>


</body>

</html>
