<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Stéphanot GOSINARY · Frontend / Full-Stack</title>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;700&family=Space+Mono:wght@700&display=swap">
<style>
:root{
  --bg:#fff4d6;--card:#ffffff;--ink:#000000;--line:#000000;--shadow:#000000;
  --yellow:#ffde59;--pink:#ff90e8;--violet:#a388ee;--green:#23a094;--red:#ff6b6b;--blue:#6bb8ff;
  --on-accent:#000000;
  box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme:dark){
  :root:not([data-theme="light"]){--bg:#15131a;--card:#23202b;--ink:#ffffff;--line:#ffffff;--shadow:#ffffff;}
}
:root[data-theme="dark"]{--bg:#15131a;--card:#23202b;--ink:#ffffff;--line:#ffffff;--shadow:#ffffff;}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font-family:"Space Grotesk",Arial,Helvetica,sans-serif;font-weight:500;line-height:1.5;
  background-image:radial-gradient(var(--line) 1.2px,transparent 1.2px);background-size:22px 22px;background-position:0 0}
.wrap{max-width:1000px;margin:0 auto;padding:24px 16px 56px}
a{color:inherit}
.box{background:var(--card);border:4px solid var(--line);box-shadow:8px 8px 0 var(--shadow);padding:20px}
.tag{display:inline-block;border:3px solid var(--line);padding:4px 12px;font-family:"Space Mono",Courier New,monospace;font-weight:700;text-transform:uppercase;font-size:.8rem;color:var(--on-accent);box-shadow:4px 4px 0 var(--shadow)}
.y{background:var(--yellow)}.p{background:var(--pink)}.v{background:var(--violet)}.g{background:var(--green)}.r{background:var(--red)}.b{background:var(--blue)}
h1{font-size:clamp(2rem,7vw,4rem);line-height:1;margin:12px 0;text-transform:uppercase;font-weight:700;letter-spacing:-1px}
h1 span{background:var(--yellow);color:var(--on-accent);padding:0 8px;border:4px solid var(--line);display:inline-block;transform:rotate(-1.5deg);box-shadow:6px 6px 0 var(--shadow)}
h2{font-size:1.6rem;text-transform:uppercase;margin:0 0 16px;display:inline-block;background:var(--pink);color:var(--on-accent);border:4px solid var(--line);padding:2px 14px;box-shadow:6px 6px 0 var(--shadow);font-weight:700}
section{margin-top:44px}
.hero{display:grid;grid-template-columns:140px 1fr;gap:24px;align-items:center;background:var(--violet);color:var(--on-accent)}
.avatar{width:140px;height:140px;background:var(--yellow);border:4px solid var(--line);box-shadow:6px 6px 0 var(--shadow);display:grid;place-items:center;font-size:3.2rem;font-weight:700;color:var(--on-accent);transform:rotate(3deg)}
.row{display:flex;flex-wrap:wrap;gap:12px;margin-top:12px}
.btn{display:inline-block;text-decoration:none;font-weight:700;text-transform:uppercase;padding:10px 18px;border:4px solid var(--line);box-shadow:6px 6px 0 var(--shadow);color:var(--on-accent);transition:transform .08s,box-shadow .08s}
.btn:hover{transform:translate(6px,6px);box-shadow:0 0 0 var(--shadow)}
.quote{background:var(--yellow);color:var(--on-accent);font-size:1.2rem;font-weight:700}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:20px}
.stat{text-align:center;color:var(--on-accent);border:4px solid var(--line);box-shadow:8px 8px 0 var(--shadow);padding:16px}
.stat b{display:block;font-size:3rem;line-height:1;font-weight:700}
.stat small{font-family:"Space Mono",Courier New,monospace;font-weight:700;text-transform:uppercase;font-size:.75rem}
.stack h3{margin:18px 0 8px;text-transform:uppercase;font-size:1rem}
.projects{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:24px}
.proj{color:var(--on-accent);display:flex;flex-direction:column;gap:10px}
.proj .row{margin-top:auto;padding-top:6px}
.proj .btn{padding:6px 12px;font-size:.85rem;box-shadow:4px 4px 0 var(--shadow)}
.proj .btn:hover{transform:translate(4px,4px);box-shadow:0 0 0 var(--shadow)}
.proj h3{margin:0;text-transform:uppercase;font-size:1.15rem;word-break:break-word}
.proj p{margin:0}
.cta{background:var(--green);color:var(--on-accent);text-align:center}
.cta h2{background:var(--yellow)}
footer{margin-top:36px;text-align:center;font-family:"Space Mono",Courier New,monospace;font-size:.8rem}
@media (max-width:640px){
  .hero{grid-template-columns:1fr;text-align:left}
  .avatar{width:110px;height:110px;font-size:2.4rem}
}
</style>
</head>
<body>
<div class="wrap">

  <header class="box hero">
    <div class="avatar">SG</div>
    <div>
      <span class="tag y">Building in public</span>
      <h1><span>Stéphanot</span><br>Gosinary N.</h1>
      <p><b>Frontend / Full-Stack Engineer</b> · Tanambao, Madagascar · École Nationale d’Informatique</p>
      <div class="row">
        <a class="btn y" href="https://github.com/stephdev35mg">GitHub</a>
        <a class="btn p" href="http://stephgosinary.vercel.app/">Website</a>
      </div>
    </div>
  </header>

  <section>
    <div class="box quote">« CODE FOR PASSION » — Je construis des interfaces nettes, des API solides et des apps mobiles qui marchent. J’apprends le DevOps et je partage mon travail en public.</div>
  </section>

  <section class="stack">
    <h2>Stack</h2>
    <div class="box">
      <h3>Langages</h3>
      <div class="row"><span class="tag y">TypeScript</span><span class="tag p">JavaScript</span><span class="tag v">Dart</span><span class="tag g">CSS</span><span class="tag r">HTML</span></div>
      <h3>Frameworks</h3>
      <div class="row"><span class="tag r">NestJS</span><span class="tag y">React Native</span><span class="tag v">Expo</span></div>
      <h3>DevOps &amp; Cloud</h3>
      <div class="row"><span class="tag g">DevOps</span><span class="tag p">GCP</span><span class="tag b">Vercel</span></div>
    </div>
  </section>

  <section>
    <h2>Preuves</h2>
    <div class="stats">
      <div class="stat y"><b>9</b><small>Repos</small></div>
      <div class="stat p"><b>1</b><small>Star</small></div>
      <div class="stat v"><b>78</b><small>Contributions</small></div>
      <div class="stat g"><b>4</b><small>Followers</small></div>
      <div class="stat r"><b>21</b><small>Jours actifs</small></div>
    </div>
  </section>

  <section>
    <h2>Projets</h2>
    <div class="projects">
      <div class="box proj y">
        <h3>Tikeko-App</h3><p>Application mobile de réservation de tickets avec QR Code pour l’ENS Fianarantsoa : authentification, réservation, paiement et back-office complet.</p>
        <div class="row"><a class="btn p" href="https://tikeko-app-ens.netlify.app/">Voir le projet</a></div>
      </div>
      <div class="box proj p">
        <h3>My Show App</h3><p>Application mobile Android &amp; iOS de réservation de billets pour concerts, spectacles et événements, avec billets numériques.</p>
        <div class="row"><a class="btn y" href="https://play.google.com/store/apps/details?id=my.show.com&amp;hl=fr">Google Play</a><a class="btn b" href="https://apps.apple.com/fr/app/my-show-app/id6761007454">App Store</a></div>
      </div>
      <div class="box proj b">
        <h3>Designiko</h3><p>Outil pour développeurs front-end : trouver une couleur primary et des fonts modernes en temps réel, avec maquette mobile.</p>
        <div class="row"><a class="btn y" href="https://designiko.vercel.app/">Voir le projet</a></div>
      </div>
      <div class="box proj g">
        <h3>Teranova</h3><p>Application développée en 24h au Webcup Madagascar, pensée pour répondre aux besoins des habitants de la ville Teranova.</p>
        <div class="row"><a class="btn y" href="https://devenift.madagascar.webcup.hodi.cloud/">Voir le projet</a></div>
      </div>
      <div class="box proj v">
        <h3>Application Web Vétérinaire</h3><p>Plateforme de gestion vétérinaire : suivi des animaux, dossiers médicaux et administratifs, recherche et export. Next.js et TypeScript.</p>
      </div>
      <div class="box proj r">
        <h3>The-EndPage</h3><p>Plateforme web de vote interactif qui met en avant les meilleures créations et fait découvrir de nouveaux talents.</p>
      </div>
      <div class="box proj y">
        <h3>Fanorona</h3><p>Jeu traditionnel malgache en version web interactive, avec animations et logique stratégique fidèle au jeu original.</p>
        <div class="row"><a class="btn p" href="https://fanoronasteph.vercel.app/jouer">Jouer</a></div>
      </div>
      <div class="box proj p">
        <h3>Crediko</h3><p>Application mobile Flutter qui scanne les cartes de recharge (Yas, Airtel, Orange) avec Google ML Kit pour simplifier la recharge.</p>
        <div class="row"><a class="btn y" href="https://scan-crediko.vercel.app/">Voir le projet</a></div>
      </div>
      <div class="box proj b">
        <h3>Gestion des Stocks &amp; Livraisons</h3><p>Application web de suivi des stocks, des commandes, des mouvements de stock et des livraisons en temps réel.</p>
      </div>
      <div class="box proj g">
        <h3>Gestion des Stagiaires</h3><p>Projet universitaire en Laravel et React : présences, performances et rapports de stage.</p>
      </div>
      <div class="box proj v">
        <h3>Mini Shop</h3><p>Projet universitaire e-commerce : produits, panier et commandes, avec backend FastAPI et documentation Swagger UI.</p>
      </div>
    </div>
  </section>

  <section>
    <div class="box cta">
      <h2>Parlons du prochain build</h2>
      <p><b>Ouvert aux équipes sérieuses, aux produits ambitieux et au travail d’ingénierie utile.</b></p>
      <div class="row" style="justify-content:center">
        <a class="btn y" href="https://github.com/stephdev35mg">GitHub</a>
        <a class="btn p" href="http://stephgosinary.vercel.app/">Website</a>
      </div>
    </div>
  </section>

  <footer>© Stéphanot Gosinary Nomenjanahary · stephdev35mg</footer>
</div>
</body>
</html>
