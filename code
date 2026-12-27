<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Against Crime</title>
<meta name="claude:search" content="Against Crime helps people in India prepare a complaint about misuse of power by police, lawyers or officials. You add details and photos, get a formal letter, and see which authority to send it to. It also lists emergency helplines.">
<style>
:root{--bg:#f4f5f7;--card:#fff;--ink:#14213d;--mute:#5b6475;--line:#d9dde5;--accent:#b3261e;--on:#fff;--warn:#fff4d6}
@media(prefers-color-scheme:dark){:root{--bg:#10141c;--card:#1a202b;--ink:#eef1f7;--mute:#a7b0c0;--line:#323b4b;--accent:#e5635a;--on:#14090a;--warn:#3a3116}}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 system-ui,sans-serif}
main{max-width:680px;margin:auto;padding:16px}
h1{margin:8px 0 0;font-size:1.8rem}h2{font-size:1.15rem;margin:0 0 8px}
section{background:var(--card);border:1px solid var(--line);border-radius:14px;padding:16px;margin:14px 0}
label{display:block;font-weight:600;margin-top:12px;font-size:.92rem}
input,select,textarea{width:100%;font:inherit;padding:10px;border:1px solid var(--line);border-radius:8px;background:var(--bg);color:var(--ink);margin-top:4px}
button,.btn{font:inherit;font-weight:700;border:0;border-radius:10px;padding:11px 16px;background:var(--accent);color:var(--on);cursor:pointer;text-decoration:none;display:inline-block}
a{color:var(--accent)}a.btn{color:var(--on)}.row{display:flex;flex-wrap:wrap;gap:8px;margin-top:10px}
.mute{color:var(--mute);font-size:.9rem}.note{background:var(--warn);padding:10px 12px;border-radius:8px}
#thumbs img{width:88px;height:88px;object-fit:cover;border-radius:8px}
#letter{min-height:340px}[hidden]{display:none!important}
</style>
</head>
<body>
<main>
<h1>Against Crime</h1>
<p class="mute">Report misuse of power. Prepare a clear complaint and take it to the right authority.</p>

<section>
<h2>In danger right now?</h2>
<div class="row" id="helplines"></div>
</section>

<section>
<h2>1. Your complaint</h2>
<p class="note">This app does not send anything to a police station or any office. It writes your complaint; you submit it. Your details and photos are not uploaded by this app.</p>
<form id="f">
<label for="type">Who is it against?</label>
<select id="type"><option value="police">Police officer</option><option value="lawyer">Lawyer / advocate</option><option value="official">Government official</option><option value="other">Other person</option></select>
<label for="who">Their name (or badge number / description)</label><input id="who" required>
<label for="role">Designation</label><input id="role" placeholder="e.g. Sub-Inspector, Advocate">
<label for="office">Police station / court / office</label><input id="office" required>
<label for="district">District and state</label><input id="district" required>
<label for="date">Date of incident</label><input id="date" type="date" required>
<label for="place">Place of incident</label><input id="place">
<label for="what">What happened? Facts in order: what was said or done, by whom, any money demanded</label><textarea id="what" rows="6" required></textarea>
<label for="witness">Witnesses or other proof</label><input id="witness">
<label for="me">Your name</label><input id="me" required>
<label for="contact">Your address and phone</label><textarea id="contact" rows="2" required></textarea>
<label for="photos">Photos (evidence)</label><input id="photos" type="file" accept="image/*" multiple>
<div class="row" id="thumbs"></div>
<div class="row"><button type="submit">Create complaint letter</button></div>
</form>
</section>

<section id="out" hidden>
<h2>2. Check your letter</h2>
<p class="mute">You can edit it. Keep to what you saw or can show; a false accusation can bring legal trouble.</p>
<textarea id="letter" aria-label="Complaint letter"></textarea>
<div class="row"><button type="button" id="copy">Copy letter</button><button type="button" id="save" hidden>Save letter with photos</button></div>
<p id="msg" class="mute" role="status"></p>
<h2 style="margin-top:18px">3. Submit it here</h2>
<ul id="where"></ul>
<p class="mute">Send it by registered post or hand it in and get a stamped receipt. Keep a copy and your original photos.</p>
</section>
</main>
<script>
const $ = id => document.getElementById(id);
const fields = ['type','who','role','office','district','date','place','what','witness','me','contact','letter'];
let photos = [];
let downloads = null;

// emergency buttons
const helplines = { 112: 'Emergency', 181: 'Women', 1098: 'Child', 1930: 'Cyber crime' };
for (const [num, name] of Object.entries(helplines)) {
  $('helplines').innerHTML += `<a class="btn" href="tel:${num}">${num} ${name}</a>`;
}

// who gets the letter, and where to submit it
const link = (url, text) => `<a href="${url}" target="_blank" rel="noopener">${text}</a>`;
const portal = link('https://pgportal.gov.in/', 'CPGRAMS public grievance portal (pgportal.gov.in)');
const nhrc = link('https://nhrc.nic.in/', 'National Human Rights Commission');

const authorities = {
  police: {
    to: 'The Superintendent / Commissioner of Police',
    list: [
      'Superintendent of Police or Commissioner of Police of the district (the officer’s senior, not the same officer)',
      'State or District Police Complaints Authority, where your state has one',
      nhrc + ' or your State Human Rights Commission, for rights violations (generally within 1 year)',
      'If police refused to register your FIR: write to the SP under section 173(4) BNSS, then you can apply to a Magistrate under section 175',
      portal
    ]
  },
  lawyer: {
    to: 'The Secretary, State Bar Council',
    list: [
      'The State Bar Council where the advocate is enrolled (section 35, Advocates Act). Ask for its format first: it may need an affidavit, a fee and several copies',
      'For a crime such as cheating or threats, also complain to the police'
    ]
  },
  official: {
    to: 'The Head of Department / Vigilance Officer',
    list: [
      'The head of that department, or its vigilance officer',
      'Your state Lokayukta or anti-corruption bureau, for bribes',
      link('https://cvc.gov.in/', 'Central Vigilance Commission') + ', for central government staff',
      portal
    ]
  },
  other: {
    to: 'The Station House Officer',
    list: [
      'The police station for the area where it happened, or call 112 if urgent',
      'If the station refuses to register a serious offence, write to the Superintendent of Police'
    ]
  }
};

function showAuthorities() {
  $('where').innerHTML = authorities[$('type').value].list.map(item => `<li>${item}</li>`).join('');
}

function writeLetter() {
  const [type, who, role, office, district, date, place, what, witness, me, contact] =
    fields.map(id => $(id).value);
  const accused = [who, role, office].filter(Boolean).join(', ');

  return `To,
${authorities[type].to},
${district}

Date: ${new Date().toLocaleDateString('en-IN')}

Subject: Complaint of misconduct against ${accused}

Respected Sir/Madam,

I, ${me}, wish to report the following.

Date of incident: ${date}
Place: ${place || 'Not stated'}
Complaint against: ${accused}

What happened:
${what}

Witnesses / other proof: ${witness || 'None listed'}
Photos attached: ${photos.length}

I request that this be inquired into, that action be taken as per law, that I be protected from any retaliation, and that I be given a written acknowledgement and informed of the outcome.

I state that the above is true to the best of my knowledge.

Yours faithfully,

Signature: ______________
${me}
${contact}`;
}

$('f').onsubmit = e => {
  e.preventDefault();
  $('letter').value = writeLetter();
  $('out').hidden = false;
  showAuthorities();
  $('out').scrollIntoView({ behavior: 'smooth' });
};

$('type').onchange = () => {
  showAuthorities();
  if (!$('out').hidden) $('msg').textContent = 'Press "Create complaint letter" again to update the letter.';
};

// photos stay in the browser
const readPhoto = file => new Promise((resolve, reject) => {
  const reader = new FileReader();
  reader.onload = () => resolve(reader.result);
  reader.onerror = reject;
  reader.readAsDataURL(file);
});

$('photos').onchange = async e => {
  photos = await Promise.all([...e.target.files].map(readPhoto));
  $('thumbs').innerHTML = photos.map(src => `<img src="${src}" alt="Evidence photo">`).join('');
  $('letter').value = $('letter').value.replace(/Photos attached: \d+/, `Photos attached: ${photos.length}`);
};

$('copy').onclick = async () => {
  try {
    await navigator.clipboard.writeText($('letter').value);
    $('msg').textContent = 'Letter copied. Attach your photos when you submit.';
  } catch {
    $('letter').select();
    $('msg').textContent = 'Letter selected. Copy it from the menu.';
  }
};

$('save').onclick = async () => {
  const text = $('letter').value.replace(/&/g, '&amp;').replace(/</g, '&lt;');
  const images = photos.map((src, i) => `<p>Photo ${i + 1}</p><img style="max-width:100%" src="${src}">`).join('');
  const data = `<!DOCTYPE html><meta charset="utf-8"><title>Complaint</title>
<body style="max-width:700px;margin:30px auto">
<pre style="white-space:pre-wrap;font:16px/1.5 serif">${text}</pre>${images}`;

  try {
    await downloads.save({ filename: 'complaint.html', data });
    $('msg').textContent = 'Saved. Open the file in a browser to print it.';
  } catch {
    $('msg').textContent = 'File not saved. Use Copy letter instead.';
  }
};

// show the save button only if downloading works here
window.claude?.use?.('downloads').then(d => {
  downloads = d;
  $('save').hidden = !d;
});

// keep typed text if the app updates while open
const snapshot = () => ({
  ...Object.fromEntries(fields.map(id => [id, $(id).value])),
  open: !$('out').hidden
});

function restore(saved) {
  fields.forEach(id => { if (saved[id] != null) $(id).value = saved[id]; });
  if (saved.open) {
    $('out').hidden = false;
    showAuthorities();
  }
}

const hot = window.claude?.hot;
hot?.snapshot?.(snapshot);
hot?.ready ? hot.ready(restore) : restore(hot?.data ?? {});
</script>
</body>
</html>
