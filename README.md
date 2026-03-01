<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Sharma General Store</title>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">

<style>
:root{
  --primary:#2E7D32;
  --accent:#4CAF50;
  --bg:#f5f7f6;
  --white:#ffffff;
  --text:#222;
}
*{margin:0;padding:0;box-sizing:border-box;font-family:'Poppins',sans-serif}
body{background:var(--bg);color:var(--text)}
header{
  background:var(--primary);
  color:white;
  padding:20px;
  text-align:center;
}
header h1{font-size:22px}
header p{font-size:14px;opacity:0.9}

.categories{
  display:flex;
  overflow-x:auto;
  gap:10px;
  padding:10px;
  background:white;
  position:sticky;
  top:0;
  z-index:10;
}
.categories button{
  padding:8px 14px;
  border:none;
  background:#eee;
  border-radius:20px;
  cursor:pointer;
}
.categories button.active{
  background:var(--primary);
  color:white;
}

.products{
  display:grid;
  grid-template-columns:repeat(auto-fill,minmax(160px,1fr));
  gap:15px;
  padding:15px;
}
.product{
  background:white;
  padding:10px;
  border-radius:10px;
  box-shadow:0 2px 5px rgba(0,0,0,0.08);
  display:flex;
  flex-direction:column;
}
.product img{
  width:100%;
  border-radius:8px;
}
.product h4{font-size:14px;margin:6px 0}
.product p{font-size:12px;color:#555}
.product .price{font-weight:600;margin:5px 0}
.product button{
  background:var(--accent);
  border:none;
  color:white;
  padding:8px;
  border-radius:6px;
  cursor:pointer;
}

.cart-btn{
  position:fixed;
  bottom:20px;
  right:20px;
  background:var(--primary);
  color:white;
  padding:12px 16px;
  border-radius:50px;
  cursor:pointer;
}
.cart-count{
  background:red;
  border-radius:50%;
  padding:2px 6px;
  font-size:12px;
  margin-left:5px;
}

.cart-modal{
  position:fixed;
  top:0;right:-100%;
  width:100%;
  max-width:400px;
  height:100%;
  background:white;
  transition:0.3s;
  box-shadow:-2px 0 10px rgba(0,0,0,0.2);
  padding:15px;
  overflow-y:auto;
  z-index:100;
}
.cart-modal.active{right:0}

.cart-item{
  display:flex;
  justify-content:space-between;
  margin-bottom:10px;
}
.qty-btn{padding:2px 6px;margin:0 3px}

.total{font-weight:600;margin-top:10px}

form{
  margin-top:15px;
}
form input,form textarea{
  width:100%;
  padding:8px;
  margin-bottom:10px;
  border-radius:6px;
  border:1px solid #ccc;
}
form button{
  width:100%;
  padding:10px;
  background:var(--primary);
  color:white;
  border:none;
  border-radius:6px;
}

.whatsapp{
  position:fixed;
  bottom:80px;
  right:20px;
  background:#25D366;
  color:white;
  padding:12px;
  border-radius:50%;
  text-decoration:none;
}
.success{
  background:#e8f5e9;
  padding:10px;
  margin-top:10px;
  display:none;
}
</style>
</head>
<body>

<header>
<h1>Sharma General Store</h1>
<p>Fresh groceries delivered to your door • Varanasi, UP</p>
</header>

<div class="categories" id="categories"></div>
<div class="products" id="productList"></div>

<div class="cart-btn" onclick="toggleCart()">
Cart <span class="cart-count" id="cartCount">0</span>
</div>

<a class="whatsapp" href="https://wa.me/919876543210" target="_blank">WA</a>

<div class="cart-modal" id="cartModal">
<h3>Your Cart</h3>
<div id="cartItems"></div>
<div class="total">Total: ₹<span id="cartTotal">0</span></div>

<form id="orderForm" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
<input type="hidden" name="order_summary" id="orderSummary">

<input type="text" name="name" placeholder="Your Name" required>
<input type="tel" name="phone" placeholder="Phone Number" required>
<textarea name="address" placeholder="Delivery Address" required></textarea>
<textarea name="instructions" placeholder="Special Instructions (optional)"></textarea>

<button type="submit">Place Order</button>
</form>

<div class="success" id="successMsg">
Order placed! Sharma General Store will contact you on WhatsApp to confirm.
</div>

</div>

<script>
const products=[
{id:1,name:"Aashirvaad Atta (5kg)",price:280,cat:"Groceries",img:"https://i.ibb.co/2W3v1JY/atta.jpg",desc:"Premium whole wheat flour"},
{id:2,name:"Amul Butter (500g)",price:280,cat:"Dairy",img:"https://i.ibb.co/0K0LJ2P/butter.jpg",desc:"Fresh salted butter"},
{id:3,name:"Mother Dairy Milk (1L)",price:60,cat:"Dairy",img:"https://i.ibb.co/9v4K5Mz/milk.jpg",desc:"Full cream milk"},
{id:4,name:"Lay's Chips (50g)",price:20,cat:"Snacks",img:"https://i.ibb.co/YZK0Z2V/lays.jpg",desc:"Crispy potato chips"},
{id:5,name:"Maggi Noodles",price:14,cat:"Snacks",img:"https://i.ibb.co/x1xFjnt/maggi.jpg",desc:"2-minute noodles"},
{id:6,name:"Coca Cola (1.25L)",price:45,cat:"Beverages",img:"https://i.ibb.co/V9vM8gM/coke.jpg",desc:"Chilled soft drink"},
{id:7,name:"Tata Salt (1kg)",price:25,cat:"Groceries",img:"https://i.ibb.co/BjHh2Ht/salt.jpg",desc:"Iodized salt"},
{id:8,name:"Red Label Tea (500g)",price:250,cat:"Groceries",img:"https://i.ibb.co/9tPzP8k/tea.jpg",desc:"Strong blended tea"}
];

let cart=JSON.parse(localStorage.getItem("cart"))||[];

const categories=[...new Set(products.map(p=>p.cat))];
const catContainer=document.getElementById("categories");
catContainer.innerHTML=`<button class="active" onclick="filterProducts('All',this)">All</button>`;
categories.forEach(cat=>{
catContainer.innerHTML+=`<button onclick="filterProducts('${cat}',this)">${cat}</button>`;
});

function filterProducts(cat,btn){
document.querySelectorAll(".categories button").forEach(b=>b.classList.remove("active"));
btn.classList.add("active");
renderProducts(cat==="All"?products:products.filter(p=>p.cat===cat));
}

function renderProducts(list){
document.getElementById("productList").innerHTML=list.map(p=>`
<div class="product">
<img src="${p.img}" alt="${p.name}" loading="lazy">
<h4>${p.name}</h4>
<p>${p.desc}</p>
<div class="price">₹${p.price}</div>
<button onclick="addToCart(${p.id})">Add to Cart</button>
</div>
`).join("");
}
renderProducts(products);

function addToCart(id){
let item=cart.find(i=>i.id===id);
if(item){item.qty++}else{
let prod=products.find(p=>p.id===id);
cart.push({...prod,qty:1});
}
updateCart();
}

function updateCart(){
localStorage.setItem("cart",JSON.stringify(cart));
document.getElementById("cartCount").innerText=cart.reduce((a,b)=>a+b.qty,0);
document.getElementById("cartItems").innerHTML=cart.map(item=>`
<div class="cart-item">
<div>
${item.name}<br>
₹${item.price} x 
<button class="qty-btn" onclick="changeQty(${item.id},-1)">-</button>
${item.qty}
<button class="qty-btn" onclick="changeQty(${item.id},1)">+</button>
</div>
<div>₹${item.price*item.qty}</div>
</div>
`).join("");
let total=cart.reduce((a,b)=>a+b.price*b.qty,0);
document.getElementById("cartTotal").innerText=total;
document.getElementById("orderSummary").value=
cart.map(i=>`${i.name} - Qty:${i.qty} - ₹${i.price*i.qty}`).join("\n")+
`\nTotal: ₹${total}`;
}
updateCart();

function changeQty(id,delta){
let item=cart.find(i=>i.id===id);
item.qty+=delta;
if(item.qty<=0)cart=cart.filter(i=>i.id!==id);
updateCart();
}

function toggleCart(){
document.getElementById("cartModal").classList.toggle("active");
}

document.getElementById("orderForm").addEventListener("submit",function(){
setTimeout(()=>{
cart=[];
updateCart();
document.getElementById("successMsg").style.display="block";
},1000);
});
</script>

</body>
</html>
