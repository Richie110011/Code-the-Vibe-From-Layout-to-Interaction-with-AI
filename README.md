<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>3-Card Product Gallery</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>Product Gallery</h1>
    <button id="theme-toggle">Toggle Theme</button>
  </header>

  <main class="gallery">
    <div class="card">
      <img src="https://via.placeholder.com/300x200" alt="Product 1">
      <h2>Product 1</h2>
      <p>Description for Product 1.</p>
      <button>Buy Now</button>
    </div>
    <div class="card">
      <img src="https://via.placeholder.com/300x200" alt="Product 2">
      <h2>Product 2</h2>
      <p>Description for Product 2.</p>
      <button>Buy Now</button>
    </div>
    <div class="card">
      <img src="https://via.placeholder.com/300x200" alt="Product 3">
      <h2>Product 3</h2>
      <p>Description for Product 3.</p>
      <button>Buy Now</button>
    </div>
  </main>

  <script src="script.js"></script>
</body>
</html>
:root {
  --bg-color: #fff;
  --text-color: #333;
  --card-bg: #f9f9f9;
  --card-hover: #e0e0e0;
}

body.dark {
  --bg-color: #121212;
  --text-color: #f1f1f1;
  --card-bg: #1e1e1e;
  --card-hover: #333;
}

body {
  margin: 0;
  font-family: Arial, sans-serif;
  background-color: var(--bg-color);
  color: var(--text-color);
  transition: background-color 0.5s ease, color 0.5s ease;
}

header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 1rem 2rem;
  background-color: var(--card-bg);
  transition: background-color 0.5s ease;
}

button {
  padding: 0.5rem 1rem;
  cursor: pointer;
  transition: background-color 0.3s ease, color 0.3s ease;
}

.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
  padding: 2rem;
}

.card {
  background-color: var(--card-bg);
  padding: 1rem;
  border-radius: 10px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
  text-align: center;
  transition: transform 0.3s ease, background-color 0.5s ease;
  opacity: 0;
  transform: translateY(20px);
  animation: fadeIn 0.5s forwards;
}

.card:nth-child(1) { animation-delay: 0.2s; }
.card:nth-child(2) { animation-delay: 0.4s; }
.card:nth-child(3) { animation-delay: 0.6s; }

.card:hover {
  transform: translateY(-10px);
  background-color: var(--card-hover);
}

.card img {
  width: 100%;
  border-radius: 10px;
}

.card h2 {
  margin: 0.5rem 0;
}

.card p {
  font-size: 0.9rem;
  margin-bottom: 1rem;
}

@keyframes fadeIn {
  to {
    opacity: 1;
    transform: translateY(0);
  }
}
const toggleBtn = document.getElementById('theme-toggle');

toggleBtn.addEventListener('click', () => {
  document.body.classList.toggle('dark');
});
