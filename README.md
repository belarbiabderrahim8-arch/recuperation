<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="robots" content="noindex">
<title>Demande de récupération</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:system-ui,sans-serif;background:#f6f3ec;color:#1c2333}
header{background:#0a1428;color:#fff;padding:18px 16px}
header h1{margin:0;font-size:1.15rem}
main{max-width:480px;margin:0 auto;padding:16px}
.carte{background:#fff;border:1px solid #e3ddcf;border-radius:12px;padding:14px;margin-bottom:12px}
label{display:block;font-size:.85rem;font-weight:600;margin-bottom:4px}
input{width:100%;padding:11px;font-size:1rem;border:1px solid #c9c2b1;border-radius:8px;margin-bottom:10px}
.duree{display:flex;gap:10px}.duree>div{flex:1}
button{width:100%;padding:13px;font-size:1rem;font-weight:600;border-radius:8px;border:1px solid #0a1428;background:#fff;color:#0a1428;margin-bottom:10px;cursor:pointer}
button.principal{background:#1f7a5a;border-color:#1f7a5a;color:#fff}
button.retirer{border:0;color:#b03a48;padding:4px;margin:0}
#etat{font-weight:600;text-align:center}
</style>
</head>
<body>
<header><h1>Demande de récupération</h1></header>
<main>
<form id="f">
  <div class="carte">
    <label for="nom">Nom et prénom</label>
    <input id="nom" required>
  </div>
  <div id="jours"></div>
  <button type="button" id="ajouter">+ Ajouter un autre jour</button>
  <div class="carte">
    <label for="motif">Commentaire (facultatif)</label>
    <input id="motif" maxlength="120">
  </div>
  <button class="principal">Envoyer par WhatsApp</button>
  <button type="button" id="copier">Copier la demande</button>
  <p id="etat" role="status"></p>
</form>
</main>
<template id="t">
  <div class="carte jour">
    <label>Jour de récupération</label>
    <input type="date" class="d" required>
    <div class="duree">
      <div><label>Heures</label><input type="number" class="h" min="0" max="999" value="12" required></div>
      <div><label>Minutes</label><input type="number" class="m" min="0" max="59" value="0" required></div>
    </div>
    <button type="button" class="retirer">Retirer ce jour</button>
  </div>
</template>
<script>
const q = new URLSearchParams(location.search);
const $ = id => document.getElementById(id);
const tel = (q.get('w') || '').replace(/\D/g, '');
if (q.get('n')) { $('nom').value = q.get('n'); $('nom').readOnly = true; }

function ajouterJour() {
  const bloc = $('t').content.firstElementChild.cloneNode(true);
  bloc.querySelector('.retirer').onclick = () => { if ($('jours').children.length > 1) bloc.remove(); };
  $('jours').appendChild(bloc);
}
ajouterJour();
$('ajouter').onclick = ajouterJour;

function construire() {
  if (!$('f').reportValidity()) return null;
  const jours = [...document.querySelectorAll('.jour')].map(b => [
    b.querySelector('.d').value,
    (+b.querySelector('.h').value) * 60 + (+b.querySelector('.m').value)
  ]);
  if (jours.some(j => j[1] <= 0)) { $('etat').textContent = 'Indiquez une durée pour chaque jour.'; return null; }
  if (new Set(jours.map(j => j[0])).size !== jours.length) { $('etat').textContent = 'La même date est saisie deux fois.'; return null; }
  const data = { c: +(q.get('c') || 0), n: $('nom').value.trim(), j: jours, m: $('motif').value.trim() };
  const octets = new TextEncoder().encode(JSON.stringify(data));
  const code = btoa(String.fromCharCode(...octets));
  const lignes = jours.map(([d, min]) =>
    '- ' + d.split('-').reverse().join('/') + ' : ' + Math.floor(min / 60) + 'H' + String(min % 60).padStart(2, '0'));
  return ['Demande de récupération', data.n, ...lignes, data.m, 'RECUP1:' + code].filter(Boolean).join('\n');
}

$('f').onsubmit = e => {
  e.preventDefault();
  const texte = construire();
  if (!texte) return;
  location.href = 'https://wa.me/' + tel + '?text=' + encodeURIComponent(texte);
};
$('copier').onclick = async () => {
  const texte = construire();
  if (!texte) return;
  try { await navigator.clipboard.writeText(texte); $('etat').textContent = 'Copié. Envoyez-le à votre responsable.'; }
  catch (e) { prompt('Copiez ce texte :', texte); }
};
</script>
</body>
</html>
