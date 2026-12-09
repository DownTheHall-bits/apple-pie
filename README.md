# Apple Pie — Agenda zilnică (fostă "Focus Flow")

Aplicație single-page (`index.html`), fără build step, găzduită pe GitHub Pages.
Ține task-uri generale și pe client, cu patru moduri de recurență:

- **Daily Recurrent** — apare în fiecare zi
- **Specific Days of Week** — apare doar în zilele bifate
- **Monthly Plan (X times/month)** — definești de câte ori pe lună (ex. 4 articole
  SEO/lună pentru un client), iar aplicația distribuie automat acele apariții
  uniform pe parcursul lunii curente și le arată în ziua potrivită, fără nicio
  intervenție manuală zi de zi. Progresul lunar ("3/4 luna asta") e vizibil pe
  cardul fiecărui client.
- **One-Time Task** / **In the Future** — task unic, imediat sau la o dată fixă

Datele se salvează local (`localStorage`) și, dacă e configurat `API_URL` cu un
Google Apps Script, se sincronizează și într-un Google Sheet, ca să le ai pe
orice dispozitiv.

## Sincronizare și securitate

Repo-ul e **public**, așa că în cod nu stau nici adresa scriptului Google Apps Script,
nici cheia de sincronizare, nici datele clienților. Pe fiecare dispozitiv apeși o dată
**🔑 Sincronizare** și introduci adresa (`.../exec`) și cheia. Ele rămân salvate doar în
browserul respectiv. Fără ele, aplicația lucrează doar local.

Clienții, taskurile și planurile se adaugă direct în aplicație (se salvează în Google
Sheet), nu în cod.

Scriptul Apps Script trebuie să verifice cheia la începutul lui `doGet(e)` și `doPost(e)`:

```js
const SECRET_KEY = PropertiesService.getScriptProperties().getProperty('SYNC_KEY');

function doGet(e) {
  if (!e || !e.parameter || e.parameter.key !== SECRET_KEY) {
    return ContentService.createTextOutput(JSON.stringify({ error: "unauthorized" }))
      .setMimeType(ContentService.MimeType.JSON);
  }
  // ... restul codului existent
}

function doPost(e) {
  var body;
  try { body = JSON.parse(e.postData.contents); } catch (err) { body = {}; }
  if (!body || body.key !== SECRET_KEY) {
    return ContentService.createTextOutput(JSON.stringify({ error: "unauthorized" }));
  }
  // ... restul codului existent, folosind `body`
}
```

Cheia se ține în **Project Settings → Script Properties** (proprietatea `SYNC_KEY`), nu
în codul scriptului. Nu pune cheia sau adresa în acest repo, în issue-uri sau în PR-uri.
