<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>ME2U Bottle Store</title>
<style>
body {
    font-family: 'Montserrat', sans-serif;
    margin: 0;
    background: linear-gradient(135deg, #1a1a1a, #004d4d);
    background-attachment: fixed;
    background-size: cover;
    color: #222;
}

/* Add subtle drawing/illustration overlay */
body::before {
    content: "";
    position: fixed;
    top: 0; left: 0;
    width: 100%; height: 100%;
    background-image: url('https://www.transparenttextures.com/patterns/skulls.png'); /* Example drawing pattern */
    opacity: 0.08;
    z-index: -1;
}

/* HEADER with border format */
header {
    text-align: center;
    padding: 30px;
    margin: 20px auto;
    max-width: 800px;
    border: 5px solid gold;
    border-radius: 15px;
    background: rgba(0,0,0,0.7);
    color: white;
    box-shadow: 0 0 15px rgba(0,0,0,0.5);
}
header h1 {
    font-size: 48px;
    font-weight: bold;
    margin: 0;
}
header h2 {
    font-size: 28px;
    color: gold;
    font-weight: bold;
    margin: 5px 0 0;
}

/* PRODUCT TABLE */
.product-table {
    max-width: 900px;
    margin: 20px auto;
    background: rgba(255,255,255,0.95);
    border-radius: 10px;
    padding: 20px;
    box-shadow: 0 0 15px rgba(0,0,0,0.3);
    border-collapse: collapse;
    width: 100%;
}
.product-table th, .product-table td {
    padding: 12px;
    border-bottom: 1px solid #ccc;
    text-align: left;
}
.product-table th {
    background: teal;
    color: white;
    font-weight: bold;
    font-size: 18px;
}
.product-table td {
    font-weight: bold;
}
.product-table tr:hover {
    background: rgba(0,128,128,0.1);
}

.product-table input {
    width: 50px;
    padding: 5px;
    font-weight: bold;
}
.product-table button {
    padding: 5px 10px;
    background: teal;
    color: white;
    border: none;
    cursor: pointer;
    font-weight: bold;
    border-radius: 5px;
}
.product-table button:hover {
    background: #006666;
}

/* CART */
#cart {
    background: #fff8dc;
    padding: 20px;
    max-width: 900px;
    margin: 20px auto;
    border-radius: 10px;
    box-shadow: 0 0 10px rgba(0,0,0,0.2);
}
#cart-items li {
    margin-bottom: 5px;
    font-weight: bold;
}
#checkout {
    margin-top: 10px;
    padding: 10px;
    background: #25D366;
    color: white;
    border: none;
    cursor: pointer;
    font-weight: bold;
    border-radius: 5px;
}
footer {
    text-align: center;
    padding: 20px;
    background: #333;
    color: white;
    font-weight: bold;
}
</style>
</head>
<body>

<header>
    <h1>ME2U ONLINE</h1>
    <h2>Bottle STORE</h2>
</header>

<main>
<section>
<table class="product-table" id="product-list">
    <thead>
        <tr>
            <th>Product</th>
            <th>Price (R)</th>
            <th>Qty</th>
            <th>Action</th>
        </tr>
    </thead>
    <tbody>
        <!-- Products will be injected here -->
    </tbody>
</table>
</section>

<section id="cart">
    <h2>🛒 Your Cart</h2>
    <ul id="cart-items"></ul>
    <p><strong>Total: R <span id="cart-total">0.00</span></strong></p>
    <button id="checkout" onclick="checkout()">Checkout via WhatsApp</button>
</section>
</main>

<footer>
<p>📱 WhatsApp: 078 974 4145 | ☎️ Phone: 063 423 7666 / 078 118 8715</p>
<p>SIP & SAVE #elevate every moment</p>
<p>© 2025 ME2U Bottle Store</p>
</footer>

<script>
const products = [
  { name: "Hennessy VS Cognac", price: 650 },
  { name: "Martell VS", price: 450 },
  { name: "Jagermeister", price: 250 },
  { name: "Honor Cognac", price: 400 },
  { name: "Jameson Irish Whiskey", price: 300 },
  { name: "Don Julio Silver", price: 1000 },
  { name: "Glenfiddich 12 yrs", price: 650 },
  { name: "Gordons London Dry Gin", price: 200 },
  { name: "Tanqueray London Dry Gin", price: 400 },
  { name: "Captain Morgan Spiced Rum", price: 300 }
];

let cart = [];

function renderProducts() {
  const tbody = document.querySelector('#product-list tbody');
  products.forEach(product => {
    const tr = document.createElement('tr');
    tr.innerHTML = `
      <td>${product.name}</td>
      <td>${product.price}</td>
      <td><input type="number" value="1" min="1"></td>
      <td><button onclick="addToCart(this)">Add to Cart</button></td>
    `;
    tr.setAttribute('data-name', product.name);
    tr.setAttribute('data-price', product.price);
    tbody.appendChild(tr);
  });
}

function addToCart(button) {
  const row = button.closest('tr');
  const name = row.getAttribute('data-name');
  const price = parseFloat(row.getAttribute('data-price'));
  const qty = parseInt(row.querySelector('input').value);
  const existing = cart.find(item => item.name === name);
  if (existing) {
    existing.qty += qty;
  } else {
    cart.push({ name, price, qty });
  }
  updateCart();
}

function updateCart() {
  const cartList = document.getElementById('cart-items');
  const cartTotal = document.getElementById('cart-total');
  cartList.innerHTML = '';
  let total = 0;
  cart.forEach((item, index) => {
    const li = document.createElement('li');
    li.innerHTML = `${item.name} - R ${item.price} × ${item.qty} = R ${item.price * item.qty} <button onclick="removeItem(${index})">Remove</button>`;
    cartList.appendChild(li);
    total += item.price * item.qty;
  });
  cartTotal.textContent = total.toFixed(2);
}

function removeItem(index) {
  cart.splice(index, 1);
  updateCart();
}

function checkout() {
  let message = "Hello ME2U, I'd like to order:\n";
  cart.forEach(item => {
    message += `${item.qty} × ${item.name} (R ${item.price})\n`;
  });
  const total = cart.reduce((sum, item) => sum + item.price * item.qty, 0);
  message += `Total: R ${total.toFixed(2)}`;
  const encoded = encodeURIComponent(message);
  window.open(`https://wa.me/27789744145?text=${encoded}`, "_blank");
}

renderProducts();
</script>

</body>
</html>
