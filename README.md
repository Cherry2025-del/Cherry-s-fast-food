<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8"/>
  <title>Menu — Cherry’s</title>
  <meta name="viewport" content="width=device-width, initial-scale=1"/>
  <link rel="stylesheet" href="css/main.css"/>
  <link rel="stylesheet" href="css/menu.css"/>
</head>
<body>
<header>
  <div class="header-inner">
    <img src="img/logo-cherrys.webp" alt="Cherry’s" class="logo">
  </div>
</header>
<main class="grid" id="catGrid"></main>
<footer>
  <p>Order via <a href="https://wa.me/22384124748" target="_blank" rel="noopener">WhatsApp 84 12 47 48</a></p>
  <p>© 2025 Cherry’s Fast Food — All Rights Reserved</p>
</footer>
<script src="js/data.js"></script>
<script>
  const grid=document.getElementById('catGrid');
  MENU.forEach(c=>{
    const card=document.createElement('a');
    card.className='card';
    card.href=`category.html#${c.id}`;
    card.innerHTML=`
      <img src="${c.img}" alt="${c.name}" loading="lazy">
      <h2>${c.name}</h2>
    `;
    grid.appendChild(card);
  });
</script>
</body>
</html>
5.  
CATEGORY GRID CSS (css/menu.css)
.grid{display:grid;gap:1rem;padding:5rem 1rem 2rem;max-width:var(--max);margin:auto} .card{position:relative;border-radius:var(--radius);overflow:hidden;background:var(--gray);transition:var(--trans)} .card img{width:100%;height:220px;object-fit:cover} .card h2{position:absolute;inset:auto 0 0 0;background:linear-gradient(to top,rgba(0,0,0,.8),transparent);padding:1rem;font-size:1.25rem} .card:hover{transform:scale(1.02);box-shadow:0 8px 20px rgba(229,9,20,.4)} @media(min-width:481px){.grid{grid-template-columns:repeat(2,1fr)}} @media(min-width:901px){.grid{grid-template-columns:repeat(3,1fr)}}
6.  
DYNAMIC CATEGORY PAGE (category.html)
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8"/>
  <title>Category — Cherry’s</title>
  <meta name="viewport" content="width=device-width, initial-scale=1"/>
  <link rel="stylesheet" href="css/main.css"/>
  <style>
    .hero{height:40vh;background:var(--img) center/cover no-repeat #000;display:flex;align-items:flex-end;padding:1rem}
    .hero h1{font-size:2rem;background:rgba(0,0,0,.6);padding:.5rem 1rem;border-radius:var(--radius)}
    .list{max-width:var(--max);margin:auto;padding:1rem}
    .item{display:flex;justify-content:space-between;align-items:center;padding:.75rem 0;border-bottom:1px solid #333}
    .item span:first-child{font-weight:600}
    .order{margin:2rem 0;text-align:center}
  </style>
</head>
<body>
<header>
  <div class="header-inner">
    <button class="back" onclick="history.back()">← Back</button>
    <img src="img/logo-cherrys.webp" alt="Cherry’s" class="logo">
  </div>
</header>
<div class="hero" id="topHero"><h1 id="catTitle"></h1></div>
<section class="list" id="itemList"></section>
<div class="order">
  <button onclick="orderWA()">Order via WhatsApp</button>
</div>
<footer>
  <p>Order via <a href="https://wa.me/22384124748" target="_blank" rel="noopener">WhatsApp 84 12 47 48</a></p>
  <p>© 2025 Cherry’s Fast Food — All Rights Reserved</p>
</footer>
<script src="js/data.js"></script>
<script>
  const hash=location.hash.slice(1);
  const cat=MENU.find(c=>c.id===hash);
  if(!cat){location='menu.html'}

  document.title=`${cat.name} — Cherry’s`;
  document.getElementById('catTitle').textContent=cat.name;
  document.getElementById('topHero').style.setProperty('--img',`url(${cat.img})`);

  const list=document.getElementById('itemList');
  cat.items.forEach(x=>{
    const div=document.createElement('div');
    div.className='item';
    div.innerHTML=`<span>${x.n}</span><span>${x.p}f</span>`;
    list.appendChild(div);
  });

  function orderWA(){
    window.open('https://wa.me/22384124748?text=Bonjour,%20je%20souhaite%20commander%20sur%20le%20menu%20'+encodeURIComponent(cat.name),'_blank');
  }
</script>
</body>
</html>
7.  
HOW TO RUN
1. 
Drop the files as shown.
2. 
Place your images in img/ (logo-cherrys.webp + cat-*.webp).
3. 
Open index.html — done.
Everything works offline; no server required for static assets.
8.  
EXTEND / PRODUCTION
 
Replace *.webp with your own high-res photos.
 
Add Google-fonts link if you want Poppins externally.
 
For SSR/SSG simply pre-render the three pages using the same data structure.
 
Compress images & enable gzip on server for 100/100 Lighthouse.
Enjoy building Cherry’s!
// js/data.js
const MENU = [
  {
    id: "fastfood",
    name: "Fast-food",
    img: "img/cat-fastfood.webp",
    items: [
      { n: "Gyros au poulet", p: 3000 },
      { n: "Gyros au bœuf", p: 2000 },
      { n: "Gyros Cherry's", p: 4500 },
      { n: "Sandwich viande", p: 1000 },
      { n: "Sandwich poulet", p: 1500 },
      { n: "Chawarma poulet", p: 2000 },
      { n: "Chawarma viande", p: 1500 },
      { n: "Hamburger", p: 2500 },
      { n: "Chicken burger", p: 3000 },
      { n: "Cherry's burger", p: 4000 },
      { n: "KFC", p: 4000 },
      { n: "Plat de nems (4 pièces)", p: 2500 },
      { n: "Tacos viande", p: 2500 },
      { n: "Tacos poulet", p: 3500 },
      { n: "Tacos Cherry's", p: 4500 },
      { n: "Big Sandwich", p: 10000 },
      { n: "Big Burger", p: 12500 },
    ],
  },
  {
    id: "pizzas",
    name: "Pizzas",
    img: "img/cat-pizza.webp",
    items: [
      { n: "Pizza Cherry's", p: 7000 },
      { n: "Pizza Margherita", p: 5000 },
      { n: "Pizza orientale", p: 6000 },
      { n: "Pizza végétarienne", p: 6000 },
      { n: "Pizza Kiss", p: 6500 },
    ],
  },
  {
    id: "grillades",
    name: "Grillades",
    img: "img/cat-grillades.webp",
    items: [
      { n: "Brochette de bœuf", p: 6000 },
      { n: "Brochette de poulet", p: 6000 },
      { n: "Brochette de capitaine", p: 7000 },
      { n: "1/2 poulet", p: 6000 },
    ],
  },
  {
    id: "mixtes",
    name: "Mixtes à partager",
    img: "img/cat-mixtes.webp",
    items: [
      {
        n: "Mixte fast-food (Tacos viande, Chawarma poulet, nems, KFC, Gyros Cherry's)",
        p: 15000,
      },
      { n: "Mixte grill (Brochette de bœuf, capitaine et 1/2 poulet)", p: 15000 },
    ],
  },
  {
    id: "cafe",
    name: "Café",
    img: "img/cat-cafe.webp",
    items: [
      { n: "Nespresso", p: 1500 },
      { n: "Cappuccino", p: 2000 },
      { n: "Frappuccino glacé", p: 2500 },
    ],
  },
  {
    id: "the",
    name: "Thé",
    img: "img/cat-the.webp",
    items: [
      { n: "Thé mixte", p: 1500 },
      { n: "Thé Cherry's", p: 1500 },
      { n: "Thé malien", p: 1000 },
    ],
  },
  {
    id: "mocktails",
    name: "Mocktails",
    img: "img/cat-mocktails.webp",
    items: [
      { n: "Ener Cherry's", p: 1500 },
      { n: "Virgin Mojito", p: 3000 },
      { n: "Virgin Colada", p: 3000 },
      { n: "Bora Bora", p: 3000 },
      { n: "San Francisco", p: 3000 },
      { n: "Pina Colada", p: 4000 },
    ],
  },
];
