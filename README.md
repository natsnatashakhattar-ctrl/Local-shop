<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Wow Local Shop</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

html{
scroll-behavior:smooth;
}

body{
background:#f5f5f5;
}

/* NAVBAR */

nav{
position:fixed;
top:0;
width:100%;
background:white;
padding:15px 25px;
display:flex;
justify-content:space-between;
align-items:center;
box-shadow:0 2px 10px rgba(0,0,0,.1);
z-index:1000;
}

.logo{
font-size:22px;
font-weight:bold;
color:#ff6600;
}

.cart-count{
background:red;
color:white;
padding:4px 8px;
border-radius:50%;
font-size:12px;
}

/* HERO */

.hero{
height:100vh;
background:url('https://i.ibb.co/HDBN8vB6/IMG20260615161036.jpg') center/cover;
display:flex;
align-items:center;
justify-content:center;
text-align:center;
position:relative;
}

.hero::before{
content:'';
position:absolute;
inset:0;
background:rgba(0,0,0,.6);
}

.hero-content{
position:relative;
z-index:2;
color:white;
padding:20px;
}

.hero h1{
font-size:3rem;
margin-bottom:15px;
}

.hero p{
font-size:1.2rem;
margin-bottom:25px;
}

.btn{
background:#ff6600;
color:white;
padding:14px 30px;
border:none;
border-radius:30px;
cursor:pointer;
text-decoration:none;
font-size:18px;
}

/* PRODUCTS */

.products{
padding:80px 20px;
}

.title{
text-align:center;
font-size:2rem;
margin-bottom:40px;
}

.product-grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
gap:25px;
}

.card{
background:white;
border-radius:15px;
overflow:hidden;
box-shadow:0 4px 15px rgba(0,0,0,.1);
transition:.3s;
}

.card:hover{
transform:translateY(-5px);
}

.card img{
width:100%;
height:250px;
object-fit:cover;
}

.card-content{
padding:15px;
}

.price{
font-size:20px;
font-weight:bold;
color:#ff6600;
margin:10px 0;
}

.card button{
width:100%;
padding:12px;
background:#28a745;
color:white;
border:none;
border-radius:8px;
cursor:pointer;
}

/* CART */

.cart{
background:white;
padding:25px;
margin:20px;
border-radius:15px;
box-shadow:0 4px 15px rgba(0,0,0,.1);
}

.cart h2{
margin-bottom:15px;
}

.cart-item{
padding:10px 0;
border-bottom:1px solid #eee;
}

.total{
font-size:22px;
font-weight:bold;
margin-top:15px;
}

/* FORM */

.order-section{
padding:60px 20px;
}

form{
max-width:700px;
margin:auto;
display:flex;
flex-direction:column;
gap:15px;
}

input,
textarea{
padding:14px;
border:1px solid #ccc;
border-radius:10px;
}

.submit-btn{
background:#ff6600;
color:white;
padding:15px;
border:none;
border-radius:10px;
cursor:pointer;
}

/* FOOTER */

footer{
background:#111;
color:white;
text-align:center;
padding:30px;
margin-top:50px;
}

/* WHATSAPP */

.whatsapp{
position:fixed;
bottom:20px;
right:20px;
width:60px;
height:60px;
background:#25D366;
border-radius:50%;
display:flex;
align-items:center;
justify-content:center;
font-size:28px;
text-decoration:none;
color:white;
box-shadow:0 4px 12px rgba(0,0,0,.3);
}

@media(max-width:768px){

.hero h1{
font-size:2rem;
}

.hero p{
font-size:1rem;
}

}
</style>
</head>
<body>

<nav>
<div class="logo">Wow Local Shop</div>
<div>
🛒 <span class="cart-count" id="cartCount">0</span>
</div>
</nav>

<section class="hero">

<div class="hero-content">

<h1>Wow Local Shop</h1>

<p>Fresh Finds • Authentic Antique Pieces • Best Prices</p>

<a href="#products" class="btn">
Shop Now
</a>

</div>

</section>

<section id="products" class="products">

<h2 class="title">Featured Products</h2>

<div class="product-grid">

<div class="card">

<img src="https://i.ibb.co/HDBN8vB6/IMG20260615161036.jpg">

<div class="card-content">

<h3>Antique Decor Piece</h3>

<div class="price">₹499</div>

<button onclick="addToCart('Antique Decor Piece',499)">
Add To Cart
</button>

</div>
</div>

<div class="card">

<img src="https://i.ibb.co/YBSGmPK4/IMG20260615161300.jpg">

<div class="card-content">

<h3>Vintage Collection Item</h3>

<div class="price">₹699</div>

<button onclick="addToCart('Vintage Collection Item',699)">
Add To Cart
</button>

</div>
</div>

</div>

</section>

<div class="cart">

<h2>Your Cart</h2>

<div id="cartItems"></div>

<div class="total">
Total ₹<span id="total">0</span>
</div>

</div>

<section class="order-section">

<h2 class="title">Place Order</h2>

<form id="orderForm">

<input
type="text"
id="name"
placeholder="Customer Name"
required>

<input
type="tel"
id="phone"
placeholder="Phone Number"
required>

<input
type="tel"
id="altphone"
placeholder="Alternative Number">

<textarea
id="address"
placeholder="Address"
rows="4"
required></textarea>

<button
type="submit"
class="submit-btn">
Place Order
</button>

</form>

</section>

<footer>

<h3>Wow Local Shop</h3>

<p>Fresh Finds • Authentic Antique Pieces • Best Prices</p>

<p>Email: elowennats@gmail.com</p>

</footer>

<a
href="https://wa.me/9992356789"
class="whatsapp"
target="_blank">
💬
</a>

<script>

let cart=[];

function addToCart(name,price){

cart.push({name,price});

renderCart();

}

function renderCart(){

let items=document.getElementById("cartItems");
let total=document.getElementById("total");
let count=document.getElementById("cartCount");

items.innerHTML="";

let sum=0;

cart.forEach(item=>{

sum+=item.price;

items.innerHTML+=`
<div class="cart-item">
${item.name} - ₹${item.price}
</div>
`;

});

total.innerText=sum;
count.innerText=cart.length;

}

document.getElementById("orderForm")
.addEventListener("submit",function(e){

e.preventDefault();

if(cart.length===0){
alert("Cart is empty");
return;
}

let name=document.getElementById("name").value;
let phone=document.getElementById("phone").value;
let alt=document.getElementById("altphone").value;
let address=document.getElementById("address").value;

let items=cart.map(x=>x.name).join(", ");

let total=document.getElementById("total").innerText;

let body=
`Customer Name: ${name}

Phone: ${phone}

Alternative Number: ${alt}

Address:
${address}

Items:
${items}

Total:
₹${total}`;

window.location.href=
`mailto:elowennats@gmail.com?subject=New Order&body=${encodeURIComponent(body)}`;

});

</script>

</body>
</html>
