import React, { useState } from "react";
import "./style.css";

const products = [
  { id: 1, name: "Wireless Gaming Mouse", price: 599, category: "Gaming", emoji: "🖱️" },
  { id: 2, name: "Bluetooth Earbuds", price: 899, category: "Mobile", emoji: "🎧" },
  { id: 3, name: "Mobile Stand", price: 249, category: "Mobile", emoji: "📱" },
  { id: 4, name: "Gym Resistance Band", price: 299, category: "Fitness", emoji: "💪" },
  { id: 5, name: "Gaming Headphones", price: 1199, category: "Gaming", emoji: "🎮" },
  { id: 6, name: "Hand Grip", price: 199, category: "Fitness", emoji: "🏋️" }
];

export default function App() {
  const [category, setCategory] = useState("All");
  const [selected, setSelected] = useState(null);
  const [offer, setOffer] = useState("");
  const [offers, setOffers] = useState([]);

  const filtered = category === "All"
    ? products
    : products.filter(p => p.category === category);

  function submitOffer(e) {
    e.preventDefault();

    if (!selected || Number(offer) <= 0) return;

    const newOffer = {
      id: Date.now(),
      product: selected.name,
      customerPrice: Number(offer),
      status: "Pending"
    };

    setOffers([newOffer, ...offers]);
    setSelected(null);
    setOffer("");
    alert("Your offer has been submitted!");
  }

  return (
    <div className="app">
      <header>
        <h1>BATTLE <span>BOX</span></h1>
        <p>Find your gear. Make your price.</p>
      </header>

      <section className="hero">
        <h2>YOUR PRICE. YOUR DEAL.</h2>
        <p>Choose your favourite product and make an offer.</p>
        <a href="#products">Explore Products ↓</a>
      </section>

      <nav>
        {["All", "Mobile", "Gaming", "Fitness"].map(item => (
          <button
            key={item}
            className={category === item ? "active" : ""}
            onClick={() => setCategory(item)}
          >
            {item}
          </button>
        ))}
      </nav>

      <main id="products" className="products">
        {filtered.map(product => (
          <article className="product" key={product.id}>
            <div className="emoji">{product.emoji}</div>
            <h3>{product.name}</h3>
            <p>Listed price: ₹{product.price}</p>
            <button onClick={() => setSelected(product)}>
              MAKE YOUR OFFER
            </button>
          </article>
        ))}
      </main>

      {selected && (
        <div className="modal">
          <form onSubmit={submitOffer}>
            <h2>{selected.name}</h2>
            <p>Listed price: ₹{selected.price}</p>
            <label>Your offer price (₹)</label>
            <input
              type="number"
              min="1"
              required
              value={offer}
              onChange={e => setOffer(e.target.value)}
              placeholder="Enter your price"
            />
            <button type="submit">Submit Offer</button>
            <button type="button" onClick={() => setSelected(null)}>
              Cancel
            </button>
          </form>
        </div>
      )}

      <section className="about">
        <h2>HOW IT WORKS</h2>
        <p>01. Choose a product</p>
        <p>02. Make your own offer</p>
        <p>03. Wait for the seller's response</p>
        <p>04. Confirm your order after acceptance</p>
      </section>

      <footer>
        <h2>BATTLE BOX</h2>
        <p>Smart shopping. Better deals.</p>
        <small>© 2026 BATTLE BOX</small>
      </footer>
    </div>
  );
}
