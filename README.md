```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>ETERNALS • Status do Time</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&family=Poppins:wght@500;600;700;800&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#04070d;
  --card:#0a1120;
  --line:rgba(255,255,255,0.08);
  --text:#ffffff;
  --muted:#9fb0cf;
  --blue:#1e4fff;
  --blue2:#0f2ea3;
  --gold:#ffe08a;
  --gold2:#fff0b8;
  --shadow:0 20px 60px rgba(0,0,0,0.45);
}
*{margin:0;padding:0;box-sizing:border-box;}
html{scroll-behavior:smooth;}
body{
  font-family:Inter,sans-serif;
  color:var(--text);
  background:
    radial-gradient(circle at top left, rgba(30,79,255,0.20), transparent 25%),
    radial-gradient(circle at bottom right, rgba(255,224,138,0.06), transparent 20%),
    linear-gradient(180deg,#02040e 0%,#050a18 40%,#02040e 100%);
  overflow-x:hidden;
}
.bg{position:fixed;inset:0;overflow:hidden;pointer-events:none;z-index:-1;}
.blur1,.blur2{position:absolute;border-radius:999px;filter:blur(100px);opacity:.5;}
.blur1{width:340px;height:340px;background:rgba(30,79,255,0.28);top:-70px;left:-70px;}
.blur2{width:280px;height:280px;background:rgba(255,224,138,0.10);right:-80px;bottom:-80px;}
.container{width:min(1250px,calc(100% - 26px));margin:auto;padding:24px 0 40px;}
.hero,.about,.players{
  position:relative;overflow:hidden;border-radius:36px;
  border:1px solid var(--line);background:rgba(7,11,20,0.92);
  box-shadow:var(--shadow);padding:28px;margin-top:26px;
}
.hero{
  padding:34px;
  background:linear-gradient(145deg,rgba(8,13,28,0.97),rgba(10,18,40,0.93));
}
.hero::before,.about::before,.players::before{
  content:"";position:absolute;inset:0;
  background:linear-gradient(135deg,rgba(30,79,255,0.13),transparent 30%,transparent 70%,rgba(255,224,138,0.04));
  pointer-events:none;
}
.top{display:flex;justify-content:space-between;align-items:center;gap:24px;flex-wrap:wrap;position:relative;z-index:1;}
.brand{display:flex;align-items:center;gap:18px;}
.logo{width:88px;height:88px;border-radius:24px;object-fit:cover;border:1px solid rgba(255,255,255,0.1);box-shadow:0 0 30px rgba(30,79,255,0.30);}
.badge{
  display:inline-flex;align-items:center;gap:8px;padding:8px 14px;
  border-radius:999px;background:rgba(30,79,255,0.14);border:1px solid rgba(30,79,255,0.28);
  font-size:13px;font-weight:700;color:#dce8ff;margin-bottom:12px;
}
h1,h2,h3,.btn,.role{font-family:Poppins,sans-serif;}
h1{font-size:clamp(2.2rem,5vw,4rem);line-height:1;letter-spacing:-0.05em;font-weight:800;}
.description{margin-top:18px;max-width:900px;color:var(--muted);line-height:1.9;position:relative;z-index:1;}
.games-card{
  min-width:190px;padding:20px 24px;border-radius:28px;
  border:1px solid rgba(255,224,138,0.32);
  background:linear-gradient(180deg,rgba(255,224,138,0.16),rgba(10,17,32,0.94));
  text-align:center;box-shadow:0 18px 40px rgba(0,0,0,0.35),0 0 0 1px rgba(255,224,138,0.06) inset;
}
.games-label{display:block;font-size:.76rem;font-weight:700;letter-spacing:.16em;text-transform:uppercase;margin-bottom:8px;color:var(--gold2);}
.games-card strong{display:block;font-size:3.2rem;line-height:1;font-weight:800;letter-spacing:-0.08em;color:var(--gold);}
.games-card small{display:block;margin-top:8px;color:var(--muted);}
.buttons{display:flex;gap:14px;flex-wrap:wrap;margin-top:24px;position:relative;z-index:1;}
.btn{text-decoration:none;padding:15px 20px;border-radius:18px;font-weight:700;transition:.25s ease;border:1px solid transparent;}
.btn-primary{background:linear-gradient(135deg,var(--blue),var(--blue2));color:white;box-shadow:0 12px 30px rgba(30,79,255,0.28);}
.btn-primary:hover{transform:translateY(-2px);}
.btn-secondary{background:rgba(255,255,255,0.04);border-color:var(--line);color:white;}
.btn-secondary:hover{background:rgba(255,255,255,0.07);}
.btn-rank{
  background:linear-gradient(135deg,rgba(255,224,138,0.22),rgba(255,240,184,0.12));
  border-color:rgba(255,224,138,0.45);color:#fff4c9;
}
.btn-rank:hover{transform:translateY(-2px);box-shadow:0 16px 40px rgba(0,0,0,0.25);}
.btn-gallery{
  background:linear-gradient(135deg,rgba(30,79,255,0.22),rgba(15,46,163,0.18));
  border-color:rgba(30,79,255,0.5);color:#ccdaff;
}
.btn-gallery:hover{transform:translateY(-2px);box-shadow:0 16px 40px rgba(0,0,0,0.25);}
.stats{margin-top:30px;display:grid;grid-template-columns:repeat(3,1fr);gap:16px;position:relative;z-index:1;}
.stat{padding:22px;border-radius:24px;background:rgba(255,255,255,0.03);border:1px solid var(--line);}
.stat small{display:block;margin-bottom:8px;font-size:.72rem;text-transform:uppercase;letter-spacing:.08em;font-weight:700;color:var(--muted);}
.stat strong{font-size:1.1rem;line-height:1.4;}
.section-top{display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:12px;margin-bottom:20px;position:relative;z-index:1;}
.section-top h2{font-size:1.5rem;}
.about-box{
  border-radius:28px;padding:22px;
  border:1px solid rgba(30,79,255,0.16);
  background:linear-gradient(180deg,rgba(30,79,255,0.08),rgba(255,255,255,0.02));
  color:#b7c6e3;line-height:1.9;position:relative;z-index:1;
}
.coming-soon{
  position:relative;z-index:1;
  border-radius:28px;padding:40px 24px;
  border:1px dashed rgba(255,224,138,0.28);
  background:linear-gradient(180deg,rgba(255,224,138,0.06),rgba(30,79,255,0.04));
  text-align:center;
}
.coming-soon-icon{font-size:2.4rem;margin-bottom:14px;display:block;}
.coming-soon h3{font-family:Poppins,sans-serif;font-size:1.35rem;font-weight:700;color:var(--gold2);margin-bottom:10px;}
.coming-soon p{color:var(--muted);line-height:1.8;max-width:480px;margin:0 auto;}
.footer{margin-top:22px;text-align:center;color:var(--muted);}
@media(max-width:900px){.stats{grid-template-columns:1fr;}}
@media(max-width:640px){
  .hero,.about,.players{padding:20px;border-radius:28px;}
  .games-card{width:100%;}
  .logo{width:72px;height:72px;}
}
</style>
</head>
<body>
<div class="bg">
  <div class="blur1"></div>
  <div class="blur2"></div>
</div>
<main class="container">

  <section class="hero">
    <div class="top">
      <div class="brand">
        <img class="logo" src="https://i.imgur.com/2JUG8yz.png" alt="Logo Impact Zero">
        <div>
          <div class="badge">⚡ STATUS DO TIME • DISCORD</div>
          <h1>ETERNALS</h1>
        </div>
      </div>
      <div class="games-card">
        <span class="games-label">JOGOS</span>
        <strong>3</strong>
        <small>Partidas registradas</small>
      </div>
    </div>

    <p class="description">
      Somos um time com fé, foco e vontade de evoluir. 🔥 Queremos nos divertir, ganhar partidas, montar o time mais forte do jogo e buscar sempre a vitória. ⚽ Mais do que só vencer, queremos crescer juntos como equipe e manter a consistência em cada jogo. 🏆 Mentalidade: evolução + trabalho em equipe + vitória.
    </p>

    <div class="buttons">
      <a class="btn btn-primary" href="https://discord.gg/7m69JtHkj" target="_blank" rel="noopener noreferrer">Entrar no Discord</a>
      <a class="btn btn-secondary" href="#players">Nossos Jogadores</a>
      <a class="btn btn-rank" href="rank-players.html">RANK PLAYERS</a>
      <a class="btn btn-gallery" href="galeria-time.html">GALERIA DO TIME</a>
    </div>

    <div class="stats">
      <div class="stat">
        <small>Objetivo</small>
        <strong>Ser o time mais forte</strong>
      </div>
      <div class="stat">
        <small>Foco</small>
        <strong>Evolução em equipe</strong>
      </div>
      <div class="stat">
        <small>Mentalidade</small>
        <strong>Vitória + Consistência</strong>
      </div>
    </div>
  </section>

  <section class="about">
    <div class="section-top">
      <h2>O QUE É O ETERNALS</h2>
    </div>
    <div class="about-box">
      Somos um time com fé, foco e vontade de evoluir. 🔥 Queremos nos divertir, ganhar partidas, montar o time mais forte do jogo e buscar sempre a vitória. ⚽ Mais do que só vencer, queremos crescer juntos como equipe e manter a consistência em cada jogo. 🏆 Mentalidade: evolução + trabalho em equipe + vitória.
    </div>
  </section>

  <section class="players" id="players">
    <div class="section-top">
      <h2>⚽ Nossos Jogadores</h2>
    </div>
    <div class="coming-soon">
      <span class="coming-soon-icon">🕐</span>
      <h3>Informações sobre os jogadores em breve</h3>
      <p>Os perfis completos dos jogadores do ETERNALS estarão disponíveis em breve. Acompanhe nossas atualizações!</p>
    </div>
  </section>

  <div class="footer">✦ ETERNALS • Fé • Foco • Evolução • Vitória ✦</div>
</main>
</body>
</html>

```