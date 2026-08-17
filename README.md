# E-Commerce-Web-Application
// ==========================================
// 1. BACKEND: server.js
// Setup: npm init -y && npm install express mongoose cors dotenv bcryptjs jsonwebtoken
// ==========================================

const express = require('express');
const mongoose = require('mongoose');
const cors = require('cors');
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');
require('dotenv').config();

const app = express();
app.use(express.json());
app.use(cors());

const JWT_SECRET = process.env.JWT_SECRET || 'ecomsecretkey';
const MONGO_URI = process.env.MONGO_URI || 'mongodb://127.0.0.1:27017/ecommerce';

// --- Auth & Role Middlewares ---
const verifyToken = (req, res, next) => {
  const token = req.header('Authorization')?.replace('Bearer ', '');
  if (!token) return res.status(401).json({ error: 'Access denied' });
  try {
    req.user = jwt.verify(token, JWT_SECRET);
    next();
  } catch (err) {
    res.status(400).json({ error: 'Invalid token' });
  }
};

const verifyAdmin = (req, res, next) => {
  if (req.user.role !== 'admin') return res.status(403).json({ error: 'Admin access required' });
  next();
};

// --- Models ---
const User = mongoose.model('User', new mongoose.Schema({
  name: String,
  email: { type: String, unique: true, required: true },
  password: { type: String, required: true },
  role: { type: String, enum: ['customer', 'admin'], default: 'customer' }
}));

const Product = mongoose.model('Product', new mongoose.Schema({
  title: { type: String, required: true },
  price: { type: Number, required: true },
  stock: { type: Number, default: 0 }
}));

const Order = mongoose.model('Order', new mongoose.Schema({
  user: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
  items: [{ 
    product: { type: mongoose.Schema.Types.ObjectId, ref: 'Product' }, 
    quantity: Number, 
    price: Number 
  }],
  totalAmount: Number,
  status: { type: String, enum: ['Processing', 'Shipped', 'Delivered'], default: 'Processing' }
}, { timestamps: true }));

// --- Auth Routes ---
app.post('/api/auth/register', async (req, res) => {
  try {
    const { name, email, password, role } = req.body;
    const existing = await User.findOne({ email });
    if (existing) return res.status(400).json({ error: 'Email already registered' });

    const hashedPassword = await bcrypt.hash(password, 10);
    const user = new User({ name, email, password: hashedPassword, role: role || 'customer' });
    await user.save();
    res.status(201).json({ message: 'User registered successfully' });
  } catch (err) {
    res.status(500).json({ error: 'Registration failed' });
  }
});

app.post('/api/auth/login', async (req, res) => {
  try {
    const { email, password } = req.body;
    const user = await User.findOne({ email });
    if (!user || !(await bcrypt.compare(password, user.password))) {
      return res.status(400).json({ error: 'Invalid credentials' });
    }
    const token = jwt.sign({ userId: user._id, role: user.role, name: user.name }, JWT_SECRET);
    res.json({ token, user: { id: user._id, name: user.name, role: user.role } });
  } catch (err) {
    res.status(500).json({ error: 'Login failed' });
  }
});

// --- Product Routes ---
app.get('/api/products', async (req, res) => {
  const products = await Product.find();
  res.json(products);
});

app.post('/api/products', verifyToken, verifyAdmin, async (req, res) => {
  try {
    const product = new Product(req.body);
    await product.save();
    res.status(201).json(product);
  } catch (err) {
    res.status(400).json({ error: 'Failed to create product' });
  }
});

// --- Order Routes ---
app.post('/api/orders', verifyToken, async (req, res) => {
  try {
    const { items } = req.body; // Array of { product: id, quantity: n, price: p }
    const totalAmount = items.reduce((acc, item) => acc + item.price * item.quantity, 0);
    
    const order = new Order({
      user: req.user.userId,
      items,
      totalAmount
    });
    await order.save();
    res.status(201).json(order);
  } catch (err) {
    res.status(500).json({ error: 'Failed to place order' });
  }
});

app.get('/api/orders', verifyToken, async (req, res) => {
  // Admin views all orders; Customers view their own orders
  const query = req.user.role === 'admin' ? {} : { user: req.user.userId };
  const orders = await Order.find(query).populate('items.product').sort({ createdAt: -1 });
  res.json(orders);
});

mongoose.connect(MONGO_URI)
  .then(() => app.listen(5000, () => console.log('E-Commerce backend running on port 5000')))
  .catch(err => console.error('MongoDB error:', err));


// ==========================================
// 2. FRONTEND: App.jsx (React)
// Setup: npm create vite@latest frontend -- --template react && cd frontend && npm i
// ==========================================

import React, { useState, useEffect } from 'react';

export default function App() {
  const [token, setToken] = useState(localStorage.getItem('token') || '');
  const [user, setUser] = useState(JSON.parse(localStorage.getItem('user') || '{}'));
  const [products, setProducts] = useState([]);
  const [cart, setCart] = useState([]);
  const [orders, setOrders] = useState([]);
  const [view, setView] = useState('catalog');

  const [form, setForm] = useState({ email: '', password: '', name: '', role: 'customer' });
  const [isRegister, setIsRegister] = useState(false);
  const [newProd, setNewProd] = useState({ title: '', price: '', stock: '' });

  const API_URL = 'http://localhost:5000/api';

  useEffect(() => {
    fetchProducts();
    if (token) fetchOrders();
  }, [token]);

  const fetchProducts = async () => {
    const res = await fetch(`${API_URL}/products`);
    const data = await res.json();
    setProducts(data);
  };

  const fetchOrders = async () => {
    const res = await fetch(`${API_URL}/orders`, {
      headers: { Authorization: `Bearer ${token}` }
    });
    if (res.ok) {
      const data = await res.json();
      setOrders(data);
    }
  };

  const handleAuth = async (e) => {
    e.preventDefault();
    const endpoint = isRegister ? '/auth/register' : '/auth/login';
    const res = await fetch(`${API_URL}${endpoint}`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(form)
    });
    const data = await res.json();
    if (res.ok) {
      if (!isRegister) {
        localStorage.setItem('token', data.token);
        localStorage.setItem('user', JSON.stringify(data.user));
        setToken(data.token);
        setUser(data.user);
      } else {
        alert('Registered! Please login.');
        setIsRegister(false);
      }
    } else alert(data.error);
  };

  const addToCart = (product) => {
    const existing = cart.find(item => item._id === product._id);
    if (existing) {
      setCart(cart.map(item => item._id === product._id ? { ...item, quantity: item.quantity + 1 } : item));
    } else {
      setCart([...cart, { ...product, quantity: 1 }]);
    }
  };

  const checkout = async () => {
    const items = cart.map(item => ({ product: item._id, quantity: item.quantity, price: item.price }));
    const res = await fetch(`${API_URL}/orders`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        Authorization: `Bearer ${token}`
      },
      body: JSON.stringify({ items })
    });
    if (res.ok) {
      alert('Order placed successfully!');
      setCart([]);
      fetchOrders();
      setView('orders');
    }
  };

  const addProduct = async (e) => {
    e.preventDefault();
    const res = await fetch(`${API_URL}/products`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        Authorization: `Bearer ${token}`
      },
      body: JSON.stringify({ ...newProd, price: Number(newProd.price), stock: Number(newProd.stock) })
    });
    if (res.ok) {
      setNewProd({ title: '', price: '', stock: '' });
      fetchProducts();
    }
  };

  const logout = () => {
    localStorage.clear();
    setToken('');
    setUser({});
    setCart([]);
  };

  if (!token) {
    return (
      <div style={{ maxWidth: '400px', margin: '50px auto', fontFamily: 'sans-serif', padding: '20px' }}>
        <h2>{isRegister ? 'Register' : 'Login'}</h2>
        <form onSubmit={handleAuth} style={{ display: 'flex', flexDirection: 'column', gap: '10px' }}>
          {isRegister && (
            <>
              <input placeholder="Name" value={form.name} onChange={e => setForm({...form, name: e.target.value})} required />
              <select value={form.role} onChange={e => setForm({...form, role: e.target.value})}>
                <option value="customer">Customer</option>
                <option value="admin">Admin</option>
              </select>
            </>
          )}
          <input type="email" placeholder="Email" value={form.email} onChange={e => setForm({...form, email: e.target.value})} required />
          <input type="password" placeholder="Password" value={form.password} onChange={e => setForm({...form, password: e.target.value})} required />
          <button type="submit">{isRegister ? 'Sign Up' : 'Sign In'}</button>
        </form>
        <button style={{ marginTop: '10px' }} onClick={() => setIsRegister(!isRegister)}>
          Switch to {isRegister ? 'Login' : 'Register'}
        </button>
      </div>
    );
  }

  return (
    <div style={{ maxWidth: '800px', margin: '20px auto', fontFamily: 'sans-serif', padding: '20px' }}>
      <header style={{ display: 'flex', justifyContent: 'space-between', borderBottom: '1px solid #ccc', paddingBottom: '10px' }}>
        <div>
          <span>Welcome, <strong>{user.name}</strong> ({user.role})</span>
        </div>
        <nav style={{ display: 'flex', gap: '10px' }}>
          <button onClick={() => setView('catalog')}>Catalog</button>
          <button onClick={() => setView('cart')}>Cart ({cart.reduce((a, b) => a + b.quantity, 0)})</button>
          <button onClick={() => setView('orders')}>Orders</button>
          {user.role === 'admin' && <button onClick={() => setView('admin')}>Admin Panel</button>}
          <button onClick={logout}>Logout</button>
        </nav>
      </header>

      {view === 'catalog' && (
        <div style={{ marginTop: '20px' }}>
          <h2>Products</h2>
          <div style={{ display: 'grid', gridTemplateColumns: '1fr 1fr', gap: '15px' }}>
            {products.map(p => (
              <div key={p._id} style={{ border: '1px solid #ddd', padding: '15px', borderRadius: '5px' }}>
                <h3>{p.title}</h3>
                <p>Price: ${p.price}</p>
                <button onClick={() => addToCart(p)}>Add to Cart</button>
              </div>
            ))}
          </div>
        </div>
      )}

      {view === 'cart' && (
        <div style={{ marginTop: '20px' }}>
          <h2>Your Cart</h2>
          {cart.length === 0 ? <p>Cart is empty</p> : (
            <>
              {cart.map(item => (
                <div key={item._id} style={{ display: 'flex', justifyContent: 'space-between', padding: '10px 0' }}>
                  <span>{item.title} (x{item.quantity})</span>
                  <span>${item.price * item.quantity}</span>
                </div>
              ))}
              <h3>Total: ${cart.reduce((a, b) => a + b.price * b.quantity, 0)}</h3>
              <button onClick={checkout}>Place Order</button>
            </>
          )}
        </div>
      )}

      {view === 'orders' && (
        <div style={{ marginTop: '20px' }}>
          <h2>{user.role === 'admin' ? 'All Customer Orders' : 'My Orders'}</h2>
          {orders.map(order => (
            <div key={order._id} style={{ border: '1px solid #eee', padding: '10px', margin: '10px 0' }}>
              <p><strong>Order ID:</strong> {order._id}</p>
              <p><strong>Status:</strong> {order.status}</p>
              <p><strong>Total:</strong> ${order.totalAmount}</p>
            </div>
          ))}
        </div>
      )}

      {view === 'admin' && user.role === 'admin' && (
        <div style={{ marginTop: '20px' }}>
          <h2>Admin - Add Product</h2>
          <form onSubmit={addProduct} style={{ display: 'flex', flexDirection: 'column', gap: '10px', maxWidth: '300px' }}>
            <input placeholder="Title" value={newProd.title} onChange={e => setNewProd({...newProd, title: e.target.value})} required />
            <input type="number" placeholder="Price" value={newProd.price} onChange={e => setNewProd({...newProd, price: e.target.value})} required />
            <input type="number" placeholder="Stock" value={newProd.stock} onChange={e => setNewProd({...newProd, stock: e.target.value})} required />
            <button type="submit">Create Product</button>
          </form>
        </div>
      )}
    </div>
  );
}
