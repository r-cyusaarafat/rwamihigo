<script>

import 'remixicon/fonts/remixicon.css'
import '@fontsource/poppins/300.css'
import '@fontsource/poppins/400.css'
import '@fontsource/poppins/500.css'
import '@fontsource/poppins/600.css'
import '@fontsource/poppins/700.css'

</script>
<template>
    <div class="navbar">
        <div class="logo">Furni</div>
        <div class="navlinks">
            <ul>
                <li><a href="">Home</a></li>
                <li><a href="">Shop</a></li>
                <li><a href="">About us</a></li>
                <li><a href="">Contact us</a></li>
                <li><a href="">Blog</a></li>
            </ul>
        </div>
        <div class="buttons">
            <button><i class="ri-user-line"></i></button>
            <button><i class="ri-shopping-cart-2-line"></i></button>
        </div>
    </div>

    <section class="main">
        <div class="description">
        <h1>Modern Interior Design <br>Studio</h1>
        <p>Let us change your new in interior design and better <br>
        quality furniture materials with Furni.</p>
        </div>
        
        <div class="btn">
            <button>Shop now</button>
            <button>Explore</button>
        </div>

    </section>


    <section class="down">
        <div class="des">
            <h2>Crafted With <br>Excellent <br>Material.</h2>
            <div class="paragraph">
                <p>Our furniture materials is for all </p>
                <p>and this is our new arrivals and </p>
                <p>best product with good price and</p>
                <p>free delivery</p>
                <button>Explore</button>
            </div>
        </div>
    </section>

     <section class="why">
        <div class="right-side">
            <div class="upper">
                <h1>Why Choose Us</h1>
                <p>We are the best in furniture creaters also we are trusted <br>
                company over seas</p>
            </div>
            <div class="lower">
                
                    <div class="first">

                        <div class="card">
                <h4><i class="ri-truck-line"></i>Fast & Free Shipping</h4>
                <p>Any where you are 
                    <br>our product available
                    <br>there and free shipping
                    <br>please try furni products
                </p>
                </div>
                <div class="card">
                <h4><i class="ri-luggage-cart-line"></i>Fast & Free Shipping</h4>
                <p>Any where you are 
                    <br>our product available
                    <br>there and free shipping
                    <br>please try furni products
                </p>
                </div>
                        
                    </div>
                <div class="second">
                    <div class="card">
                <h4><i class="ri-store-line"></i>Fast & Free Shipping</h4>
                <p>Any where you are 
                    <br>our product available
                    <br>there and free shipping
                    <br>please try furni products
                </p>
                </div>
                <div class="card">
                <h4><i class="ri-shopping-bag-4-fill"></i>Fast & Free Shipping</h4>
                <p>Any where you are 
                    <br>our product available
                    <br>there and free shipping
                    <br>please try furni products
                </p>
                </div>
                </div>
            </div>
        </div>
     </section>
</template>
<style>
*{
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: 'Poppins', sans-serif;

}
body {
  font-family: 'Poppins', sans-serif;
}
.navbar{
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 23px 60px;
    background-color: hsl(134, 21%, 37%);
    border-top: 0;
    position: sticky;
    top: 0;
}
.navlinks ul{
    display: flex;
    align-items: center;
    justify-content: space-between;
}
.navlinks ul li{
    list-style: none;
}
.navlinks ul li a{
    text-decoration: none;
    color: #fff;;
    font-size: 14px;
    font-weight: 500;
    margin: 0 13px;
}
.logo{
    color: #fff;;
    font-size: 19px;
    font-weight: 600;
}
.buttons{
    display: flex;
    justify-content: space-between;
}
.buttons button{
    background: transparent;
    border: 0;
    outline: 0;
    margin: 0 10px;
}
.buttons button i{
    font-size: 18px;
    color: #fff;
    font-weight: 500;
    cursor: pointer;
}
.main{
    background-color: #47634D;
    width: 100%;
    padding: 70px 59px;
}
.description h1{
    color: #fff;
    font-size: 36px;
    font-weight: 400;
}
.description p{
    color: #fff;
    font-size: 11px;
    margin-top: 23px;
    font-weight: 200;
    z-index: 1;
    opacity: 1;
    margin-bottom: 20px;
}
.btn button{
    margin: 0 10px 0 0;
    background-color: #D1D102;
    padding: 6px 20px;
    border: 3px solid #fff;
    border-radius: 16px;
    color: #000;
    font-weight: bold;
    cursor: pointer;
}
.btn button:last-child{
    background: transparent;
    color: #fff;
}
.down{
    padding: 110px 59px;
    width: 100%;
    height: 80%;
}
.des h2{
    font-weight: 500;
    margin-bottom: 10px;
}
.des p{
    font-weight: 500;
    font-size: 10px;
    margin-bottom: 4px;
}
button{
    margin-top: 20px;
    background-color: #000;
    color: #fff;
    border: none;
    padding: 8px 20px;
}

.why{
    width: 100%;
    height: 85vh;
    padding: 35px 59px;
}
.right-side{
    width: 60%;
}
.upper h1{
    font-weight: 500;
    font-size: 30px;
}
.upper p{
    font-size: 12px;
    margin-top: 15px;
    color: #888;
}
.lower{
    width: 100%;
    height: 100%;
    margin-top: 65px;
    display: flex;
}
.card{
    margin-bottom: 45px;
}
.card h4 i{
    margin-right: 8px;
}
.card h4{
    font-size: 15px;
    margin-bottom: 8px;
}
.card p{
    font-size: 13px;
    color: #888;
}
.first{
    margin-right: 70px;
}
.s p{
    font-weight:0.00%;
    margin-left: 650px;
     font-size: 25px;
    margin: bottom 10%;
     display: flex;
    color: #000;
}
</style>