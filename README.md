# shank-tech-store
Official online shop for SHANK TECH STORE Kenya.

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>SHANK TECH STORE</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#080d18;color:white;font-family:Arial,sans-serif}
header{padding:20px;background:#101b30;display:flex;justify-content:space-between;align-items:center}
.logo{font-size:20px;font-weight:bold;color:#42a5ff}
button{cursor:pointer;border:0;border-radius:9px;padding:12px;font-weight:bold}
.cart{background:#1685ff;color:white}
.hero{text-align:center;padding:65px 20px;background:linear-gradient(135deg,#10264a,#080d18)}
.hero h1{font-size:34px;margin:10px 0;color:#54aaff}
.hero p{color:#c4d4e8;line-height:1.6}
.shop{padding:22px 15px}
.shop h2{color:#59aaff}
.search{width:100%;padding:14px;border-radius:9px;border:1px solid #30435f;background:#111c30;color:white;margin:10px 0 20px}
.products{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:13px}
.product{background:#121e32;border:1px solid #253b5a;border-radius:13px;padding:12px}
.photo{height:115px;background:#1b3150;border-radius:9px;display:grid;place-items:center;font-size:53px}
.product h3{font-size:15px}
.product p{font-size:12px;color:#aebed2}
.price{color:#55adff;font-weight:bold}
.add{background:#1685ff;color:white;width:100%;margin-top:8px}
.cartbox{padding:20px;background:#101b30;margin:20px 15px;border-radius:13px}
.cartbox h2{color:#55adff}
.cartline{display:flex;justify-content:space-between;gap:8px;margin:12px 0;font-size:14px}
.checkout{width:100%;background:#16a36b;color:white}
footer{text-align:center;padding:30px;color:#94a8c1;font-size:13px}
.note{font-size:12px;color:#aebed2;line-height:1.5}
</style>
</head>
<body>

<header>
<div class="logo">SHANK TECH STORE</div>
<button class="cart" onclick="document.getElementById('cart').scrollIntoView()">🛒 Cart <span id="count">0</span></button>
</header>

<section class="hero">
<div style="font-size:45px">📱</div>
<h1>UPGRADE YOUR TECH.</h1>
<p>Discover phone accessories that match your style.<br>Affordable tech. Better experiences.</p>
<button class="cart" onclick="document.getElementById('shop').scrollIntoView()">EXPLORE PRODUCTS</button>
</section>

<section class="shop" id="shop">
<h2>OUR COLLECTION</h2>
<input class="search" id="search" placeholder="Search accessories..." oninput="showProducts()">
<div class="products" id="products"></div>
</section>

<section class="cartbox" id="cart">
<h2>🛒 Your Shopping Cart</h2>
<div id="items">Your cart is empty.</div>
<h3>Total: KSh <span id="total">0</span></h3>
<p class="note">Prices shown are illustrative starting prices, not confirmed supplier quotes. Availability and final delivery costs must be confirmed before ordering.</p>
<button class="checkout" onclick="checkout()">ORDER THROUGH WHATSAPP</button>
</section>

<footer>
<strong>SHANK TECH STORE 🇰🇪</strong>
<p>TECH MADE ACCESSIBLE.</p>
<p>Phone accessories | Kenya</p>
</footer>

<script>
// Replace this with your business WhatsApp number.
// Use Kenya's country code, e.g. 2547XXXXXXXX.
const WHATSAPP_NUMBER = "2547XXXXXXXX";

const products = [
{name:"Phone Case",price:350,emoji:"📱"},
{name:"Wireless Earbuds",price:900,emoji:"🎧"},
{name:"Fast Charger",price:650,emoji:"🔌"},
{name:"USB Cable",price:250,emoji:"🔋"},
{name:"Phone Holder",price:400,emoji:"📲"},
{name:"Power Bank",price:1500,emoji:"⚡"}
];

let cart=[];

function showProducts(){
const query=document.getElementById("search").value.toLowerCase();
const filtered=products.filter(p=>p.name.toLowerCase().includes(query));
document.getElementById("products").innerHTML=filtered.map((p,i)=>`
<div class="product">
<div class="photo">${p.emoji}</div>
<h3>${p.name}</h3>
<p>Sample listing - availability to be confirmed</p>
<div class="price">KSh ${p.price.toLocaleString()}</div>
<button class="add" onclick="addCart('${p.name}')">ADD TO CART</button>
</div>`).join("");
}

function addCart(name){
const product=products.find(p=>p.name===name);
const existing=cart.find(p=>p.name===name);
if(existing){existing.qty++}
else{cart.push({...product,qty:1})}
updateCart();
}

function updateCart(){
let count=0,total=0;
document.getElementById("items").innerHTML=cart.length?cart.map((p,i)=>{
count+=p.qty;
total+=p.price*p.qty;
return `<div class="cartline">
<span>${p.name} × ${p.qty}</span>
<span>KSh ${(p.price*p.qty).toLocaleString()}
<button onclick="removeItem(${i})">✕</button></span>
</div>`;
}).join(""):"Your cart is empty.";
document.getElementById("count").textContent=count;
document.getElementById("total").textContent=total.toLocaleString();
}

function removeItem(i){
cart.splice(i,1);
updateCart();
}

function checkout(){
if(!cart.length){
alert("Please add a product to your cart first.");
return;
}
if(!/^254[0-9]{9}$/.test(WHATSAPP_NUMBER)){
alert("The shop owner needs to add a valid WhatsApp business number before orders can be sent.");
return;
}
let message="Hello SHANK TECH STORE! I would like to enquire about these products:\n\n";
cart.forEach(p=>{
message+=p.name+" x "+p.qty+" - KSh "+(p.price*p.qty)+"\n";
});
message+="\nPlease confirm availability, final prices and delivery charges.";
window.open("https://wa.me/"+WHATSAPP_NUMBER+"?text="+encodeURIComponent(message),"_blank");
}

showProducts();
</script>
</body>
</html>
