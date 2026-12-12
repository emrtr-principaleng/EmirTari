[index.html](https://github.com/user-attachments/files/36262567/index.html)
[style.css](https://github.com/user-attachments/files/36262570/style.css):root {
  --bg: #faf8f5;
  --text: #1a1a1a;
  --muted: #6b6b6b;
  --accent: #1d3bff;
  --kart: #ffffff;
  --cizgi: #ece8e1;
}

* { box-sizing: border-box; }

html { scroll-behavior: smooth; scroll-padding-top: 70px; }

body {
  margin: 0;
  background: var(--bg);
  color: var(--text);
  font-family: 'Inter', sans-serif;
  font-size: 1.1rem;
  line-height: 1.8;
}

h1, h2, h3 {
  font-family: 'Fraunces', serif;
  letter-spacing: -0.02em;
  line-height: 1.15;
  margin: 0 0 1rem;
}

a { color: var(--accent); text-underline-offset: 3px; }

/* ---------- Menü ---------- */
.menu {
  position: sticky;
  top: 0;
  z-index: 10;
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: center;
  gap: 0.5rem 1.5rem;
  padding: 0.8rem 1.5rem;
  background: rgba(250, 248, 245, 0.85);
  backdrop-filter: blur(10px);
  border-bottom: 1px solid var(--cizgi);
}

.logo {
  font-family: 'Fraunces', serif;
  font-weight: 700;
  color: var(--text);
  text-decoration: none;
}

.linkler { display: flex; flex-wrap: wrap; gap: 0.3rem 1.2rem; }

.linkler a {
  color: var(--muted);
  text-decoration: none;
  font-size: 0.95rem;
  transition: color 0.2s ease;
}

.linkler a:hover { color: var(--accent); }

/* ---------- Hero ---------- */
.hero-alan {
  background: linear-gradient(135deg, #e8ecff 0%, #faf8f5 60%);
}

.hero {
  min-height: 88vh;
  max-width: 800px;
  margin: 0 auto;
  padding: 2rem 1.5rem;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.hero h1 { font-size: clamp(2.6rem, 9vw, 4.8rem); }

.etiket {
  color: var(--accent);
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  font-size: 0.85rem;
  margin: 0 0 1rem;
}

.vizyon {
  font-size: 1.4rem;
  color: var(--muted);
  margin: 0 0 2rem;
}

.buton {
  align-self: flex-start;
  display: inline-block;
  background: var(--accent);
  color: #fff;
  padding: 0.8rem 1.6rem;
  border-radius: 999px;
  text-decoration: none;
  font-weight: 600;
  transition: transform 0.2s ease, opacity 0.2s ease;
}

.buton:hover { opacity: 0.88; transform: translateY(-2px); }

/* Hero giriş animasyonu */
@keyframes yukari {
  from { opacity: 0; transform: translateY(24px); }
  to   { opacity: 1; transform: translateY(0); }
}

.hero > * { animation: yukari 0.8s ease both; }
.hero > *:nth-child(2) { animation-delay: 0.15s; }
.hero > *:nth-child(3) { animation-delay: 0.3s; }
.hero > *:nth-child(4) { animation-delay: 0.45s; }

/* ---------- Bölümler ---------- */
main {
  max-width: 800px;
  margin: 0 auto;
  padding: 0 1.5rem;
}

section { padding: 4rem 0; }

h2 { font-size: 2rem; }

/* ---------- Kutular ---------- */
.kutular {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}

.kutu {
  background: var(--kart);
  padding: 1.5rem;
  border-radius: 12px;
  border: 1px solid var(--cizgi);
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}

.kutu:hover {
  transform: translateY(-6px);
  box-shadow: 0 12px 30px rgba(0, 0, 0, 0.08);
}

.kutu h3 { font-size: 1.25rem; }
.kutu p { margin: 0; color: var(--muted); font-size: 1rem; }
.kutu .alt { color: var(--accent); font-weight: 600; margin-bottom: 0.5rem; }

/* ---------- Yetenek etiketleri ---------- */
.etiketler {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-wrap: wrap;
  gap: 0.7rem;
}

.etiketler li {
  background: var(--kart);
  border: 1px solid var(--cizgi);
  padding: 0.4rem 1.1rem;
  border-radius: 999px;
  font-size: 0.95rem;
  font-weight: 600;
  transition: background 0.2s ease, color 0.2s ease;
}

.etiketler li:hover { background: var(--accent); color: #fff; }

/* ---------- Yol haritası ---------- */
.zaman {
  border-left: 2px solid var(--accent);
  padding-left: 1.5rem;
  display: grid;
  gap: 2rem;
}

.adim p { margin: 0; color: var(--muted); }

.yil {
  color: var(--accent);
  font-weight: 600;
  font-size: 0.85rem;
  text-transform: uppercase;
  letter-spacing: 0.1em;
}

/* ---------- Vizyon alıntısı ---------- */
.vizyon-bolumu { padding: 5rem 0; }

blockquote {
  margin: 0;
  padding-left: 1.25rem;
  border-left: 3px solid var(--accent);
  font-family: 'Fraunces', serif;
  font-size: clamp(1.5rem, 4.5vw, 2.2rem);
  line-height: 1.3;
}

/* ---------- Kaydırınca beliren efekt ---------- */
.reveal {
  opacity: 0;
  transform: translateY(30px);
  transition: opacity 0.7s ease, transform 0.7s ease;
}

.reveal.gorunur {
  opacity: 1;
  transform: translateY(0);
}

/* ---------- Alt kısım ---------- */
footer {
  text-align: center;
  color: var(--muted);
  padding: 2rem 1rem;
  font-size: 0.9rem;
  border-top: 1px solid var(--cizgi);
}

/* ---------- Büyük ekran ---------- */
@media (min-width: 768px) {
  .kutular { grid-template-columns: repeat(3, 1fr); }
  .menu { padding: 0.9rem 3rem; }
}

/* ---------- Hareketi azaltmayı tercih edenler ---------- */
@media (prefers-reduced-motion: reduce) {
  * { animation: none !important; transition: none !important; }
  .reveal { opacity: 1; transform: none; }
}
.iletisim-butonlari {
  display: flex;
  flex-wrap: wrap;
  gap: 0.8rem;
}
.buton.whatsapp {
  background: #25d366;
  color: #fff;
}
