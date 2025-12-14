<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<title>Calculadora Real França</title>

<style>
:root {
  --blue: rgb(255,0,0);
  --glow: rgba(255,0,0,.6);

  --bg-main: #000;
  --bg-card: rgba(5,5,5,.85);
  --text: #fff;
}

/* ===== BARRA SUPERIOR ===== */
.top-bar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin: 25px 0 35px;
  flex-wrap: wrap;
}

.top-bar .mode,
.top-bar .commission {
  margin: 0;
}

/* ===== TOTAIS LADO A LADO ===== */
.totals {
  margin-top: 40px;
}

.totals-row {
  display: flex;
  justify-content: center;
  gap: 80px; /* espaçamento considerável */
  flex-wrap: wrap;
}

.totals-box {
  text-align: center;
  font-size: 26px;
  color: #fff;
}

body {
  margin: 0;
  font-family: Arial, Helvetica, sans-serif;
  background: var(--bg-main);
  color: var(--text);
}

/* LOGO */
.logo {
  display: block;
  margin: 25px auto 10px;
  max-width: 320px;
}

/* CONTAINER */
.container {
  max-width: 1200px;
  margin: auto;
  padding: 20px;
}

/* GRID */
.grid {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 22px;
}

@media (max-width: 1100px) {
  .grid { grid-template-columns: repeat(3, 1fr); }
}
@media (max-width: 700px) {
  .grid { grid-template-columns: repeat(2, 1fr); }
}

/* CARD */
.item {
  background: var(--bg-card);
  border: 2px solid var(--blue);
  border-radius: 14px;
  padding: 16px;
  transition: .25s;
}

.item h3 {
  text-align: center;
  margin-bottom: 6px;
}

.item img {
  display: block;
  width: 90px;
  height: 90px;
  margin: 0 auto 10px;
}

.price {
  text-align: center;
  color: #fff;
  font-weight: bold;
  margin-bottom: 12px;
}

/* QTY */
.qty {
  display: flex;
  justify-content: center;
  gap: 8px;
}

.qty button {
  width: 38px;
  height: 38px;
  border-radius: 50%;
  border: 2px solid var(--blue);
  background: transparent;
  color: #fff;
  font-size: 20px;
  cursor: pointer;
}

.qty button:hover {
  background: var(--blue);
}

.qty input {
  width: 55px;
  background: #050505;
  color: #fff;
  text-align: center;
  border-radius: 8px;
  border: none;
}

/* ===== INPUT HUD LIMPO ===== */
.qty input {
  width: 55px;
  height: 38px;
  background: #050505;
  color: #fff;
  text-align: center;
  border-radius: 8px;
  border: none;
  outline: none;           /* remove borda branca */
  box-shadow: none;        /* remove glow do navegador */
  appearance: none;        /* padrão moderno */
  -webkit-appearance: none;
  -moz-appearance: textfield;
}

/* REMOVE SETINHAS (CHROME / EDGE / OPERA) */
.qty input::-webkit-inner-spin-button,
.qty input::-webkit-outer-spin-button {
  -webkit-appearance: none;
  margin: 0;
}

/* REMOVE BORDA AO FOCAR */
.qty input:focus {
  outline: none;
  box-shadow: 0 0 0 1px rgba(255,0,0,.6); /* opcional: foco vermelho sutil */
}

/* BOTÕES */
.mode, .commission {
  text-align: center;
  margin-bottom: 20px;
}

.mode button,
.commission button {
  padding: 10px 22px;
  margin: 5px;
  border-radius: 10px;
  border: 2px solid var(--blue);
  background: transparent;
  color: var(--text);
  cursor: pointer;
  transition: .3s;
}

.mode button.active,
.commission button.active,
.mode button:hover,
.commission button:hover {
  background: var(--blue);
  color: #fff;
}

/* TOTAIS */
.totals {
  margin-top: 30px;
  text-align: center;
  font-size: 26px;
  color: #fff;
}

.totals div {
  margin: 6px 0;
}
</style>
</head>

<body>

<img src="https://i.postimg.cc/9MGg7fN1/francasite2.png" class="logo">

<div class="container">

  <div class="top-bar">
    <div class="mode">
      <button class="active" onclick="setMode('parceria', event)">Com Parceria</button>
      <button onclick="setMode('sem', event)">Sem Parceria</button>
    </div>

    <div class="commission">
      <button class="active" onclick="setCommission(0, event)">0%</button>
      <button onclick="setCommission(10, event)">10%</button>
      <button onclick="setCommission(15, event)">15%</button>
      <button onclick="setCommission(20, event)">20%</button>
    </div>
  </div>

  <div class="grid" id="items"></div>

  <div class="totals">
    <div class="totals-row">
      <div class="totals-box">
        Total:<br>
        R$ <span id="total">0</span>
      </div>

      <div class="totals-box">
        Comissão:<br>
        R$ <span id="commissionValue">0</span>
      </div>

      <div class="totals-box">
        Depositar:<br>
        R$ <span id="depositValue">0</span>
      </div>
    </div>
  </div>

</div>

<script>
const clickSound = new Audio(
  "https://assets.mixkit.co/active_storage/sfx/2568/2568-preview.mp3"
);
clickSound.volume = 0.4;

let mode = "parceria";
let commissionPercent = 0;

const prices = {
  parceria: {
    Sniper: 10750, G36: 405, MTAR: 330, Remington: 330,
    AKS: 310, M4A1: 310, "Five Seven": 275, Glock: 225, Maconha: 300
  },
  sem: {
    Sniper: 12000, G36: 450, MTAR: 365, Remington: 365,
    AKS: 340, M4A1: 340, "Five Seven": 305, Glock: 250, Maconha: 350
  }
};

const images = {
  Sniper:"https://i.postimg.cc/s1dQW6FS/Sniper.png",
  G36:"https://i.postimg.cc/SNkzmPGf/G36.png",
  MTAR:"https://i.postimg.cc/g0JVm7GY/MTAR.png",
  Remington:"https://i.postimg.cc/jj5Ht1RR/Remington.png",
  AKS:"https://i.postimg.cc/rpm1MHqw/AKS.png",
  M4A1:"https://i.postimg.cc/rpm1MHqw/AKS.png",
  "Five Seven":"https://i.postimg.cc/VN6qmhzw/five.png",
  Glock:"https://i.postimg.cc/XvJf4Pn4/Glock.png",
  Maconha:"https://i.postimg.cc/zfBC8Qqz/Maconha.png"
};

function setMode(m, e) {
  mode = m;
  document.querySelectorAll(".mode button").forEach(b => b.classList.remove("active"));
  e.target.classList.add("active");
  render();
}

function setCommission(value, e) {
  commissionPercent = value;
  document.querySelectorAll(".commission button").forEach(b => b.classList.remove("active"));
  e.target.classList.add("active");
  calculate();
}

function render() {
  items.innerHTML = "";
  for (const item in prices[mode]) {
    items.innerHTML += `
      <div class="item">
        <h3>${item}</h3>
        <img src="${images[item]}">
        <div class="price">R$ ${prices[mode][item]}</div>
        <div class="qty">
          <button onclick="changeQty(this,-1)">−</button>
          <input type="number" min="0" value="0" data-item="${item}" oninput="calculate()">
          <button onclick="changeQty(this,1)">+</button>
        </div>
      </div>`;
  }
  calculate();
}

function changeQty(btn, delta) {
  clickSound.currentTime = 0;
  clickSound.play();
  const input = btn.parentElement.querySelector("input");
  input.value = Math.max(0, Number(input.value) + delta);
  calculate();
}

function calculate() {
  let total = 0;
  document.querySelectorAll("[data-item]").forEach(i => {
    total += i.value * prices[mode][i.dataset.item];
  });

  const commissionValue = total * (commissionPercent / 100);
  const depositValue = total - commissionValue;

  totalEl.innerText = total.toLocaleString("pt-BR");
  commissionEl.innerText = commissionValue.toLocaleString("pt-BR");
  depositEl.innerText = depositValue.toLocaleString("pt-BR");
}

const items = document.getElementById("items");
const totalEl = document.getElementById("total");
const commissionEl = document.getElementById("commissionValue");
const depositEl = document.getElementById("depositValue");

render();
</script>

</body>
</html>
