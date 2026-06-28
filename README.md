import React, { useState, useMemo, useEffect, useRef } from "react";
import {
  Upload, Film, Trophy, ThumbsDown, Sparkles, Gem,
  X, ChevronRight, AlertCircle, Loader2, Plus, Star as StarIcon, BarChart3
} from "lucide-react";

/* ──────────────────────────────────────────────────────────────────────────
   Letterboxd Grup Wrapped — MVP
   Tüm işlem tarayıcıda. ZIP'ten ratings.csv + watched.csv + diary.csv ayıklanır.
   ────────────────────────────────────────────────────────────────────────── */

function useScript(src, globalName) {
  const [ready, setReady] = useState(!!window[globalName]);
  useEffect(() => {
    if (window[globalName]) { setReady(true); return; }
    const existing = document.querySelector(`script[src="${src}"]`);
    if (existing) { existing.addEventListener("load", () => setReady(true)); return; }
    const s = document.createElement("script");
    s.src = src; s.async = true;
    s.onload = () => setReady(true);
    document.body.appendChild(s);
  }, [src, globalName]);
  return ready;
}

const norm = (s) => (s || "").trim().toLowerCase();
const filmKey = (row) => norm(row["Letterboxd URI"]) || `${norm(row.Name)}__${norm(row.Year)}`;
const filmLabel = (row) => `${row.Name}${row.Year ? ` (${row.Year})` : ""}`;
const parseCSV = (text, Papa) => Papa.parse(text, { header: true, skipEmptyLines: true }).data;

// Tarih → "AA/YY"
function shortDate(d) {
  if (!d) return "";
  const m = /^(\d{4})-(\d{2})-(\d{2})/.exec(d);
  if (!m) return "";
  return `${m[2]}/${m[1].slice(2)}`;
}

// Bir kişinin ZIP'inden veri çıkar
async function extractPerson(zip, Papa) {
  const ratings = new Map();   // key -> { rating, date, label, Year }
  const watched = new Map();   // key -> { label, Year }
  const diaryYears = [];       // izleme yılları (aktivite için)

  const findFile = (name) => {
    const k = Object.keys(zip.files).find(
      (f) => f.toLowerCase().endsWith(name.toLowerCase()) && !zip.files[f].dir
    );
    return k ? zip.files[k] : null;
  };

  const ratingsF = findFile("ratings.csv");
  const watchedF = findFile("watched.csv");
  const diaryF = findFile("diary.csv");

  if (ratingsF) {
    for (const r of parseCSV(await ratingsF.async("string"), Papa)) {
      if (!r.Name) continue;
      const rating = parseFloat(r.Rating);
      if (isNaN(rating)) continue;
      ratings.set(filmKey(r), { rating, date: r.Date || "", label: filmLabel(r), Year: r.Year });
    }
  }
  if (diaryF) {
    for (const r of parseCSV(await diaryF.async("string"), Papa)) {
      if (!r.Name) continue;
      watched.set(filmKey(r), { label: filmLabel(r), Year: r.Year });
      // diary'de tarih + puan da olabilir
      const wd = r["Watched Date"] || r.Date;
      if (wd) { const y = /^(\d{4})/.exec(wd); if (y) diaryYears.push(y[1]); }
      const dr = parseFloat(r.Rating);
      if (!isNaN(dr) && !ratings.has(filmKey(r)))
        ratings.set(filmKey(r), { rating: dr, date: wd || "", label: filmLabel(r), Year: r.Year });
    }
  }
  if (watchedF) {
    for (const r of parseCSV(await watchedF.async("string"), Papa)) {
      if (!r.Name) continue;
      watched.set(filmKey(r), { label: filmLabel(r), Year: r.Year });
    }
  }
  for (const [k, v] of ratings) if (!watched.has(k)) watched.set(k, { label: v.label, Year: v.Year });

  return { ratings, watched, diaryYears };
}

function parseGlobalCSV(text, Papa) {
  const m = new Map();
  for (const r of parseCSV(text, Papa)) {
    const g = parseFloat(r.GlobalRating ?? r["Average Rating"] ?? r.Rating);
    if (!isNaN(g)) m.set(filmKey(r), g);
  }
  return m;
}

const decadeOf = (year) => {
  const y = parseInt(year, 10);
  return isNaN(y) ? null : `${Math.floor(y / 10) * 10}s`;
};

// ── ANA ANALİZ ───────────────────────────────────────────────────────────────
function analyze(people, globalMap) {
  const N = people.length;
  const nameOf = people.map((p) => p.name);

  // film -> { label, watchers:[{name, rating|null, date}] }
  const films = new Map();
  for (const p of people) {
    for (const [key, info] of p.watched) {
      if (!films.has(key)) films.set(key, { key, label: info.label, Year: info.Year, watchers: [] });
      const r = p.ratings.get(key);
      films.get(key).watchers.push({
        name: p.name,
        rating: r ? r.rating : null,
        date: r ? shortDate(r.date) : "",
      });
    }
  }

  const filmArr = [...films.values()].map((f) => {
    const rated = f.watchers.filter((w) => w.rating != null);
    const groupAvg = rated.length ? rated.reduce((a, w) => a + w.rating, 0) / rated.length : null;
    const watcherNames = new Set(f.watchers.map((w) => w.name));
    return { ...f, count: f.watchers.length, ratedCount: rated.length, groupAvg, watcherNames };
  });

  const minParticipation = Math.max(2, Math.ceil(N / 3));
  const eligible = filmArr.filter((f) => f.ratedCount >= 2 && f.count >= minParticipation && f.groupAvg != null);
  const peak = [...eligible].sort((a, b) => b.groupAvg - a.groupAvg).slice(0, 5);
  const hate = [...eligible].sort((a, b) => a.groupAvg - b.groupAvg).slice(0, 5);

  // Çift uyumu
  const pairs = [];
  for (let i = 0; i < N; i++) for (let j = i + 1; j < N; j++) {
    const A = people[i], B = people[j], diffs = [];
    for (const [k, ra] of A.ratings) {
      const rb = B.ratings.get(k);
      if (rb) diffs.push(Math.abs(ra.rating - rb.rating));
    }
    if (diffs.length >= 3)
      pairs.push({ a: A.name, b: B.name, avg: diffs.reduce((x, y) => x + y, 0) / diffs.length, n: diffs.length });
  }
  pairs.sort((x, y) => x.avg - y.avg);
  const twins = pairs[0] || null;
  const polar = pairs.length > 1 ? pairs[pairs.length - 1] : null;

  // Skew
  let skew = [];
  if (globalMap && globalMap.size) {
    skew = filmArr
      .filter((f) => f.groupAvg != null && f.ratedCount >= 2 && globalMap.has(f.key))
      .map((f) => ({ ...f, global: globalMap.get(f.key), delta: f.groupAvg - globalMap.get(f.key) }))
      .sort((a, b) => Math.abs(b.delta) - Math.abs(a.delta))
      .slice(0, 8);
  }

  // ── Descriptive stats (kişi başı + grup) ──
  const perPerson = people.map((p) => {
    const ratingsArr = [...p.ratings.values()].map((r) => r.rating);
    const avg = ratingsArr.length ? ratingsArr.reduce((a, b) => a + b, 0) / ratingsArr.length : null;
    // en sevdiği on yıl
    const decCount = {};
    for (const [, info] of p.watched) { const d = decadeOf(info.Year); if (d) decCount[d] = (decCount[d] || 0) + 1; }
    const topDecade = Object.entries(decCount).sort((a, b) => b[1] - a[1])[0];
    // en aktif izleme yılı
    const yearCount = {};
    for (const y of p.diaryYears) yearCount[y] = (yearCount[y] || 0) + 1;
    const topYear = Object.entries(yearCount).sort((a, b) => b[1] - a[1])[0];
    // 5★ oranı (cömertlik)
    const fives = ratingsArr.filter((r) => r === 5).length;
    return {
      name: p.name,
      watched: p.watched.size,
      rated: ratingsArr.length,
      avg,
      topDecade: topDecade ? topDecade[0] : "—",
      topYear: topYear ? topYear[0] : "—",
      fivePct: ratingsArr.length ? Math.round((fives / ratingsArr.length) * 100) : 0,
    };
  });

  // grup geneli
  const allRatings = people.flatMap((p) => [...p.ratings.values()].map((r) => r.rating));
  const groupDecCount = {};
  for (const p of people) for (const [, info] of p.watched) { const d = decadeOf(info.Year); if (d) groupDecCount[d] = (groupDecCount[d] || 0) + 1; }
  const groupTopDecade = Object.entries(groupDecCount).sort((a, b) => b[1] - a[1])[0];
  const groupYearCount = {};
  for (const p of people) for (const y of p.diaryYears) groupYearCount[y] = (groupYearCount[y] || 0) + 1;
  const groupTopYear = Object.entries(groupYearCount).sort((a, b) => b[1] - a[1])[0];
  const groupCol = {
    name: "GRUP",
    watched: films.size, // distinct film sayısı
    rated: allRatings.length,
    avg: allRatings.length ? allRatings.reduce((a, b) => a + b, 0) / allRatings.length : null,
    topDecade: groupTopDecade ? groupTopDecade[0] : "—",
    topYear: groupTopYear ? groupTopYear[0] : "—",
    fivePct: allRatings.length ? Math.round((allRatings.filter((r) => r === 5).length / allRatings.length) * 100) : 0,
  };

  return { N, nameOf, filmArr, peak, hate, twins, polar, skew, minParticipation, perPerson, groupCol };
}

/* ── UI ── */

// Tıklanabilir yıldız → puan dağılımı popover
function StarBadge({ film }) {
  const [open, setOpen] = useState(false);
  const ref = useRef(null);
  useEffect(() => {
    if (!open) return;
    const h = (e) => { if (ref.current && !ref.current.contains(e.target)) setOpen(false); };
    document.addEventListener("mousedown", h);
    return () => document.removeEventListener("mousedown", h);
  }, [open]);

  const rated = film.watchers.filter((w) => w.rating != null).sort((a, b) => b.rating - a.rating);

  return (
    <span className="gw-star-wrap" ref={ref}>
      <button className="gw-star-btn" onClick={() => setOpen((o) => !o)}
        disabled={film.groupAvg == null} title="Puan detayı">
        <StarIcon size={15} fill="currentColor" />
        {film.groupAvg != null ? film.groupAvg.toFixed(1) : "—"}
      </button>
      {open && (
        <div className="gw-pop">
          <div className="gw-pop-h">{film.label}</div>
          {rated.length === 0 && <div className="gw-pop-empty">Puanlayan yok</div>}
          {rated.map((w) => (
            <div key={w.name} className="gw-pop-row">
              <span className="gw-pop-name">{w.name}</span>
              <span className="gw-pop-rate">★ {w.rating.toFixed(1)}</span>
              <span className="gw-pop-date">{w.date || "—"}</span>
            </div>
          ))}
          {film.watchers.some((w) => w.rating == null) && (
            <div className="gw-pop-foot">
              izledi, puanlamadı: {film.watchers.filter((w) => w.rating == null).map((w) => w.name).join(", ")}
            </div>
          )}
        </div>
      )}
    </span>
  );
}

function Card({ icon, title, sub, children, accent, wide }) {
  return (
    <section className={`gw-card ${wide ? "wide" : ""}`} style={{ "--accent": accent }}>
      <header className="gw-card-h">
        <span className="gw-card-icon">{icon}</span>
        <div>
          <h3>{title}</h3>
          {sub && <p>{sub}</p>}
        </div>
      </header>
      <div className="gw-card-body">{children}</div>
    </section>
  );
}

function FilmRow({ film, showWatchers }) {
  return (
    <div className="gw-film">
      <div className="gw-film-main">
        <span className="gw-film-title">{film.label}</span>
        {showWatchers && (
          <span className="gw-film-watchers">{film.watchers.map((w) => w.name).join(", ")}</span>
        )}
      </div>
      <StarBadge film={film} />
    </div>
  );
}

/* ── UPLOAD ── */
function UploadPage({ onDone, JSZip, Papa, depsReady }) {
  const [members, setMembers] = useState([
    { id: 1, name: "", file: null }, { id: 2, name: "", file: null },
  ]);
  const [globalFile, setGlobalFile] = useState(null);
  const [busy, setBusy] = useState(false);
  const [err, setErr] = useState("");
  const nextId = useRef(3);

  const addMember = () => setMembers((m) => [...m, { id: nextId.current++, name: "", file: null }]);
  const removeMember = (id) => setMembers((m) => m.filter((x) => x.id !== id));
  const setName = (id, name) => setMembers((m) => m.map((x) => x.id === id ? { ...x, name } : x));
  const setFile = (id, file) => setMembers((m) => m.map((x) => x.id === id ? { ...x, file } : x));
  const ready = members.filter((m) => m.name.trim() && m.file).length >= 2;

  const run = async () => {
    setBusy(true); setErr("");
    try {
      const valid = members.filter((m) => m.name.trim() && m.file);
      const seen = new Set();
      const people = [];
      for (const m of valid) {
        const nm = m.name.trim();
        if (seen.has(norm(nm))) throw new Error(`"${nm}" ismi iki kez var. İsimler benzersiz olmalı.`);
        seen.add(norm(nm));
        const zip = await JSZip.loadAsync(m.file);
        const data = await extractPerson(zip, Papa);
        if (data.watched.size === 0)
          throw new Error(`${nm}: ZIP içinde ratings.csv / watched.csv bulunamadı. Letterboxd "Export Your Data" ZIP'ini yükle.`);
        people.push({ name: nm, ...data });
      }
      let globalMap = new Map();
      if (globalFile) globalMap = parseGlobalCSV(await globalFile.text(), Papa);
      onDone(analyze(people, globalMap), people.map((p) => p.name));
    } catch (e) { setErr(e.message || "Bir şeyler ters gitti."); }
    finally { setBusy(false); }
  };

  return (
    <div className="gw-upload">
      <div className="gw-hero">
        <div className="gw-hero-mark">◗◖</div>
        <h1>Grubunuzun ortak<br /><em>sinema hafızası</em></h1>
        <p className="gw-hero-sub">
          Herkesin Letterboxd verisini birleştirir; ne izleyeceğinizi, kimin
          kiminle aynı zevkte olduğunu ve grubun gizli cevherlerini çıkarır.
        </p>
      </div>

      <div className="gw-howto">
        <span>1 — Letterboxd → Settings → <strong>Data → Export Your Data</strong></span>
        <ChevronRight size={14} />
        <span>2 — İnen <strong>.zip</strong>'i isimle birlikte aşağı bırak</span>
      </div>

      <div className="gw-members">
        {members.map((m, i) => (
          <div key={m.id} className={`gw-member ${m.file ? "has-file" : ""}`}>
            <span className="gw-member-no">{String(i + 1).padStart(2, "0")}</span>
            <input className="gw-name" placeholder="İsim" value={m.name}
              onChange={(e) => setName(m.id, e.target.value)} />
            <label className="gw-drop">
              <input type="file" accept=".zip" hidden
                onChange={(e) => setFile(m.id, e.target.files[0] || null)} />
              {m.file ? <span className="gw-file-ok"><Film size={14} /> {m.file.name}</span>
                : <span className="gw-file-empty"><Upload size={14} /> .zip seç</span>}
            </label>
            {members.length > 2 && (
              <button className="gw-x" onClick={() => removeMember(m.id)} aria-label="Kaldır"><X size={15} /></button>
            )}
          </div>
        ))}
        <button className="gw-add" onClick={addMember}><Plus size={15} /> Kişi ekle</button>
      </div>

      <details className="gw-global">
        <summary>Gelişmiş — “Siz biraz farklısınız” için global puan dosyası (opsiyonel)</summary>
        <p>
          Letterboxd export'unda filmlerin <em>global ortalaması</em> yer almaz.
          <code>Name,Year,GlobalRating</code> sütunlu bir CSV yükleyebilirsin
          (TMDB/IMDb puanından üretilebilir). Yüklemezsen o kart gizlenir.
        </p>
        <label className="gw-drop sm">
          <input type="file" accept=".csv" hidden onChange={(e) => setGlobalFile(e.target.files[0] || null)} />
          {globalFile ? <span className="gw-file-ok"><Film size={14} /> {globalFile.name}</span>
            : <span className="gw-file-empty"><Upload size={14} /> global.csv seç</span>}
        </label>
      </details>

      {err && <div className="gw-err"><AlertCircle size={16} /> {err}</div>}

      <button className="gw-cta" disabled={!ready || busy || !depsReady} onClick={run}>
        {busy ? <><Loader2 className="spin" size={18} /> Analiz ediliyor…</>
          : !depsReady ? "Hazırlanıyor…"
            : <>Analiz Et ve Wrapped Oluştur <ChevronRight size={18} /></>}
      </button>
      {!ready && <p className="gw-hint">En az 2 kişinin ismi ve ZIP'i gerekli.</p>}
    </div>
  );
}

/* ── DASHBOARD ── */
function Dashboard({ data, names, onReset }) {
  const { N, nameOf, filmArr, peak, hate, twins, polar, skew, minParticipation, perPerson, groupCol } = data;

  // "Ne izlesek" — seçili kişiler (çoklu)
  const [selected, setSelected] = useState([]); // isim listesi
  const [needN, setNeedN] = useState(Math.max(1, N - 1)); // kaç kişi izlemiş olsun
  const toggle = (name) =>
    setSelected((s) => s.includes(name) ? s.filter((x) => x !== name) : [...s, name]);

  // Seçili kişi(ler)in HİÇBİRİ izlememiş + tam needN kişi izlemiş filmler
  const recoList = useMemo(() => {
    if (selected.length === 0) {
      // kimse seçili değilse: tam needN kişinin izlediği tüm filmler
      return filmArr.filter((f) => f.count === needN)
        .sort((a, b) => (b.groupAvg ?? 0) - (a.groupAvg ?? 0));
    }
    return filmArr.filter((f) => {
      const noneSelectedWatched = selected.every((s) => !f.watcherNames.has(s));
      return noneSelectedWatched && f.count === needN;
    }).sort((a, b) => (b.groupAvg ?? 0) - (a.groupAvg ?? 0));
  }, [filmArr, selected, needN]);

  // Cevherler
  const [maxWatchers, setMaxWatchers] = useState(Math.min(2, N - 1) || 1);
  const [minScore, setMinScore] = useState(4.5);
  const gems = useMemo(
    () => filmArr.filter((f) => f.count <= maxWatchers && f.count >= 1 && f.groupAvg != null && f.groupAvg >= minScore)
      .sort((a, b) => b.groupAvg - a.groupAvg),
    [filmArr, maxWatchers, minScore]
  );

  const recoSub = selected.length
    ? `${selected.join(", ")} izlememiş · tam ${needN}/${N} kişi izlemiş`
    : `Tam ${needN}/${N} kişinin izlediği filmler — birini seçince ona özel olur`;

  return (
    <div className="gw-dash">
      <header className="gw-dash-top">
        <div>
          <span className="gw-eyebrow">Grup Wrapped · {N} kişi</span>
          <h2>{names.join(" · ")}</h2>
        </div>
        <button className="gw-reset" onClick={onReset}>Yeni analiz</button>
      </header>

      <div className="gw-band"><span className="gw-band-label">Ne izlesek?</span></div>

      {/* baloncuklar */}
      <div className="gw-chips">
        {nameOf.map((n) => (
          <button key={n} className={`gw-chip ${selected.includes(n) ? "on" : ""}`} onClick={() => toggle(n)}>
            {n}
          </button>
        ))}
        {selected.length > 0 && (
          <button className="gw-chip clear" onClick={() => setSelected([])}>temizle ✕</button>
        )}
      </div>

      <div className="gw-grid">
        <Card icon={<Film size={18} />} accent="var(--green)"
          title="Bir sen kaldın, izler misin lütfen???" sub={recoSub}>
          <div className="gw-control">
            <span>İzleyen sayısı</span>
            <input type="range" min={1} max={N - 1} value={needN} onChange={(e) => setNeedN(+e.target.value)} />
            <strong>{needN} / {N}</strong>
          </div>
          <div className="gw-list">
            {recoList.length === 0 && <p className="gw-empty">Bu eşikte film yok.</p>}
            {recoList.slice(0, 14).map((f) => <FilmRow key={f.key} film={f} showWatchers />)}
          </div>
        </Card>

        <Card icon={<Gem size={18} />} accent="var(--blue)"
          title="Çok mu iyi ya bunlar cidden?" sub="Az kişi izlemiş ama izleyenler bayılmış">
          <div className="gw-control">
            <span>En çok</span>
            <input type="range" min={1} max={Math.max(1, N - 1)} value={maxWatchers}
              onChange={(e) => setMaxWatchers(+e.target.value)} />
            <strong>{maxWatchers} kişi</strong>
          </div>
          <div className="gw-control">
            <span>En az puan</span>
            <input type="range" min={3} max={5} step={0.5} value={minScore}
              onChange={(e) => setMinScore(+e.target.value)} />
            <strong>★ {minScore.toFixed(1)}</strong>
          </div>
          <div className="gw-list">
            {gems.length === 0 && <p className="gw-empty">Bu eşikte cevher yok.</p>}
            {gems.slice(0, 14).map((f) => <FilmRow key={f.key} film={f} showWatchers />)}
          </div>
        </Card>
      </div>

      {skew.length > 0 && (
        <>
          <div className="gw-band"><span className="gw-band-label">Siz biraz farklısınız galiba</span></div>
          <Card icon={<Sparkles size={18} />} accent="var(--violet)" wide
            title="Konsensüsten en uzak aldığınız filmler"
            sub="Letterboxd geneliyle grubunuzun arasının en açıldığı yerler">
            <div className="gw-list">
              {skew.map((f) => (
                <div key={f.key} className="gw-film">
                  <span className="gw-film-title">{f.label}</span>
                  <div className="gw-skew">
                    <span className="gw-skew-glob">genel {f.global.toFixed(1)}</span>
                    <span className="gw-skew-arrow">→</span>
                    <StarBadge film={f} />
                    <span className={`gw-skew-d ${f.delta < 0 ? "neg" : "pos"}`}>
                      {f.delta > 0 ? "+" : ""}{f.delta.toFixed(1)}
                    </span>
                  </div>
                </div>
              ))}
            </div>
          </Card>
        </>
      )}

      <div className="gw-band"><span className="gw-band-label">Grup istatistikleri</span></div>

      <div className="gw-grid">
        <Card icon={<Trophy size={18} />} accent="var(--gold)" title="Grubun ortak zirvesi"
          sub={`En az ${minParticipation} kişi izledi, en yüksek grup ortalaması`}>
          <ol className="gw-rank">
            {peak.length === 0 && <p className="gw-empty">Yeterli ortak film yok.</p>}
            {peak.map((f, i) => (
              <li key={f.key}><span className="gw-rank-n">{i + 1}</span>
                <span className="gw-rank-t">{f.label}</span><StarBadge film={f} /></li>
            ))}
          </ol>
        </Card>
        <Card icon={<ThumbsDown size={18} />} accent="var(--orange)" title="Grubun ortak nefreti"
          sub={`En az ${minParticipation} kişi izledi, en düşük grup ortalaması`}>
          <ol className="gw-rank">
            {hate.length === 0 && <p className="gw-empty">Yeterli ortak film yok.</p>}
            {hate.map((f, i) => (
              <li key={f.key}><span className="gw-rank-n">{i + 1}</span>
                <span className="gw-rank-t">{f.label}</span><StarBadge film={f} /></li>
            ))}
          </ol>
        </Card>
      </div>

      <div className="gw-grid">
        <Card icon={<span className="gw-emoji">👯</span>} accent="var(--green)" title="Siyam İkizleri"
          sub="Ortak filmlerde en yakın puanlayan ikili">
          {twins ? (
            <div className="gw-pair twins">
              <div className="gw-pair-names">{twins.a} <span className="gw-emoji">👯</span> {twins.b}</div>
              <div className="gw-pair-stat">ort. fark <strong>{twins.avg.toFixed(2)}</strong> · {twins.n} ortak film</div>
            </div>
          ) : <p className="gw-empty">En az 3 ortak puanı olan ikili yok.</p>}
        </Card>
        <Card icon={<span className="gw-emoji">🐻‍❄️</span>} accent="var(--blue)" title="Kutup Ayıları"
          sub="Aynı filmleri en zıt puanlayan ikili">
          {polar ? (
            <div className="gw-pair polar">
              <div className="gw-pair-names">{polar.a} <span className="gw-emoji">🐻‍❄️</span> {polar.b}</div>
              <div className="gw-pair-stat">ort. fark <strong>{polar.avg.toFixed(2)}</strong> · {polar.n} ortak film</div>
            </div>
          ) : <p className="gw-empty">Yeterli veri yok.</p>}
        </Card>
      </div>

      {/* Descriptive stats tablosu */}
      <div className="gw-band"><span className="gw-band-label">Kim kimdir — sayılarla</span></div>
      <Card icon={<BarChart3 size={18} />} accent="var(--violet)" wide
        title="Bireysel & grup istatistikleri" sub="Letterboxd verisinden çıkarılabilen profil">
        <div className="gw-table-wrap">
          <table className="gw-table">
            <thead>
              <tr>
                <th>İstatistik</th>
                {perPerson.map((p) => <th key={p.name}>{p.name}</th>)}
                <th className="grp">{groupCol.name}</th>
              </tr>
            </thead>
            <tbody>
              <StatRow label="İzlenen film" people={perPerson} group={groupCol} pick={(p) => p.watched} groupNote="(tekil)" />
              <StatRow label="Puanladığı" people={perPerson} group={groupCol} pick={(p) => p.rated} />
              <StatRow label="Ortalama puan" people={perPerson} group={groupCol}
                pick={(p) => (p.avg != null ? `★ ${p.avg.toFixed(2)}` : "—")} />
              <StatRow label="5★ oranı" people={perPerson} group={groupCol} pick={(p) => `%${p.fivePct}`} />
              <StatRow label="En sevdiği on yıl" people={perPerson} group={groupCol} pick={(p) => p.topDecade} />
              <StatRow label="En aktif yıl" people={perPerson} group={groupCol} pick={(p) => p.topYear} />
            </tbody>
          </table>
        </div>
        <p className="gw-table-note">
          “Ortalama puan” = kişinin tüm puanlarının ortalaması (cömertlik göstergesi).
          “5★ oranı” = puanladığı filmlerin yüzde kaçına tam not verdiği.
        </p>
      </Card>

      <footer className="gw-foot">Tüm işlemler tarayıcında çalışır — hiçbir dosya sunucuya gitmez.</footer>
    </div>
  );
}

function StatRow({ label, people, group, pick, groupNote }) {
  return (
    <tr>
      <td className="gw-th-row">{label}</td>
      {people.map((p) => <td key={p.name}>{pick(p)}</td>)}
      <td className="grp">{pick(group)}{groupNote && <span className="gw-tn"> {groupNote}</span>}</td>
    </tr>
  );
}

/* ── ROOT ── */
export default function App() {
  const jszipReady = useScript("https://cdnjs.cloudflare.com/ajax/libs/jszip/3.10.1/jszip.min.js", "JSZip");
  const papaReady = useScript("https://cdnjs.cloudflare.com/ajax/libs/PapaParse/5.4.1/papaparse.min.js", "Papa");
  const depsReady = jszipReady && papaReady;
  const [result, setResult] = useState(null);
  return (
    <div className="gw-root">
      <style>{CSS}</style>
      {result
        ? <Dashboard data={result.data} names={result.names} onReset={() => setResult(null)} />
        : <UploadPage depsReady={depsReady} JSZip={window.JSZip} Papa={window.Papa}
            onDone={(data, names) => setResult({ data, names })} />}
    </div>
  );
}

const CSS = `
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:opsz,wght@9..40,400;9..40,500;9..40,700&family=Fraunces:opsz,wght@9..144,500;9..144,600&display=swap');
.gw-root{
  --bg:#14181c; --panel:#1c2228; --panel2:#222a31; --line:#2c353d;
  --ink:#e6edf3; --muted:#8b97a3; --faint:#5b6670;
  --green:#00c030; --blue:#40bcf4; --orange:#ff8000; --gold:#ffb43d;
  --violet:#b794f6; --red:#ff5470;
  font-family:'DM Sans',ui-sans-serif,system-ui,sans-serif;
  background:radial-gradient(120% 80% at 50% -10%, #1b2229 0%, var(--bg) 60%);
  color:var(--ink); min-height:100vh; padding:32px 20px 80px;
}
.gw-root *{box-sizing:border-box}

.gw-upload{max-width:680px;margin:0 auto}
.gw-hero{text-align:center;padding:24px 0 8px}
.gw-hero-mark{font-size:34px;letter-spacing:-6px;color:var(--green);margin-bottom:18px}
.gw-hero h1{font-family:'Fraunces',serif;font-weight:600;font-size:clamp(30px,6vw,46px);line-height:1.05;margin:0 0 16px}
.gw-hero h1 em{font-style:italic;color:var(--green)}
.gw-hero-sub{color:var(--muted);font-size:16px;line-height:1.5;max-width:480px;margin:0 auto}
.gw-howto{display:flex;gap:10px;align-items:center;justify-content:center;flex-wrap:wrap;
  margin:28px auto;font-size:13px;color:var(--muted);background:var(--panel);
  border:1px solid var(--line);border-radius:10px;padding:12px 16px}
.gw-howto strong{color:var(--ink)}

.gw-members{display:flex;flex-direction:column;gap:10px;margin-top:8px}
.gw-member{display:flex;align-items:center;gap:10px;background:var(--panel);
  border:1px solid var(--line);border-radius:12px;padding:10px 12px;transition:border-color .15s}
.gw-member.has-file{border-color:#2f4a37}
.gw-member-no{font-variant-numeric:tabular-nums;color:var(--faint);font-size:13px;width:22px}
.gw-name{flex:0 0 130px;background:transparent;border:none;border-bottom:1px solid var(--line);
  color:var(--ink);font-size:15px;padding:6px 2px;font-family:inherit;outline:none}
.gw-name:focus{border-color:var(--green)}
.gw-drop{flex:1;cursor:pointer;border:1px dashed var(--line);border-radius:8px;
  padding:9px 12px;font-size:13px;color:var(--muted);transition:.15s;background:var(--panel2)}
.gw-drop:hover{border-color:var(--green);color:var(--ink)}
.gw-drop.sm{display:inline-block;margin-top:8px;flex:none}
.gw-file-ok{color:var(--green);display:flex;align-items:center;gap:6px}
.gw-file-empty{display:flex;align-items:center;gap:6px}
.gw-x{background:none;border:none;color:var(--faint);cursor:pointer;padding:4px;border-radius:6px}
.gw-x:hover{color:var(--red);background:var(--panel2)}
.gw-add{align-self:flex-start;margin-top:4px;background:none;border:1px solid var(--line);
  color:var(--muted);border-radius:8px;padding:8px 14px;font-size:13px;cursor:pointer;
  display:flex;align-items:center;gap:6px;font-family:inherit}
.gw-add:hover{border-color:var(--green);color:var(--ink)}

.gw-global{margin:22px 0;background:var(--panel);border:1px solid var(--line);border-radius:12px;padding:14px 16px}
.gw-global summary{cursor:pointer;font-size:13.5px;color:var(--muted)}
.gw-global summary:hover{color:var(--ink)}
.gw-global p{font-size:13px;color:var(--muted);line-height:1.5;margin:10px 0 0}
.gw-global code{background:var(--panel2);padding:1px 6px;border-radius:4px;color:var(--blue);font-size:12px}
.gw-err{display:flex;align-items:center;gap:8px;background:#3a1f24;border:1px solid var(--red);
  color:#ffb3c0;border-radius:10px;padding:12px 14px;font-size:13.5px;margin:18px 0}
.gw-cta{width:100%;margin-top:20px;background:var(--green);color:#06210d;border:none;
  border-radius:12px;padding:16px;font-size:16px;font-weight:700;cursor:pointer;
  display:flex;align-items:center;justify-content:center;gap:8px;font-family:inherit;transition:.15s}
.gw-cta:hover:not(:disabled){filter:brightness(1.08)}
.gw-cta:disabled{opacity:.4;cursor:not-allowed}
.gw-hint{text-align:center;color:var(--faint);font-size:12.5px;margin-top:10px}
.spin{animation:spin 1s linear infinite}@keyframes spin{to{transform:rotate(360deg)}}

.gw-dash{max-width:1040px;margin:0 auto}
.gw-dash-top{display:flex;justify-content:space-between;align-items:flex-end;gap:16px;margin-bottom:8px}
.gw-eyebrow{font-size:12px;letter-spacing:.12em;text-transform:uppercase;color:var(--green);font-weight:500}
.gw-dash-top h2{font-family:'Fraunces',serif;font-weight:600;font-size:clamp(22px,4vw,32px);margin:6px 0 0;line-height:1.1}
.gw-reset{background:var(--panel);border:1px solid var(--line);color:var(--muted);border-radius:8px;
  padding:9px 16px;font-size:13px;cursor:pointer;font-family:inherit;white-space:nowrap}
.gw-reset:hover{color:var(--ink);border-color:var(--green)}

.gw-band{margin:34px 0 14px;border-top:1px solid var(--line);padding-top:18px}
.gw-band-label{font-family:'Fraunces',serif;font-style:italic;font-size:20px;color:var(--ink)}

.gw-chips{display:flex;flex-wrap:wrap;gap:8px;margin-bottom:16px}
.gw-chip{background:var(--panel);border:1px solid var(--line);color:var(--muted);
  border-radius:999px;padding:7px 16px;font-size:14px;cursor:pointer;font-family:inherit;transition:.12s}
.gw-chip:hover{border-color:var(--green);color:var(--ink)}
.gw-chip.on{background:var(--green);border-color:var(--green);color:#06210d;font-weight:700}
.gw-chip.clear{border-style:dashed;font-size:12.5px}

.gw-grid{display:grid;grid-template-columns:1fr 1fr;gap:16px}
@media(max-width:760px){.gw-grid{grid-template-columns:1fr}.gw-dash-top{flex-direction:column;align-items:flex-start}}

.gw-card{background:var(--panel);border:1px solid var(--line);border-radius:14px;padding:18px;
  border-top:2px solid var(--accent,var(--line))}
.gw-card.wide{grid-column:1/-1}
.gw-card-h{display:flex;gap:11px;align-items:flex-start;margin-bottom:14px}
.gw-card-icon{color:var(--accent,var(--ink));margin-top:1px;flex-shrink:0;line-height:1}
.gw-emoji{font-size:18px}
.gw-card-h h3{font-size:16px;font-weight:700;margin:0}
.gw-card-h p{font-size:12.5px;color:var(--muted);margin:3px 0 0;line-height:1.4}

.gw-control{display:flex;align-items:center;gap:12px;margin-bottom:10px;font-size:12.5px;color:var(--muted)}
.gw-control span{flex:0 0 78px}
.gw-control input[type=range]{flex:1;accent-color:var(--accent,var(--green));height:4px}
.gw-control strong{flex:0 0 auto;color:var(--ink);font-variant-numeric:tabular-nums;min-width:54px;text-align:right}

.gw-list{display:flex;flex-direction:column;max-height:360px;overflow-y:auto;margin-top:6px}
.gw-film{display:flex;justify-content:space-between;align-items:center;gap:12px;
  padding:9px 0;border-bottom:1px solid var(--line)}
.gw-film:last-child{border-bottom:none}
.gw-film-main{min-width:0;flex:1}
.gw-film-title{display:block;font-size:13.5px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.gw-film-watchers{display:block;font-size:11px;color:var(--faint);margin-top:2px;
  white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.gw-empty{font-size:13px;color:var(--faint);padding:14px 0;text-align:center}

/* tıklanabilir yıldız */
.gw-star-wrap{position:relative;flex-shrink:0}
.gw-star-btn{display:inline-flex;align-items:center;gap:5px;background:var(--panel2);
  border:1px solid var(--line);color:var(--gold);border-radius:8px;padding:5px 10px;
  font-size:14px;font-weight:700;cursor:pointer;font-family:inherit;font-variant-numeric:tabular-nums;transition:.12s}
.gw-star-btn:hover:not(:disabled){border-color:var(--gold);background:#2a2418}
.gw-star-btn:disabled{opacity:.4;cursor:default}
.gw-pop{position:absolute;right:0;top:calc(100% + 6px);z-index:20;width:230px;
  background:#0f1317;border:1px solid var(--line);border-radius:12px;padding:12px;
  box-shadow:0 12px 32px rgba(0,0,0,.55)}
.gw-pop-h{font-size:12.5px;font-weight:700;margin-bottom:8px;color:var(--ink);line-height:1.3}
.gw-pop-empty{font-size:12px;color:var(--faint)}
.gw-pop-row{display:grid;grid-template-columns:1fr auto auto;gap:8px;align-items:center;
  padding:5px 0;font-size:12.5px;border-top:1px solid var(--line)}
.gw-pop-name{color:var(--ink);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.gw-pop-rate{color:var(--gold);font-weight:700;font-variant-numeric:tabular-nums}
.gw-pop-date{color:var(--faint);font-variant-numeric:tabular-nums;font-size:11px}
.gw-pop-foot{font-size:11px;color:var(--faint);margin-top:8px;padding-top:8px;border-top:1px solid var(--line);line-height:1.4}

.gw-skew{display:flex;align-items:center;gap:8px;font-size:12px;color:var(--muted);flex-shrink:0}
.gw-skew-arrow{color:var(--faint)}
.gw-skew-d{font-weight:700;font-variant-numeric:tabular-nums;padding:2px 8px;border-radius:6px}
.gw-skew-d.neg{color:var(--red);background:#3a1f24}
.gw-skew-d.pos{color:var(--green);background:#10301a}

.gw-rank{list-style:none;margin:0;padding:0}
.gw-rank li{display:flex;align-items:center;gap:12px;padding:10px 0;border-bottom:1px solid var(--line)}
.gw-rank li:last-child{border-bottom:none}
.gw-rank-n{font-family:'Fraunces',serif;font-size:18px;color:var(--accent,var(--gold));width:22px;flex-shrink:0}
.gw-rank-t{flex:1;font-size:14px;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}

.gw-pair{text-align:center;padding:14px 0}
.gw-pair-names{font-family:'Fraunces',serif;font-size:22px;display:flex;align-items:center;justify-content:center;gap:12px}
.gw-pair.twins .gw-pair-names{color:var(--green)}
.gw-pair.polar .gw-pair-names{color:var(--blue)}
.gw-pair-stat{font-size:12.5px;color:var(--muted);margin-top:8px}
.gw-pair-stat strong{color:var(--ink)}

.gw-table-wrap{overflow-x:auto}
.gw-table{width:100%;border-collapse:collapse;font-size:13px}
.gw-table th,.gw-table td{padding:9px 12px;text-align:right;white-space:nowrap;font-variant-numeric:tabular-nums}
.gw-table thead th{color:var(--muted);font-weight:500;border-bottom:1px solid var(--line);font-size:12px}
.gw-table th:first-child,.gw-table td:first-child{text-align:left}
.gw-th-row{color:var(--muted)}
.gw-table tbody tr{border-bottom:1px solid var(--line)}
.gw-table tbody tr:last-child{border-bottom:none}
.gw-table .grp{color:var(--violet);font-weight:700;background:rgba(183,148,246,.06)}
.gw-table thead .grp{color:var(--violet)}
.gw-tn{color:var(--faint);font-weight:400;font-size:10px}
.gw-table-note{font-size:11.5px;color:var(--faint);margin:12px 0 0;line-height:1.5}

.gw-foot{text-align:center;font-size:12px;color:var(--faint);margin-top:36px}
`;
