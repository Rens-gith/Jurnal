<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Jurnalku — Ruang Ceritamu</title>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Lora:ital,wght@0,400;0,500;1,400&display=swap" rel="stylesheet"/>
  <style>
    :root {
      --cream: #f5f0e8;
      --warm-white: #faf8f3;
      --ink: #1c1a17;
      --brown: #5c4a32;
      --amber: #c8893a;
      --muted: #9b8b7a;
      --paper: #eee8d8;
      --shadow: rgba(92, 74, 50, 0.15);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      background-color: var(--cream);
      color: var(--ink);
      font-family: 'Lora', Georgia, serif;
      min-height: 100vh;
      background-image:
        radial-gradient(ellipse at 20% 10%, rgba(200, 137, 58, 0.07) 0%, transparent 60%),
        radial-gradient(ellipse at 80% 90%, rgba(92, 74, 50, 0.07) 0%, transparent 60%);
    }

    /* HEADER */
    header {
      text-align: center;
      padding: 52px 24px 32px;
      position: relative;
    }
    header::after {
      content: '';
      display: block;
      width: 60px;
      height: 2px;
      background: var(--amber);
      margin: 20px auto 0;
      border-radius: 2px;
    }
    header .subtitle {
      font-family: 'Lora', serif;
      font-style: italic;
      color: var(--muted);
      font-size: 0.95rem;
      letter-spacing: 0.04em;
      margin-bottom: 8px;
    }
    header h1 {
      font-family: 'Playfair Display', serif;
      font-size: clamp(2.2rem, 6vw, 3.6rem);
      font-weight: 700;
      color: var(--brown);
      line-height: 1.1;
    }

    /* DATE */
    #today-date {
      text-align: center;
      color: var(--muted);
      font-size: 0.85rem;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      margin-top: 12px;
    }

    /* MAIN LAYOUT */
    main {
      max-width: 860px;
      margin: 0 auto;
      padding: 0 20px 80px;
    }

    /* EDITOR CARD */
    .editor-card {
      background: var(--warm-white);
      border-radius: 12px;
      box-shadow:
        0 2px 8px var(--shadow),
        0 12px 40px rgba(92, 74, 50, 0.08),
        inset 0 1px 0 rgba(255,255,255,0.8);
      padding: 36px 40px;
      margin-bottom: 48px;
      position: relative;
      border: 1px solid rgba(200,137,58,0.12);
      animation: slideUp 0.5s ease both;
    }

    @keyframes slideUp {
      from { opacity: 0; transform: translateY(18px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    .editor-card::before {
      content: '';
      position: absolute;
      left: 56px;
      top: 0; bottom: 0;
      width: 1px;
      background: rgba(200, 137, 58, 0.2);
      border-radius: 1px;
    }

    .editor-label {
      font-family: 'Playfair Display', serif;
      font-size: 1.05rem;
      color: var(--brown);
      margin-bottom: 14px;
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .editor-label span { color: var(--amber); font-size: 1.2rem; }

    #entry-title {
      width: 100%;
      border: none;
      outline: none;
      background: transparent;
      font-family: 'Playfair Display', serif;
      font-size: 1.6rem;
      font-weight: 700;
      color: var(--ink);
      margin-bottom: 16px;
      padding-bottom: 10px;
      border-bottom: 1px solid var(--paper);
      caret-color: var(--amber);
    }
    #entry-title::placeholder { color: var(--muted); font-weight: 400; font-style: italic; }

    /* MOOD SELECTOR */
    .mood-row {
      display: flex;
      gap: 8px;
      margin-bottom: 18px;
      flex-wrap: wrap;
    }
    .mood-btn {
      background: var(--paper);
      border: 1.5px solid transparent;
      border-radius: 20px;
      padding: 5px 14px;
      font-size: 0.82rem;
      font-family: 'Lora', serif;
      color: var(--brown);
      cursor: pointer;
      transition: all 0.2s ease;
      display: flex; align-items: center; gap: 5px;
    }
    .mood-btn:hover { border-color: var(--amber); background: #f5ead0; }
    .mood-btn.active {
      background: var(--amber);
      color: white;
      border-color: var(--amber);
    }

    #entry-body {
      width: 100%;
      min-height: 200px;
      border: none;
      outline: none;
      background: transparent;
      font-family: 'Lora', serif;
      font-size: 1rem;
      color: var(--ink);
      line-height: 1.85;
      resize: vertical;
      caret-color: var(--amber);
    }
    #entry-body::placeholder { color: var(--muted); font-style: italic; }

    .editor-footer {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-top: 20px;
      padding-top: 16px;
      border-top: 1px solid var(--paper);
      flex-wrap: wrap;
      gap: 12px;
    }
    #word-count { font-size: 0.8rem; color: var(--muted); font-style: italic; }

    .btn-save {
      background: var(--brown);
      color: var(--cream);
      border: none;
      border-radius: 8px;
      padding: 12px 28px;
      font-family: 'Lora', serif;
      font-size: 0.95rem;
      cursor: pointer;
      transition: all 0.2s ease;
      letter-spacing: 0.03em;
    }
    .btn-save:hover {
      background: var(--amber);
      transform: translateY(-1px);
      box-shadow: 0 4px 14px rgba(200, 137, 58, 0.35);
    }
    .btn-save:active { transform: translateY(0); }

    /* FILTER / SEARCH */
    .toolbar {
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 24px;
      flex-wrap: wrap;
    }
    .toolbar h2 {
      font-family: 'Playfair Display', serif;
      font-size: 1.3rem;
      color: var(--brown);
      flex: 1;
    }
    #search-input {
      border: 1.5px solid var(--paper);
      border-radius: 8px;
      padding: 8px 14px;
      font-family: 'Lora', serif;
      font-size: 0.85rem;
      background: var(--warm-white);
      color: var(--ink);
      outline: none;
      transition: border-color 0.2s;
      width: 200px;
    }
    #search-input:focus { border-color: var(--amber); }
    #search-input::placeholder { color: var(--muted); font-style: italic; }

    /* ENTRY CARDS */
    #entries-list { display: flex; flex-direction: column; gap: 16px; }

    .entry-card {
      background: var(--warm-white);
      border-radius: 10px;
      padding: 24px 28px;
      border: 1px solid rgba(200,137,58,0.1);
      box-shadow: 0 2px 8px var(--shadow);
      animation: fadeIn 0.35s ease both;
      transition: box-shadow 0.2s, transform 0.2s;
      position: relative;
    }
    .entry-card:hover {
      box-shadow: 0 6px 20px rgba(92,74,50,0.13);
      transform: translateY(-2px);
    }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(12px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    .entry-top {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 8px;
    }
    .entry-title-text {
      font-family: 'Playfair Display', serif;
      font-size: 1.15rem;
      font-weight: 700;
      color: var(--brown);
    }
    .entry-actions { display: flex; gap: 8px; }
    .btn-icon {
      background: none;
      border: none;
      cursor: pointer;
      color: var(--muted);
      font-size: 1rem;
      padding: 4px;
      border-radius: 4px;
      transition: color 0.2s, background 0.2s;
    }
    .btn-icon:hover { color: var(--amber); background: rgba(200,137,58,0.1); }
    .btn-icon.del:hover { color: #c0392b; background: rgba(192,57,43,0.08); }

    .entry-meta {
      display: flex;
      align-items: center;
      gap: 10px;
      margin-bottom: 10px;
      font-size: 0.78rem;
      color: var(--muted);
    }
    .mood-tag {
      background: var(--paper);
      border-radius: 12px;
      padding: 2px 10px;
      font-size: 0.78rem;
      color: var(--brown);
    }
    .entry-preview {
      font-size: 0.93rem;
      color: #5a4f43;
      line-height: 1.7;
      white-space: pre-wrap;
      word-break: break-word;
    }

    /* EMPTY STATE */
    .empty-state {
      text-align: center;
      padding: 60px 24px;
      color: var(--muted);
    }
    .empty-state .icon { font-size: 3rem; margin-bottom: 14px; }
    .empty-state p { font-style: italic; font-size: 1rem; }

    /* TOAST */
    #toast {
      position: fixed;
      bottom: 30px; right: 30px;
      background: var(--brown);
      color: var(--cream);
      padding: 12px 20px;
      border-radius: 8px;
      font-size: 0.88rem;
      font-family: 'Lora', serif;
      opacity: 0;
      transform: translateY(10px);
      transition: all 0.3s ease;
      pointer-events: none;
      z-index: 999;
    }
    #toast.show { opacity: 1; transform: translateY(0); }

    @media (max-width: 580px) {
      .editor-card { padding: 24px 20px; }
      .editor-card::before { left: 20px; }
      #entry-title { font-size: 1.25rem; }
    }
  </style>
</head>
<body>

<header>
  <p class="subtitle">Selamat datang kembali ✦</p>
  <h1>Jurnalku</h1>
  <p id="today-date"></p>
</header>

<main>
  <!-- EDITOR -->
  <div class="editor-card" id="editor-section">
    <div class="editor-label"><span>✦</span> Ceritakan harimu</div>

    <input type="text" id="entry-title" placeholder="Judul entri…" maxlength="100" />

    <div class="mood-row" id="mood-row">
      <button class="mood-btn" data-mood="😊 Senang">😊 Senang</button>
      <button class="mood-btn" data-mood="😔 Sedih">😔 Sedih</button>
      <button class="mood-btn" data-mood="😤 Kesal">😤 Kesal</button>
      <button class="mood-btn" data-mood="😌 Damai">😌 Damai</button>
      <button class="mood-btn" data-mood="😴 Lelah">😴 Lelah</button>
      <button class="mood-btn" data-mood="🤩 Bersemangat">🤩 Bersemangat</button>
      <button class="mood-btn" data-mood="😰 Cemas">😰 Cemas</button>
    </div>

    <textarea id="entry-body" placeholder="Tulis apapun yang ada di pikiranmu hari ini…"></textarea>

    <div class="editor-footer">
      <span id="word-count">0 kata</span>
      <button class="btn-save" id="save-btn">Simpan Entri</button>
    </div>
  </div>

  <!-- ENTRIES LIST -->
  <div class="toolbar">
    <h2>Entri Sebelumnya</h2>
    <input type="text" id="search-input" placeholder="Cari jurnal…" />
  </div>

  <div id="entries-list"></div>
</main>

<div id="toast"></div>

<script>
  // --- State ---
  let entries = JSON.parse(localStorage.getItem('jurnalku_entries') || '[]');
  let selectedMood = '';
  let editingId = null;

  // --- Date ---
  const days = ['Minggu','Senin','Selasa','Rabu','Kamis','Jumat','Sabtu'];
  const months = ['Januari','Februari','Maret','April','Mei','Juni','Juli','Agustus','September','Oktober','November','Desember'];
  function formatDate(ts) {
    const d = new Date(ts);
    return `${days[d.getDay()]}, ${d.getDate()} ${months[d.getMonth()]} ${d.getFullYear()}`;
  }
  function formatTime(ts) {
    const d = new Date(ts);
    return d.toLocaleTimeString('id-ID', { hour: '2-digit', minute: '2-digit' });
  }

  const todayEl = document.getElementById('today-date');
  todayEl.textContent = formatDate(Date.now());

  // --- Mood ---
  document.querySelectorAll('.mood-btn').forEach(btn => {
    btn.addEventListener('click', () => {
      const m = btn.dataset.mood;
      if (selectedMood === m) {
        selectedMood = '';
        btn.classList.remove('active');
      } else {
        document.querySelectorAll('.mood-btn').forEach(b => b.classList.remove('active'));
        selectedMood = m;
        btn.classList.add('active');
      }
    });
  });

  // --- Word count ---
  const bodyEl = document.getElementById('entry-body');
  const wcEl = document.getElementById('word-count');
  bodyEl.addEventListener('input', () => {
    const words = bodyEl.value.trim().split(/\s+/).filter(Boolean).length;
    wcEl.textContent = `${words} kata`;
  });

  // --- Save ---
  document.getElementById('save-btn').addEventListener('click', () => {
    const title = document.getElementById('entry-title').value.trim();
    const body = bodyEl.value.trim();
    if (!title && !body) { showToast('Tulis sesuatu dulu, ya! 📝'); return; }

    if (editingId) {
      const idx = entries.findIndex(e => e.id === editingId);
      if (idx !== -1) {
        entries[idx] = { ...entries[idx], title: title || 'Tanpa Judul', body, mood: selectedMood, updatedAt: Date.now() };
      }
      editingId = null;
      document.getElementById('save-btn').textContent = 'Simpan Entri';
      showToast('Entri diperbarui ✦');
    } else {
      const entry = { id: Date.now(), title: title || 'Tanpa Judul', body, mood: selectedMood, createdAt: Date.now() };
      entries.unshift(entry);
      showToast('Entri tersimpan 🌿');
    }

    save();
    resetEditor();
    renderEntries();
  });

  function resetEditor() {
    document.getElementById('entry-title').value = '';
    bodyEl.value = '';
    wcEl.textContent = '0 kata';
    selectedMood = '';
    document.querySelectorAll('.mood-btn').forEach(b => b.classList.remove('active'));
  }

  // --- Render ---
  function renderEntries(filter = '') {
    const list = document.getElementById('entries-list');
    const filtered = entries.filter(e =>
      (e.title + e.body + e.mood).toLowerCase().includes(filter.toLowerCase())
    );

    if (!filtered.length) {
      list.innerHTML = `<div class="empty-state"><div class="icon">📖</div><p>${filter ? 'Tidak ditemukan entri yang cocok.' : 'Belum ada jurnal. Mulailah menulis hari ini!'}</p></div>`;
      return;
    }

    list.innerHTML = filtered.map(e => `
      <div class="entry-card" id="card-${e.id}">
        <div class="entry-top">
          <div class="entry-title-text">${escHtml(e.title)}</div>
          <div class="entry-actions">
            <button class="btn-icon" onclick="editEntry(${e.id})" title="Edit">✏️</button>
            <button class="btn-icon del" onclick="deleteEntry(${e.id})" title="Hapus">🗑️</button>
          </div>
        </div>
        <div class="entry-meta">
          <span>${formatDate(e.createdAt)} · ${formatTime(e.createdAt)}</span>
          ${e.mood ? `<span class="mood-tag">${e.mood}</span>` : ''}
          ${e.updatedAt ? `<span style="font-style:italic">(diedit)</span>` : ''}
        </div>
        <div class="entry-preview">${escHtml(e.body)}</div>
      </div>
    `).join('');
  }

  function escHtml(str) {
    return (str || '').replace(/&/g,'&amp;').replace(/</g,'&lt;').replace(/>/g,'&gt;');
  }

  // --- Edit ---
  window.editEntry = (id) => {
    const e = entries.find(e => e.id === id);
    if (!e) return;
    document.getElementById('entry-title').value = e.title;
    bodyEl.value = e.body;
    wcEl.textContent = `${e.body.trim().split(/\s+/).filter(Boolean).length} kata`;
    selectedMood = e.mood || '';
    document.querySelectorAll('.mood-btn').forEach(b => {
      b.classList.toggle('active', b.dataset.mood === selectedMood);
    });
    editingId = id;
    document.getElementById('save-btn').textContent = 'Perbarui Entri';
    document.getElementById('editor-section').scrollIntoView({ behavior: 'smooth' });
  };

  // --- Delete ---
  window.deleteEntry = (id) => {
    if (!confirm('Hapus entri ini?')) return;
    entries = entries.filter(e => e.id !== id);
    save();
    renderEntries(document.getElementById('search-input').value);
    showToast('Entri dihapus.');
  };

  // --- Search ---
  document.getElementById('search-input').addEventListener('input', e => {
    renderEntries(e.target.value);
  });

  // --- Storage ---
  function save() {
    localStorage.setItem('jurnalku_entries', JSON.stringify(entries));
  }

  // --- Toast ---
  function showToast(msg) {
    const t = document.getElementById('toast');
    t.textContent = msg;
    t.classList.add('show');
    setTimeout(() => t.classList.remove('show'), 2500);
  }

  // --- Init ---
  renderEntries();
</script>
</body>
</html>
