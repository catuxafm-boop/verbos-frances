<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Je révise les verbes</title>
  <style>
    :root {
      font-family: system-ui, sans-serif;
      color: #20243a;
      background: #f3f5fb;
    }
    body { max-width: 1050px; margin: auto; padding: 24px; }
    h1, h2, h3 { color: #343c80; }
    button, select, input {
      font: inherit; padding: 9px 12px; border: 1px solid #c9cde0;
      border-radius: 8px; background: white;
    }
    button { cursor: pointer; background: #424db0; color: white; border: 0; }
    button:hover { background: #303a91; }
    .menu, .controls { display: flex; flex-wrap: wrap; gap: 10px; margin: 16px 0; }
    .menu button { min-height: 60px; flex: 1 1 230px; }
    section { background: white; padding: 20px; border-radius: 14px; margin: 18px 0; }
    .hidden { display: none; }
    .status { padding: 12px; background: #eef0ff; border-radius: 8px; }
    .table-wrap { overflow-x: auto; }
    table { border-collapse: collapse; width: 100%; margin: 12px 0 24px; }
    th, td { padding: 9px; border: 1px solid #dfe2ed; text-align: left; }
    th { background: #f0f1fa; }
    td input { width: min(100%, 340px); box-sizing: border-box; }
    .correct { background: #e4f7e9; }
    .incorrect { background: #ffebeb; }
    .answer { font-weight: 600; }
    .muted { color: #62677b; }
    #quizQuestion { font-size: 1.2rem; font-weight: 650; }
  </style>
</head>
<body>
  <h1>Je révise les verbes</h1>
  <p>Verbes : broyer, conclure, créer, croître, cueillir, envoyer, jeter et mourir.</p>
  <p id="status" class="status">Chargement des conjugaisons…</p>

  <nav class="menu" aria-label="Choisir une activité">
    <button onclick="showSection('consultation')">1. Voir les tableaux de verbes</button>
    <button onclick="showSection('exercise')">2. Compléter un tableau</button>
    <button onclick="showSection('quiz')">3. Questions au hasard</button>
  </nav>

  <section id="consultation" class="hidden">
    <h2>Tableaux de conjugaison</h2>
    <div class="controls">
      <label>Verbe :
        <select id="viewVerb"></select>
      </label>
      <label>Mode :
        <select id="viewMood"></select>
      </label>
    </div>
    <div id="allTables"></div>
  </section>

  <section id="exercise" class="hidden">
    <h2>À toi de compléter</h2>
    <p class="muted">Écris la conjugaison complète dans chaque case, puis clique sur « Corriger ».</p>
    <div class="controls">
      <label>Verbe :
        <select id="exerciseVerb"></select>
      </label>
      <label>Mode :
        <select id="exerciseMood"></select>
      </label>
      <label>Temps :
        <select id="exerciseTense"></select>
      </label>
    </div>
    <div id="exerciseTable"></div>
    <button id="correctButton">Corriger</button>
    <p id="exerciseResult" aria-live="polite"></p>
  </section>

  <section id="quiz" class="hidden">
    <h2>Question au hasard</h2>
    <p id="quizQuestion">Clique sur « Nouvelle question » pour commencer.</p>
    <input id="quizAnswer" type="text" placeholder="Écris ta réponse" autocomplete="off">
    <button id="checkQuiz">Vérifier</button>
    <button id="newQuestion">Nouvelle question</button>
    <p id="quizResult" aria-live="polite"></p>
  </section>

  <footer class="muted">
    Données de conjugaison : <a href="https://github.com/MyFrenchLLC/french-conjugation-api" target="_blank" rel="noreferrer">API My-French</a>.
  </footer>

<script>
const VERBS = ["broyer", "conclure", "créer", "croître", "cueillir", "envoyer", "jeter", "mourir"];
const API = "https://conjugaison.my-french.com/api-public.php?v=";
const PERSONS = ["je", "tu", "il/elle/on", "nous", "vous", "ils/elles"];
let data = {};
let quizItem = null;

const $ = id => document.getElementById(id);

function showSection(id) {
  document.querySelectorAll("main section, body > section").forEach(s => s.classList.add("hidden"));
  $(id).classList.remove("hidden");
}

function safeText(value) {
  return String(value ?? "").replace(/[&<>"']/g, ch =>
    ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[ch])
  );
}

function normalize(value) {
  return String(value || "")
    .toLocaleLowerCase("fr")
    .trim()
    .replace(/[’‘`]/g, "'")
    .replace(/\s+/g, " ");
}

// Accepte soit la forme complète (« je broie »), soit seulement la conjugaison
// (« broie ») quand le pronom est déjà indiqué dans le tableau.
function matches(userValue, expected) {
  const given = normalize(userValue);
  const full = normalize(expected);
  const withoutPronoun = full.replace(/^(je|j'|tu|il|elle|on|nous|vous|ils|elles)\s*/i, "");
  return given === full || given === withoutPronoun;
}

function isFormList(value) {
  return Array.isArray(value) && value.every(item =>
    typeof item === "string" || (item && typeof item === "object")
  );
}

// Convertit les temps et modes reçus en une liste uniforme de tableaux.
function getTables(verb, moodFilter = "") {
  const moods = data[verb]?.moods || {};
  const result = [];
  for (const [mood, tenses] of Object.entries(moods)) {
    if (moodFilter && mood !== moodFilter) continue;
    if (!tenses || typeof tenses !== "object") continue;
    for (const [tense, forms] of Object.entries(tenses)) {
      if (isFormList(forms)) {
        result.push({ mood, tense, forms: forms.map(f =>
          typeof f === "string" ? f : (f.form || f.text || JSON.stringify(f))
        )});
      }
    }
  }
  return result;
}

function fillSelect(select, values) {
  select.innerHTML = values.map(v =>
    `<option value="${safeText(v.value)}">${safeText(v.label)}</option>`
  ).join("");
}

function setupSelectors() {
  for (const id of ["viewVerb", "exerciseVerb"]) {
    fillSelect($(id), VERBS.map(v => ({ value: v, label: v })));
  }
  $("viewVerb").addEventListener("change", renderView);
  $("viewMood").addEventListener("change", renderView);
  $("exerciseVerb").addEventListener("change", setupExerciseTenses);
  $("exerciseMood").addEventListener("change", setupExerciseTenses);
  $("exerciseTense").addEventListener("change", renderExercise);
  $("correctButton").addEventListener("click", correctExercise);
  $("newQuestion").addEventListener("click", newQuestion);
  $("checkQuiz").addEventListener("click", checkQuiz);
  $("quizAnswer").addEventListener("keydown", e => {
    if (e.key === "Enter") checkQuiz();
  });

  fillSelect($("viewMood"), [{ value: "", label: "Tous les modes" }]);
  const moods = [...new Set(VERBS.flatMap(v => Object.keys(data[v]?.moods || {})))];
  fillSelect($("viewMood"), [
    { value: "", label: "Tous les modes" },
    ...moods.map(m => ({ value: m, label: m }))
  ]);
  setupExerciseTenses();
}

function renderView() {
  const verb = $("viewVerb").value;
  const tables = getTables(verb, $("viewMood").value);
  $("allTables").innerHTML = tables.length ? tables.map(t => `
    <h3>${safeText(t.mood)} — ${safeText(t.tense)}</h3>
    <div class="table-wrap"><table>
      <tbody>${t.forms.map((form, i) => `
        <tr><th>${safeText(PERSONS[i] || `Forme ${i + 1}`)}</th>
            <td>${safeText(form)}</td></tr>`).join("")}
      </tbody>
    </table></div>`).join("") : "<p>Aucune conjugaison reçue pour ce choix.</p>";
}

function setupExerciseTenses() {
  const tables = getTables($("exerciseVerb").value, $("exerciseMood").value);
  fillSelect($("exerciseTense"), tables.map(t => ({
    value: `${t.mood}|||${t.tense}`, label: `${t.mood} — ${t.tense}`
  })));
  renderExercise();
}

function selectedExerciseTable() {
  const [mood, tense] = $("exerciseTense").value.split("|||");
  return getTables($("exerciseVerb").value, mood).find(t => t.tense === tense);
}

function renderExercise() {
  const t = selectedExerciseTable();
  if (!t) {
    $("exerciseTable").innerHTML = "<p>Aucun tableau disponible.</p>";
    return;
  }
  $("exerciseResult").textContent = "";
  $("exerciseTable").innerHTML = `
    <h3>${safeText(t.mood)} — ${safeText(t.tense)}</h3>
    <div class="table-wrap"><table><tbody>
      ${t.forms.map((_, i) => `
        <tr><th>${safeText(PERSONS[i] || `Forme ${i + 1}`)}</th>
        <td><input data-index="${i}" aria-label="Réponse ${i + 1}" type="text"></td></tr>
      `).join("")}
    </tbody></table></div>`;
}

function correctExercise() {
  const t = selectedExerciseTable();
  if (!t) return;
  let score = 0;
  $("exerciseTable").querySelectorAll("input").forEach(input => {
    const expected = t.forms[Number(input.dataset.index)] || "";
    const ok = matches(input.value, expected);
    input.classList.toggle("correct", ok);
    input.classList.toggle("incorrect", !ok);
    if (ok) score++;
  });
  $("exerciseResult").textContent =
    `Résultat : ${score} sur ${t.forms.length}. Les réponses attendues sont affichées ci-dessous.`;
  $("exerciseTable").querySelectorAll("input").forEach(input => {
    const expected = t.forms[Number(input.dataset.index)] || "";
    input.title = `Réponse : ${expected}`;
  });
}

function getAllQuizItems() {
  const items = [];
  for (const verb of VERBS) {
    for (const table of getTables(verb)) {
      table.forms.forEach((form, index) => {
        if (form) items.push({ verb, mood: table.mood, tense: table.tense,
          person: PERSONS[index] || `forme ${index + 1}`, answer: form });
      });
    }
  }
  return items;
}

function newQuestion() {
  const items = getAllQuizItems();
  if (!items.length) return;
  quizItem = items[Math.floor(Math.random() * items.length)];
  $("quizQuestion").textContent =
    `Verbe : ${quizItem.verb} · Mode : ${quizItem.mood} · Temps : ${quizItem.tense} · Personne : ${quizItem.person}`;
  $("quizAnswer").value = "";
  $("quizAnswer").className = "";
  $("quizResult").textContent = "";
  $("quizAnswer").focus();
}

function checkQuiz() {
  if (!quizItem) return;
  const ok = matches($("quizAnswer").value, quizItem.answer);
  $("quizAnswer").className = ok ? "correct" : "incorrect";
  $("quizResult").textContent = ok
    ? "Bravo, c’est correct !"
    : `Essaie encore. Réponse attendue : ${quizItem.answer}`;
}

async function loadVerb(verb) {
  const cached = localStorage.getItem(`conjugaison-${verb}`);
  if (cached) {
    try { return JSON.parse(cached); } catch { localStorage.removeItem(`conjugaison-${verb}`); }
  }
  const response = await fetch(API + encodeURIComponent(verb));
  if (!response.ok) throw new Error(`${verb} : erreur HTTP ${response.status}`);
  const result = await response.json();
  if (!result.moods) throw new Error(`Format de réponse inattendu pour « ${verb} »`);
  localStorage.setItem(`conjugaison-${verb}`, JSON.stringify(result));
  return result;
}

(async function init() {
  try {
    const results = await Promise.all(VERBS.map(async verb => [verb, await loadVerb(verb)]));
    data = Object.fromEntries(results);
    setupSelectors();
    renderView();
    $("status").textContent = "Conjugaisons chargées. Choisis une activité !";
  } catch (error) {
    $("status").textContent =
      `Impossible de charger les conjugaisons : ${error.message}. Vérifie ta connexion ou l’accès de l’API depuis le navigateur.`;
  }
})();
</script>
</body>
</html>
