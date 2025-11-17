# A.P. Enterprises — Responsive Digital Products Store

*A complete starter project scaffolding (frontend + backend + DB + small C++ utility).*

> **Note:** This document contains the full source files for a single-deploy starter app. Copy each code block into its own file as named in the headings.

---

## Project structure

```
ap-enterprises/
├─ frontend/
│  ├─ index.html
│  ├─ assets/
│  │  ├─ logo.png
│  ├─ css/
│  │  └─ styles.css
│  └─ js/
│     └─ app.js
├─ backend/
│  ├─ app.py                # Flask backend (Python)
│  ├─ models.sql            # MySQL schema
│  └─ config.py             # config placeholders
├─ utils/
│  └─ invoice_gen.cpp       # small C++ example utility
└─ README.md
```

---

## 1) `frontend/index.html`

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>A.P. Enterprises — Digital Products</title>
  <link rel="stylesheet" href="css/styles.css" />
  <script defer src="js/app.js"></script>
</head>
<body class="light">
  <!-- Header (blue cooler) -->
  <header class="site-header">
    <div class="container header-inner">
      <div class="brand">
        <img src="assets/logo.png" alt="A.P. Enterprises" class="logo" />
        <span class="site-title">A.P. Enterprises</span>
      </div>
      <nav class="main-nav">
        <a href="#home">Home</a>
        <a href="#products">Products</a>
        <a href="#about">About</a>
        <a href="#contact">Contact</a>
        <button id="btn-login" class="btn small">Login</button>
      </nav>
      <button id="menu-toggle" class="hamburger">☰</button>
    </div>
  </header>

  <!-- Hero -->
  <main>
    <section id="home" class="hero">
      <div class="hero-inner container">
        <div class="hero-copy">
          <h1>Digital products for modern creators</h1>
          <p>Buy, download, and manage designs, templates, and assets from A.P. Enterprises.</p>
          <div class="hero-cta">
            <a class="btn primary" href="#products">Explore Products</a>
            <a class="btn ghost" href="#about">Our Team</a>
          </div>
        </div>
        <div class="hero-media">
          <div class="card preview">Product showcase area</div>
        </div>
      </div>
    </section>

    <!-- Featured and Product Listing -->
    <section id="products" class="products container">
      <div class="section-head">
        <h2>Featured Products</h2>
        <input id="search" placeholder="Search products..." />
      </div>
      <div class="filters">
        <select id="filter-category">
          <option value="all">All Categories</option>
          <option value="templates">Templates</option>
          <option value="assets">Assets</option>
        </select>
        <select id="filter-sort">
          <option value="popular">Popularity</option>
          <option value="price_asc">Price: Low → High</option>
          <option value="price_desc">Price: High → Low</option>
        </select>
      </div>

      <div id="product-grid" class="grid">
        <!-- JS will inject product cards -->
      </div>
    </section>

    <!-- Product detail modal placeholder -->
    <div id="product-modal" class="modal" aria-hidden="true">
      <div class="modal-content">
        <button class="modal-close">✕</button>
        <div id="modal-body">Loading…</div>
      </div>
    </div>

    <!-- Cart & Checkout simplified placeholder -->
    <section id="cart" class="container cart">
      <h2>Your Cart</h2>
      <div id="cart-items"></div>
      <div class="cart-footer">
        <div id="cart-total">Total: NPR 0</div>
        <button id="btn-checkout" class="btn primary">Checkout</button>
      </div>
    </section>

    <!-- FAQ/Support -->
    <section id="support" class="container">
      <h2>FAQ</h2>
      <div class="faq">
        <details>
          <summary>How do I download purchased products?</summary>
          <p>After purchase, go to Orders → Download. Links can be time-limited for security.</p>
        </details>
        <details>
          <summary>What payment methods are supported?</summary>
          <p>PayPal, Card (Stripe/PayPal card), and Nepal gateways (eSewa/Khalti/IME Pay) via admin-configurable keys.</p>
        </details>
      </div>
    </section>
  </main>

  <!-- Footer (green) -->
  <footer class="site-footer">
    <div class="container footer-inner">
      <div class="foot-col">
        <img src="assets/logo.png" alt="logo" class="logo-sm" />
        <p>© <span id="year"></span> A.P. Enterprises — All rights reserved.</p>
      </div>
      <div class="foot-col">
        <h4>Contact</h4>
        <p>Email: support@ap-enterprises.example</p>
      </div>
      <div class="foot-col">
        <h4>Follow</h4>
        <p>Social links</p>
      </div>
    </div>
  </footer>

  <!-- Login / Signup simple modal -->
  <div id="auth-modal" class="modal" aria-hidden="true">
    <div class="modal-content small">
      <button class="modal-close">✕</button>
      <div class="auth-forms">
        <form id="login-form" class="form">
          <h3>Login</h3>
          <input name="email" type="email" placeholder="Email" required />
          <input name="password" type="password" placeholder="Password" required />
          <button class="btn primary" type="submit">Login</button>
          <p class="muted">Forgot password? <a href="#">Reset</a></p>
        </form>
        <form id="signup-form" class="form hidden">
          <h3>Sign up</h3>
          <input name="name" placeholder="Full name" required />
          <input name="email" type="email" placeholder="Email" required />
          <input name="password" type="password" placeholder="Password" required />
          <button class="btn primary" type="submit">Create Account</button>
        </form>
      </div>
    </div>
  </div>

</body>
</html>
```

---

## 2) `frontend/css/styles.css`

```css
:root{
  --blue-cool:#0b63d4; /* header */
  --green-foot:#1aaa4a; /* footer */
  --bg: #f7f9fc;
  --card:#ffffff;
  --muted:#667085;
}

*{box-sizing:border-box}
body{font-family:Inter,system-ui,Arial,sans-serif;margin:0;background:var(--bg);color:#07203a}
.container{max-width:1100px;margin:0 auto;padding:1rem}

/* Header */
.site-header{background:linear-gradient(90deg,var(--blue-cool),#1166ff);color:#fff;position:sticky;top:0;z-index:50}
.header-inner{display:flex;align-items:center;justify-content:space-between;padding:0.75rem 1rem}
.brand{display:flex;align-items:center;gap:0.75rem}
.logo{width:44px;height:44px;object-fit:contain}
.site-title{font-weight:700}
.main-nav a{color:#fff;margin:0 0.5rem;text-decoration:none}
.btn{border-radius:8px;padding:0.5rem 0.9rem;border:0;cursor:pointer}
.btn.small{padding:0.35rem 0.6rem}
.btn.primary{background:var(--blue-cool);color:#fff}
.btn.ghost{background:transparent;border:1px solid rgba(255,255,255,0.2);color:#fff}
.hamburger{display:none;background:transparent;border:0;color:#fff;font-size:1.2rem}

/* Hero */
.hero{padding:3rem 0;background-image:url('../assets/logo.png');background-repeat:no-repeat;background-position:95% 10%;background-size:160px}
.hero-inner{display:grid;grid-template-columns:1fr 380px;gap:1.5rem;align-items:center}
.hero-copy h1{font-size:2rem;margin:0 0 .5rem}
.hero-cta .btn{margin-right:0.6rem}

/* Products grid */
.products .section-head{display:flex;justify-content:space-between;align-items:center;gap:1rem}
.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:1rem;margin-top:1rem}
.card{background:var(--card);padding:1rem;border-radius:12px;box-shadow:0 6px 18px rgba(11,63,116,0.06)}
.card .meta{display:flex;justify-content:space-between;align-items:center}

/* Footer */
.site-footer{background:var(--green-foot);color:#fff;padding:1.25rem 0}
.footer-inner{display:flex;justify-content:space-between}
.logo-sm{width:48px}

/* Modal */
.modal{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;padding:1rem;background:rgba(10,20,30,0.4);opacity:0;pointer-events:none;transition:all .2s}
.modal[aria-hidden="false"]{opacity:1;pointer-events:auto}
.modal-content{background:var(--card);padding:1rem;border-radius:12px;max-width:720px;width:100%}
.modal-content.small{max-width:420px}
.modal-close{float:right;border:0;background:transparent;font-size:1.2rem}

/* Responsive */
@media (max-width:900px){
  .hero-inner{grid-template-columns:1fr}
  .grid{grid-template-columns:repeat(2,1fr)}
  .hamburger{display:block}
  .main-nav{display:none}
}
@media (max-width:600px){
  .grid{grid-template-columns:1fr}
  .hero{padding:2rem 0;background-position:90% 5%;background-size:120px}
}

/* Dark mode */
body.dark{background:#081226;color:#dde6f0}
body.dark .card{background:#071226}

```

---

## 3) `frontend/js/app.js`

```js
// Minimal front-end behavior: product injection, cart, modals, auth toggles
const PRODUCTS = [
  {id:1,title:'Minimal UI Kit',price:1200,category:'templates',desc:'A lightweight UI kit for dashboards.'},
  {id:2,title:'Icon Pack',price:450,category:'assets',desc:'512 vector icons.'},
  {id:3,title:'Landing Template',price:800,category:'templates',desc:'Marketing landing page.'}
]

document.addEventListener('DOMContentLoaded',()=>{
  document.getElementById('year').textContent = new Date().getFullYear()
  renderProducts(PRODUCTS)
  setupUI()
})

function renderProducts(list){
  const grid = document.getElementById('product-grid')
  grid.innerHTML = ''
  list.forEach(p=>{
    const card = document.createElement('div'); card.className='card'
    card.innerHTML = `<h3>${p.title}</h3><p>${p.desc}</p><div class="meta"><strong>NPR ${p.price}</strong><button class="btn" data-id="${p.id}">View</button></div>`
    grid.appendChild(card)
  })
  grid.querySelectorAll('button[data-id]').forEach(b=>b.addEventListener('click',e=>openProduct(+e.target.dataset.id)))
}

function openProduct(id){
  const p = PRODUCTS.find(x=>x.id===id)
  const modal = document.getElementById('product-modal')
  document.getElementById('modal-body').innerHTML = `<h2>${p.title}</h2><p>${p.desc}</p><p><strong>NPR ${p.price}</strong></p><button class='btn primary' id='add-${p.id}'>Add to cart</button>`
  modal.setAttribute('aria-hidden','false')
  modal.querySelector('.modal-close').onclick = ()=>modal.setAttribute('aria-hidden','true')
  document.getElementById(`add-${p.id}`).onclick = ()=>{ addToCart(p); modal.setAttribute('aria-hidden','true') }
}

// Basic cart (localStorage)
function getCart(){return JSON.parse(localStorage.getItem('ap_cart')||'[]')}
function setCart(c){localStorage.setItem('ap_cart',JSON.stringify(c)); renderCart() }
function addToCart(product){const c = getCart(); c.push(product); setCart(c)}
function renderCart(){const area = document.getElementById('cart-items'); if(!area) return; const items = getCart(); area.innerHTML=''; let total=0; items.forEach((it,idx)=>{ total+=it.price; const div = document.createElement('div'); div.className='card'; div.innerHTML=`<strong>${it.title}</strong><div>NPR ${it.price} <button class='btn small remove' data-i='${idx}'>Remove</button></div>`; area.appendChild(div) }); document.getElementById('cart-total').textContent = `Total: NPR ${total}`; document.querySelectorAll('.remove').forEach(b=>b.onclick=(e)=>{ const i= +e.target.dataset.i; const arr=getCart(); arr.splice(i,1); setCart(arr) }) }

function setupUI(){
  renderCart()
  // auth modal toggle
  document.getElementById('btn-login').addEventListener('click',()=>document.getElementById('auth-modal').setAttribute('aria-hidden','false'))
  document.querySelectorAll('.modal-close').forEach(b=>b.addEventListener('click', e=> e.target.closest('.modal').setAttribute('aria-hidden','true')))
  // search
  document.getElementById('search').addEventListener('input',e=>{ const q=e.target.value.toLowerCase(); renderProducts(PRODUCTS.filter(p=>p.title.toLowerCase().includes(q) || p.desc.toLowerCase().includes(q))) })
  // simple checkout (placeholder)
  document.getElementById('btn-checkout').addEventListener('click',()=>{
    alert('Proceed to checkout — this triggers backend/payment gateway in production')
  })
  // menu toggle
  document.getElementById('menu-toggle').addEventListener('click',()=>{ const nav = document.querySelector('.main-nav'); nav.style.display = nav.style.display === 'flex' ? 'none' : 'flex' })
  // dark mode toggle via double click on logo
  document.querySelector('.logo').addEventListener('dblclick',()=>document.body.classList.toggle('dark'))
}
```

---

## 4) `backend/app.py` (Flask — Python)

```python
from flask import Flask, jsonify, request, send_file
from flask_cors import CORS
import sqlite3
import os

app = Flask(__name__)
CORS(app)
DB = 'ap_store.db'

# Basic endpoints (replace/auth & DB with production quality implementations)

def init_db():
    conn = sqlite3.connect(DB)
    c = conn.cursor()
    c.executescript(open('models.sql').read())
    conn.commit(); conn.close()

@app.route('/api/products')
def products():
    conn=sqlite3.connect(DB)
    c=conn.cursor()
    c.execute('SELECT id,title,price,category,short_desc FROM products WHERE active=1')
    rows=c.fetchall(); conn.close()
    keys=['id','title','price','category','desc']
    return jsonify([dict(zip(keys,row)) for row in rows])

@app.route('/api/purchase', methods=['POST'])
def purchase():
    data = request.json
    # data: {user_id, items:[{id}], payment_info}
    # NOTE: integrate with PayPal/Stripe/Khalti/eSewa/IME Pay here
    return jsonify({'status':'ok','message':'purchase recorded (demo)','order_id':12345})

@app.route('/api/download/<int:product_id>')
def download(product_id):
    # In production verify ownership and issue time-limited URLs
    filepath = f'digital/{product_id}.zip'
    if os.path.exists(filepath):
        return send_file(filepath, as_attachment=True)
    return jsonify({'error':'file not found'}),404

if __name__=='__main__':
    if not os.path.exists(DB):
        init_db()
    app.run(debug=True,port=5000)
```

---

## 5) `backend/models.sql` (SQLite/MySQL friendly schema)

```sql
-- Use this as starter; adapt types for MySQL (INT AUTO_INCREMENT etc.)

BEGIN TRANSACTION;

CREATE TABLE IF NOT EXISTS users (
  id INTEGER PRIMARY KEY,
  name TEXT,
  email TEXT UNIQUE,
  password_hash TEXT,
  role TEXT DEFAULT 'user',
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS products (
  id INTEGER PRIMARY KEY,
  title TEXT,
  short_desc TEXT,
  description TEXT,
  price REAL,
  category TEXT,
  sku TEXT,
  active INTEGER DEFAULT 1,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS orders (
  id INTEGER PRIMARY KEY,
  user_id INTEGER,
  total REAL,
  tx_id TEXT,
  status TEXT DEFAULT 'pending',
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE IF NOT EXISTS order_items (
  id INTEGER PRIMARY KEY,
  order_id INTEGER,
  product_id INTEGER,
  qty INTEGER,
  price REAL
);

COMMIT;
```

---

## 6) `backend/config.py` (placeholders)

```py
# Put secrets here or better, use env vars
PAYPAL_CLIENT_ID = 'YOUR_PAYPAL_CLIENT_ID'
PAYPAL_SECRET = 'YOUR_PAYPAL_SECRET'
KHALTI_SECRET = 'YOUR_KHALTI_SECRET'
ESEWA_SECRET = 'YOUR_ESEWA_SECRET'
DB_URI = 'sqlite:///ap_store.db'  # swap for MySQL in production
```

---

## 7) `utils/invoice_gen.cpp` (C++ sample utility — optional)

```cpp
// Small CLI that prints a simple invoice; compile with: g++ invoice_gen.cpp -o invoice_gen
#include <iostream>
#include <vector>
using namespace std;
int main(){
    cout<<"A.P. Enterprises — Invoice Generator\n";
    cout<<"-------------------------------\n";
    vector<pair<string,int>> items = {{"Minimal UI Kit",1200},{"Icon Pack",450}};
    int total=0;
    for(auto &it:items){
        cout<<it.first<<" - NPR "<<it.second<<"\n";
        total += it.second;
    }
    cout<<"-------------------------------\n";
    cout<<"TOTAL: NPR "<<total<<"\n";
    return 0;
}
```

---

## 8) How to run locally (quick start)

1. Save frontend files into `frontend/` as shown.
2. (Optional) Prepare `assets/logo.png` or replace the path in HTML.
3. Python backend: create a virtualenv, `pip install flask flask-cors`, run `python backend/app.py`.
4. For production, replace SQLite with MySQL and secure auth/password hashing, use HTTPS and proper CORS configuration.
5. Payment gateways: plug in API keys in `backend/config.py` and implement gateway flows (server-side) and webhooks.

---

## 9) Notes & Next steps

* This scaffolding is intentionally modular. For a production-ready system, you must:

  * Implement secure authentication (JWT/Session), password hashing (bcrypt), email verification and password-reset flows.
  * Add Role-based admin dashboard pages and API endpoints for product/order/user management.
  * Use object storage (S3-like) for digital files with signed URLs and expiry.
  * Integrate real payment gateways and verify payments server-side.
  * Replace demo JS product array with calls to `/api/products`.

If you want, I can convert the backend to PHP/MySQL (as in your tech planning) or provide a ready-to-run Docker Compose setup next.

---

*End of project scaffold.*
