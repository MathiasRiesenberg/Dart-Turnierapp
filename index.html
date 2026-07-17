import { useState, useRef, useEffect } from "react";

// ── Farbwelt: Kreide-Scoreboard im Pub, Dartboard-Akzente ──
const C = {
  bg: "#22271F",
  surface: "#2B3128",
  surface2: "#343B30",
  line: "#3E4639",
  chalk: "#F1EDE0",
  dim: "#A9A795",
  red: "#D03A30",
  green: "#2E9E63",
  gold: "#D8A733",
};

const GROUP_LETTERS = ["A", "B", "C", "D", "E", "F", "G", "H"];
const GCOL = [C.red, C.green, C.gold, "#5B8DD9", "#B06AC9", "#D97B4A", "#4AC9B0", "#C94A7B"];
const PHASES = ["setup", "draw", "groups", "ko"];
const PHASE_LABEL = { setup: "Setup", draw: "Auslosung", groups: "Gruppen", ko: "K.o." };
const BOARDS = 3;

const shuffle = (arr) => {
  const a = [...arr];
  for (let i = a.length - 1; i > 0; i--) {
    const j = Math.floor(Math.random() * (i + 1));
    [a[i], a[j]] = [a[j], a[i]];
  }
  return a;
};

// Round Robin (Kreis-Methode) für beliebige Gruppengröße → geordnete Paarliste
const roundRobin = (n) => {
  const ids = Array.from({ length: n }, (_, i) => i);
  if (n % 2) ids.push(-1); // Freilos
  const m = ids.length;
  const pairs = [];
  let rot = ids.slice(1);
  for (let r = 0; r < m - 1; r++) {
    const round = [ids[0], ...rot];
    for (let i = 0; i < m / 2; i++) {
      const a = round[i], b = round[m - 1 - i];
      if (a !== -1 && b !== -1) pairs.push([a, b]);
    }
    rot = [rot[rot.length - 1], ...rot.slice(0, -1)];
  }
  return pairs;
};

// Standard-Setzreihenfolge für ein K.o.-Feld (1-basiert): 4 → [1,4,2,3], 8 → [1,8,4,5,2,7,3,6] …
const seedOrder = (n) => {
  let o = [1];
  while (o.length < n) {
    const next = [];
    o.forEach((s) => next.push(s, o.length * 2 + 1 - s));
    o = next;
  }
  return o;
};

// Gültige Gruppenzahlen: Gruppengrößen zwischen 3 und 6
const groupOptions = (n) => {
  const opts = [];
  for (let g = Math.ceil(n / 6); g <= Math.floor(n / 3); g++) if (g >= 2) opts.push(g);
  return opts;
};
const groupSizes = (n, g) => {
  const base = Math.floor(n / g), rest = n % g;
  return Array.from({ length: g }, (_, i) => base + (i < rest ? 1 : 0));
};
const koOptions = (n) => [2, 4, 8, 16].filter((k) => k < n);

// ── Dartboard-Badge (Signature-Element) ──
function BoardBadge({ letter, color, size = 44 }) {
  const seg = [];
  for (let i = 0; i < 12; i++) {
    seg.push(`${i % 2 ? "#171B15" : "#E7E2D2"} ${i * 30}deg ${(i + 1) * 30}deg`);
  }
  return (
    <div
      style={{
        width: size, height: size, borderRadius: "50%",
        background: `conic-gradient(${seg.join(",")})`,
        border: `3px solid ${color}`,
        display: "flex", alignItems: "center", justifyContent: "center",
        flexShrink: 0,
      }}
    >
      <div
        style={{
          width: size * 0.55, height: size * 0.55, borderRadius: "50%",
          background: color, color: "#171B15",
          display: "flex", alignItems: "center", justifyContent: "center",
          fontFamily: "'Alfa Slab One', Georgia, serif",
          fontSize: size * 0.34, lineHeight: 1,
        }}
      >
        {letter}
      </div>
    </div>
  );
}

export default function DartTournament() {
  const [phase, setPhase] = useState("setup");
  const [maxReached, setMaxReached] = useState(0);
  const [nPlayers, setNPlayers] = useState(12);
  const [gCount, setGCount] = useState(3);
  const [koSize, setKoSize] = useState(8);
  const [gLegs, setGLegs] = useState(3); // Legs zum Sieg in der Gruppe: 2 = Best of 3, 3 = Best of 5
  const [names, setNames] = useState(Array.from({ length: 12 }, (_, i) => `Spieler ${i + 1}`));
  const [groups, setGroups] = useState(null); // [[pIdx …] × gCount]
  const [drawShown, setDrawShown] = useState(0);
  const [gResults, setGResults] = useState({}); // "g-m" -> [legsA, legsB]
  const [openMatch, setOpenMatch] = useState(null);
  const [seeds, setSeeds] = useState(null); // Setzliste (Spieler-Indizes), Länge = koSize
  const [koResults, setKoResults] = useState({}); // id -> {a,b,la,lb}
  const [oneEighties, setOneEighties] = useState({});
  const [showStats, setShowStats] = useState(false);
  const drawTimer = useRef(null);

  useEffect(() => () => clearInterval(drawTimer.current), []);

  const name = (i) => (names[i] || "").trim() || `Spieler ${i + 1}`;
  const phaseIdx = PHASES.indexOf(phase);
  const goTo = (p) => { setOpenMatch(null); setPhase(p); };
  const reach = (p) => setMaxReached((m) => Math.max(m, PHASES.indexOf(p)));
  const hasResults = Object.keys(gResults).length > 0 || Object.keys(koResults).length > 0;

  const wipeTournament = () => {
    setGroups(null); setGResults({}); setSeeds(null); setKoResults({});
    setMaxReached(0); setOpenMatch(null);
  };

  // Einstellungen ändern → Turnierstand verwerfen (mit Rückfrage, wenn schon Ergebnisse da sind)
  const changeSetting = (apply) => {
    if (groups && (hasResults
      ? !window.confirm("Einstellung ändern? Auslosung und alle Ergebnisse werden gelöscht.")
      : false)) return;
    if (groups) wipeTournament();
    apply();
  };

  const setPlayers = (n) => changeSetting(() => {
    setNPlayers(n);
    setNames((old) => Array.from({ length: n }, (_, i) => old[i] ?? `Spieler ${i + 1}`));
    const gOpts = groupOptions(n);
    const idealG = gOpts.reduce((best, g) => (Math.abs(n / g - 4) < Math.abs(n / best - 4) ? g : best), gOpts[0]);
    setGCount(idealG);
    const kOpts = koOptions(n);
    setKoSize(kOpts.reduce((best, k) => (Math.abs(k - n * 0.66) < Math.abs(best - n * 0.66) ? k : best), kOpts[0]));
  });

  // Spielpläne je Gruppe
  const groupPlan = (gi) => roundRobin(groups[gi].length);

  // ── Auslosung ──
  const startDraw = () => {
    if (hasResults && !window.confirm("Neue Auslosung? Alle eingetragenen Ergebnisse werden gelöscht.")) return;
    setGResults({}); setKoResults({}); setSeeds(null);
    const order = shuffle(Array.from({ length: nPlayers }, (_, i) => i));
    const g = Array.from({ length: gCount }, () => []);
    order.forEach((p, i) => g[i % gCount].push(p));
    setGroups(g);
    setDrawShown(0);
    goTo("draw");
    reach("draw");
    clearInterval(drawTimer.current);
    let n = 0;
    drawTimer.current = setInterval(() => {
      n += 1;
      setDrawShown(n);
      if (n >= nPlayers) clearInterval(drawTimer.current);
    }, 450);
  };

  // ── Tabellen ──
  const standings = (gi) => {
    const rows = groups[gi].map((p) => ({ p, gp: 0, win: 0, loss: 0, lw: 0, ll: 0, pts: 0 }));
    const byP = Object.fromEntries(rows.map((r) => [r.p, r]));
    groupPlan(gi).forEach((pair, mi) => {
      const res = gResults[`${gi}-${mi}`];
      if (!res) return;
      const A = byP[groups[gi][pair[0]]], B = byP[groups[gi][pair[1]]];
      const [la, lb] = res;
      A.gp++; B.gp++;
      A.lw += la; A.ll += lb; B.lw += lb; B.ll += la;
      if (la > lb) { A.win++; A.pts += 2; B.loss++; } else { B.win++; B.pts += 2; A.loss++; }
    });
    const h2h = (a, b) => {
      const ia = groups[gi].indexOf(a.p), ib = groups[gi].indexOf(b.p);
      const plan = groupPlan(gi);
      const mi = plan.findIndex((pr) => (pr[0] === ia && pr[1] === ib) || (pr[0] === ib && pr[1] === ia));
      const res = gResults[`${gi}-${mi}`];
      if (!res) return 0;
      const aFirst = plan[mi][0] === ia;
      const [la, lb] = res;
      return (aFirst ? la > lb : lb > la) ? -1 : 1;
    };
    rows.sort((a, b) =>
      b.pts - a.pts ||
      (b.lw - b.ll) - (a.lw - a.ll) ||
      b.lw - a.lw ||
      h2h(a, b) ||
      name(a.p).localeCompare(name(b.p))
    );
    return rows;
  };

  const totalGroupMatches = groups ? groups.reduce((s, g) => s + (g.length * (g.length - 1)) / 2, 0) : 0;
  const groupsDone = groups && groups.every((_, gi) => groupPlan(gi).every((_, mi) => gResults[`${gi}-${mi}`]));
  const playedCount = groups ? groups.reduce((s, _, gi) => s + groupPlan(gi).filter((_, mi) => gResults[`${gi}-${mi}`]).length, 0) : 0;

  // ── Qualifikation: Platzierung zuerst, dann Quervergleich (pro Spiel normiert) ──
  const qualifierRanking = () => {
    const pool = [];
    groups.forEach((_, gi) => {
      standings(gi).forEach((r, pos) => pool.push({ ...r, pos }));
    });
    const per = (r, v) => (r.gp ? v / r.gp : 0);
    pool.sort((a, b) =>
      a.pos - b.pos ||
      per(b, b.pts) - per(a, a.pts) ||
      per(b, b.lw - b.ll) - per(a, a.lw - a.ll) ||
      per(b, b.lw) - per(a, a.lw) ||
      name(a.p).localeCompare(name(b.p))
    );
    return pool;
  };
  const qualifiedSet = () => new Set(qualifierRanking().slice(0, koSize).map((r) => r.p));

  const buildSeeds = () => {
    if (seeds && Object.keys(koResults).length > 0 &&
      !window.confirm("K.o.-Setzliste neu erstellen? Eingetragene K.o.-Ergebnisse werden gelöscht.")) return;
    setSeeds(qualifierRanking().slice(0, koSize).map((r) => r.p));
    setKoResults({});
    goTo("ko");
    reach("ko");
  };

  // ── K.o.-Struktur (Teilnehmer werden aus Ergebnissen abgeleitet) ──
  const stageName = (s) =>
    s === 16 ? "Achtelfinale" : s === 8 ? "Viertelfinale" : s === 4 ? "Halbfinale" : "Finale";

  const koDef = () => {
    if (!seeds) return null;
    const K = seeds.length;
    const winnerOf = (m) => {
      if (m.a === null || m.b === null) return null;
      const r = koResults[m.id];
      if (!r || r.a !== m.a || r.b !== m.b) return null;
      return r.la > r.lb ? m.a : m.b;
    };
    const loserOf = (m) => {
      const w = winnerOf(m);
      if (w === null) return null;
      return w === m.a ? m.b : m.a;
    };
    const ord = seedOrder(K);
    const stages = [];
    let prev = null;
    for (let size = K; size >= 2; size /= 2) {
      const count = size / 2;
      const matches = [];
      for (let m = 0; m < count; m++) {
        const a = prev ? winnerOf(prev[2 * m]) : seeds[ord[2 * m] - 1];
        const b = prev ? winnerOf(prev[2 * m + 1]) : seeds[ord[2 * m + 1] - 1];
        matches.push({
          id: `S${size}-${m}`, a, b,
          board: size === 2 ? 1 : (m % BOARDS) + 1,
        });
      }
      stages.push({ size, name: stageName(size), matches });
      prev = matches;
    }
    const sfStage = stages.find((s) => s.size === 4);
    const p3 = sfStage
      ? { id: "P3", a: loserOf(sfStage.matches[0]), b: loserOf(sfStage.matches[1]), board: 1 }
      : null;
    const finMatch = stages[stages.length - 1].matches[0];
    return { stages, p3, champion: winnerOf(finMatch) };
  };

  // ── Zeitschätzung ──
  const timeEstimate = () => {
    const sizes = groupSizes(nPlayers, gCount);
    const gm = sizes.reduce((s, x) => s + (x * (x - 1)) / 2, 0);
    const matchMin = gLegs === 3 ? 20 : 12;
    const lanes = Math.min(gCount, BOARDS);
    let min = Math.ceil(gm / lanes) * matchMin;
    for (let size = koSize; size >= 2; size /= 2) {
      const count = size / 2;
      const koMin = size === 2 ? 30 : 22;
      min += Math.ceil(count / Math.min(BOARDS, count)) * koMin;
    }
    if (koSize >= 4) min += 22; // Spiel um Platz 3
    min += 45; // Pausen
    return Math.round((min / 60) * 2) / 2;
  };

  // ── UI-Bausteine ──
  const btn = (primary) => ({
    background: primary ? C.red : "transparent",
    color: primary ? C.chalk : C.dim,
    border: primary ? "none" : `1px solid ${C.line}`,
    borderRadius: 8, padding: "12px 20px", cursor: "pointer",
    fontFamily: "'Barlow Semi Condensed', system-ui, sans-serif",
    fontSize: 16, fontWeight: 600, letterSpacing: "0.03em",
  });

  const card = {
    background: C.surface, border: `1px solid ${C.line}`,
    borderRadius: 12, padding: 16,
  };

  const selectStyle = {
    background: C.surface2, border: `1px solid ${C.line}`, borderRadius: 8,
    color: C.chalk, padding: "9px 10px", fontSize: 15, fontFamily: "inherit", width: "100%",
  };

  const scoreBtn = (color) => ({
    background: C.surface2, color: C.chalk, border: `1px solid ${color}`,
    borderRadius: 8, padding: "8px 0", cursor: "pointer", fontWeight: 700,
    fontFamily: "ui-monospace, monospace", fontSize: 15, flex: 1,
  });

  function ScorePicker({ a, b, legs, onPick, current }) {
    const opts = [];
    for (let l = 0; l < legs; l++) opts.push([legs, l]);
    return (
      <div style={{ marginTop: 10 }}>
        {[{ pl: a, mirror: false }, { pl: b, mirror: true }].map(({ pl, mirror }) => (
          <div key={pl} style={{ display: "flex", gap: 8, alignItems: "center", marginBottom: 8 }}>
            <span style={{ width: 110, fontSize: 14, color: C.dim, overflow: "hidden", textOverflow: "ellipsis", whiteSpace: "nowrap" }}>
              Sieg {name(pl)}
            </span>
            <div style={{ display: "flex", gap: 6, flex: 1 }}>
              {opts.map(([w, l]) => {
                const val = mirror ? [l, w] : [w, l];
                const active = current && current[0] === val[0] && current[1] === val[1];
                return (
                  <button
                    key={`${w}-${l}`}
                    style={{ ...scoreBtn(active ? C.gold : C.line), ...(active ? { background: C.gold, color: "#171B15" } : {}) }}
                    onClick={() => onPick(val)}
                  >
                    {val[0]}:{val[1]}
                  </button>
                );
              })}
            </div>
          </div>
        ))}
      </div>
    );
  }

  function MatchRow({ label, board, a, b, result, id, legs, onSave, locked }) {
    const open = openMatch === id;
    const done = !!result;
    return (
      <div style={{ borderTop: `1px solid ${C.line}`, padding: "10px 0" }}>
        <div
          style={{ display: "flex", alignItems: "center", gap: 8, cursor: locked ? "default" : "pointer" }}
          onClick={() => !locked && setOpenMatch(open ? null : id)}
        >
          {label && (
            <span style={{ fontSize: 11, color: C.dim, width: 72, fontWeight: 700, letterSpacing: "0.05em", lineHeight: 1.4 }}>
              {label}
              {board && <><br /><span style={{ color: C.gold, fontWeight: 600 }}>Board {board}</span></>}
            </span>
          )}
          <span style={{ flex: 1, fontSize: 15, textAlign: "right", fontWeight: done && result[0] > result[1] ? 700 : 400, color: a === null ? C.dim : C.chalk }}>
            {a === null ? "–" : name(a)}
          </span>
          <span style={{
            fontFamily: "ui-monospace, monospace", fontSize: 15, fontWeight: 700,
            color: done ? C.gold : C.dim, minWidth: 44, textAlign: "center",
            background: C.surface2, borderRadius: 6, padding: "3px 6px",
          }}>
            {done ? `${result[0]}:${result[1]}` : "vs"}
          </span>
          <span style={{ flex: 1, fontSize: 15, fontWeight: done && result[1] > result[0] ? 700 : 400, color: b === null ? C.dim : C.chalk }}>
            {b === null ? "–" : name(b)}
          </span>
        </div>
        {open && a !== null && b !== null && (
          <ScorePicker a={a} b={b} legs={legs} current={result} onPick={(val) => { onSave(val); setOpenMatch(null); }} />
        )}
      </div>
    );
  }

  function StatsPanel() {
    const ranked = Array.from({ length: nPlayers }, (_, i) => i)
      .map((p) => ({ p, n: oneEighties[p] || 0 }))
      .sort((a, b) => b.n - a.n || name(a.p).localeCompare(name(b.p)));
    return (
      <div style={card}>
        <h3 style={{ margin: "0 0 10px", fontFamily: "'Alfa Slab One', Georgia, serif", fontSize: 16 }}>180er-Liste</h3>
        <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill, minmax(200px, 1fr))", gap: 6 }}>
          {ranked.map(({ p, n }) => (
            <div key={p} style={{ display: "flex", alignItems: "center", gap: 8, background: C.surface2, borderRadius: 8, padding: "6px 10px" }}>
              <span style={{ flex: 1, fontSize: 14, overflow: "hidden", textOverflow: "ellipsis", whiteSpace: "nowrap" }}>{name(p)}</span>
              <span style={{ fontFamily: "ui-monospace, monospace", fontWeight: 700, color: n > 0 ? C.gold : C.dim, width: 22, textAlign: "center" }}>{n}</span>
              <button style={{ ...scoreBtn(C.line), flex: "none", width: 30, padding: "4px 0" }}
                onClick={() => setOneEighties({ ...oneEighties, [p]: Math.max(0, n - 1) })}>−</button>
              <button style={{ ...scoreBtn(C.green), flex: "none", width: 30, padding: "4px 0" }}
                onClick={() => setOneEighties({ ...oneEighties, [p]: n + 1 })}>+</button>
            </div>
          ))}
        </div>
      </div>
    );
  }

  // ── Menü + Zurück-Taste ──
  const nav = (
    <div style={{
      display: "flex", alignItems: "center", gap: 8, marginBottom: 18,
      position: "sticky", top: 0, zIndex: 10, background: C.bg, padding: "8px 0",
    }}>
      <button
        style={{
          ...btn(false), padding: "8px 12px", fontSize: 18, lineHeight: 1,
          opacity: phaseIdx > 0 ? 1 : 0.3, flexShrink: 0,
        }}
        disabled={phaseIdx === 0}
        onClick={() => goTo(PHASES[phaseIdx - 1])}
        aria-label="Zurück"
      >
        ←
      </button>
      <div style={{ display: "flex", gap: 6, flex: 1, overflowX: "auto" }}>
        {PHASES.map((p, i) => {
          const reachable = i <= maxReached;
          const active = p === phase;
          return (
            <button
              key={p}
              disabled={!reachable}
              onClick={() => goTo(p)}
              style={{
                flex: 1, minWidth: 76, padding: "9px 8px", borderRadius: 8, cursor: reachable ? "pointer" : "default",
                background: active ? C.surface2 : "transparent",
                border: `1px solid ${active ? C.gold : C.line}`,
                color: active ? C.chalk : reachable ? C.dim : "#565C50",
                fontFamily: "inherit", fontSize: 14, fontWeight: 600, letterSpacing: "0.03em",
                whiteSpace: "nowrap",
              }}
            >
              {PHASE_LABEL[p]}
            </button>
          );
        })}
      </div>
      <button
        style={{ ...btn(false), padding: "8px 12px", fontSize: 14, flexShrink: 0, borderColor: showStats ? C.gold : C.line, color: showStats ? C.chalk : C.dim }}
        onClick={() => setShowStats(!showStats)}
      >
        180er
      </button>
    </div>
  );

  const sizes = groupSizes(nPlayers, gCount);
  const sizesLabel = (g) => {
    const s = groupSizes(nPlayers, g);
    const uniq = [...new Set(s)];
    return uniq.length === 1 ? `${g} Gruppen à ${uniq[0]}` : `${g} Gruppen (${s.join("/")})`;
  };

  const header = (
    <div style={{ textAlign: "center", marginBottom: 16 }}>
      <div style={{ display: "flex", justifyContent: "center", gap: 10, marginBottom: 10 }}>
        {Array.from({ length: Math.min(gCount, 4) }, (_, i) => (
          <BoardBadge key={i} letter={GROUP_LETTERS[i]} color={GCOL[i]} size={34} />
        ))}
      </div>
      <h1 style={{ fontFamily: "'Alfa Slab One', Georgia, serif", fontSize: 30, margin: 0, color: C.chalk, letterSpacing: "0.02em" }}>
        Dart-Turnier
      </h1>
      <div style={{ color: C.dim, fontSize: 14, marginTop: 4 }}>
        {nPlayers} Spieler · {sizesLabel(gCount)} · K.o. ab {stageName(koSize)}
      </div>
    </div>
  );

  return (
    <div style={{
      minHeight: "100vh", background: C.bg, color: C.chalk,
      fontFamily: "'Barlow Semi Condensed', system-ui, sans-serif",
      padding: "16px 14px 60px",
    }}>
      <style>{`@import url('https://fonts.googleapis.com/css2?family=Alfa+Slab+One&family=Barlow+Semi+Condensed:wght@400;600;700&display=swap');`}</style>
      <div style={{ maxWidth: 860, margin: "0 auto" }}>
        {nav}
        {header}
        {showStats && <div style={{ marginBottom: 14 }}><StatsPanel /></div>}

        {/* ── Setup ── */}
        {phase === "setup" && (
          <div style={{ display: "grid", gap: 16 }}>
            <div style={card}>
              <h2 style={{ margin: "0 0 12px", fontSize: 18 }}>Turnier-Einstellungen</h2>
              <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fit, minmax(170px, 1fr))", gap: 10 }}>
                <label style={{ fontSize: 13, color: C.dim }}>
                  Spieleranzahl
                  <select style={{ ...selectStyle, marginTop: 4 }} value={nPlayers} onChange={(e) => setPlayers(Number(e.target.value))}>
                    {Array.from({ length: 19 }, (_, i) => i + 6).map((n) => (
                      <option key={n} value={n}>{n} Spieler</option>
                    ))}
                  </select>
                </label>
                <label style={{ fontSize: 13, color: C.dim }}>
                  Gruppen
                  <select style={{ ...selectStyle, marginTop: 4 }} value={gCount} onChange={(e) => changeSetting(() => setGCount(Number(e.target.value)))}>
                    {groupOptions(nPlayers).map((g) => (
                      <option key={g} value={g}>{sizesLabel(g)}</option>
                    ))}
                  </select>
                </label>
                <label style={{ fontSize: 13, color: C.dim }}>
                  Weiterkommer (K.o.-Feld)
                  <select style={{ ...selectStyle, marginTop: 4 }} value={koSize} onChange={(e) => changeSetting(() => setKoSize(Number(e.target.value)))}>
                    {koOptions(nPlayers).map((k) => (
                      <option key={k} value={k}>{k} Spieler — ab {stageName(k)}</option>
                    ))}
                  </select>
                </label>
                <label style={{ fontSize: 13, color: C.dim }}>
                  Gruppenphase
                  <select style={{ ...selectStyle, marginTop: 4 }} value={gLegs} onChange={(e) => changeSetting(() => setGLegs(Number(e.target.value)))}>
                    <option value={2}>Best of 3 Legs</option>
                    <option value={3}>Best of 5 Legs</option>
                  </select>
                </label>
              </div>
              <div style={{ color: C.dim, fontSize: 13, marginTop: 12, lineHeight: 1.6 }}>
                Weiter kommen die besten {koSize} der Gruppenphase: zuerst nach Gruppenplatzierung, bei gleicher Platzierung
                entscheidet der Quervergleich (Punkte, Leg-Differenz, Legs — pro Spiel gerechnet, falls die Gruppen ungleich groß sind).
              </div>
            </div>
            <div style={card}>
              <h2 style={{ margin: "0 0 12px", fontSize: 18 }}>Spieler eintragen</h2>
              <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill, minmax(180px, 1fr))", gap: 8 }}>
                {names.map((n, i) => (
                  <input
                    key={i}
                    value={n}
                    onFocus={(e) => e.target.select()}
                    onChange={(e) => setNames(names.map((x, j) => (j === i ? e.target.value : x)))}
                    style={{
                      background: C.surface2, border: `1px solid ${C.line}`, borderRadius: 8,
                      color: C.chalk, padding: "10px 12px", fontSize: 15, fontFamily: "inherit",
                    }}
                  />
                ))}
              </div>
              {groups && (
                <div style={{ color: C.dim, fontSize: 13, marginTop: 10 }}>
                  Namen lassen sich jederzeit korrigieren — Auslosung und Ergebnisse bleiben erhalten.
                </div>
              )}
            </div>
            <div style={card}>
              <h2 style={{ margin: "0 0 8px", fontSize: 18 }}>Modus & Zeit</h2>
              <div style={{ color: C.dim, fontSize: 14, lineHeight: 1.7 }}>
                501 Double-Out · Gruppen auf {Math.min(gCount, BOARDS)} Boards parallel · K.o. Best of 5, Finale Best of 7.<br />
                <b style={{ color: C.chalk }}>Geschätzte Dauer mit {BOARDS} Boards: ca. {timeEstimate()} Std.</b> (inkl. Pausen)
              </div>
            </div>
            <button style={btn(true)} onClick={startDraw}>
              {groups ? "Neu auslosen (löscht Ergebnisse)" : "Auslosung starten"}
            </button>
            {groups && (
              <button style={btn(false)} onClick={() => goTo("groups")}>Weiter zur Gruppenphase</button>
            )}
          </div>
        )}

        {/* ── Auslosung ── */}
        {phase === "draw" && groups && (
          <div>
            <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fit, minmax(220px, 1fr))", gap: 12 }}>
              {groups.map((grp, gi) => (
                <div key={gi} style={card}>
                  <div style={{ display: "flex", alignItems: "center", gap: 10, marginBottom: 10 }}>
                    <BoardBadge letter={GROUP_LETTERS[gi]} color={GCOL[gi]} size={36} />
                    <span style={{ fontFamily: "'Alfa Slab One', Georgia, serif", fontSize: 18 }}>Gruppe {GROUP_LETTERS[gi]}</span>
                  </div>
                  {grp.map((p, pi) => {
                    const revealIdx = pi * gCount + gi;
                    const shown = revealIdx < drawShown;
                    return (
                      <div key={p} style={{
                        padding: "8px 10px", marginBottom: 6, borderRadius: 8,
                        background: shown ? C.surface2 : "transparent",
                        border: `1px dashed ${shown ? "transparent" : C.line}`,
                        color: shown ? C.chalk : C.dim, fontSize: 15,
                        transition: "all .3s", minHeight: 20,
                      }}>
                        {shown ? name(p) : "…"}
                      </div>
                    );
                  })}
                </div>
              ))}
            </div>
            <div style={{ display: "flex", gap: 10, marginTop: 16, justifyContent: "center" }}>
              <button style={btn(false)} onClick={startDraw}>Neu losen</button>
              <button
                style={{ ...btn(true), opacity: drawShown >= nPlayers ? 1 : 0.4 }}
                disabled={drawShown < nPlayers}
                onClick={() => { goTo("groups"); reach("groups"); }}
              >
                Gruppenphase starten
              </button>
            </div>
          </div>
        )}

        {/* ── Gruppenphase ── */}
        {phase === "groups" && groups && (() => {
          const qual = qualifiedSet();
          return (
            <div style={{ display: "grid", gap: 14 }}>
              <div style={{ textAlign: "center", color: C.dim, fontSize: 14 }}>
                {playedCount} / {totalGroupMatches} Spielen eingetragen — Ergebnis antippen zum Eintragen oder Ändern.
                Gold hinterlegt = aktuell für die K.o.-Phase qualifiziert.
              </div>
              {groups.map((grp, gi) => {
                const tab = standings(gi);
                return (
                  <div key={gi} style={card}>
                    <div style={{ display: "flex", alignItems: "center", gap: 10, marginBottom: 12 }}>
                      <BoardBadge letter={GROUP_LETTERS[gi]} color={GCOL[gi]} size={36} />
                      <span style={{ fontFamily: "'Alfa Slab One', Georgia, serif", fontSize: 18 }}>Gruppe {GROUP_LETTERS[gi]}</span>
                      <span style={{
                        marginLeft: "auto", fontSize: 12, fontWeight: 700, color: C.gold,
                        border: `1px solid ${C.gold}`, borderRadius: 999, padding: "3px 10px", letterSpacing: "0.05em",
                      }}>
                        Board {(gi % BOARDS) + 1}
                      </span>
                    </div>
                    <table style={{ width: "100%", borderCollapse: "collapse", fontSize: 14, marginBottom: 8 }}>
                      <thead>
                        <tr style={{ color: C.dim, textAlign: "left" }}>
                          <th style={{ padding: "4px 6px", fontWeight: 600 }}>#</th>
                          <th style={{ padding: "4px 6px", fontWeight: 600 }}>Spieler</th>
                          <th style={{ padding: "4px 6px", fontWeight: 600, textAlign: "center" }}>S</th>
                          <th style={{ padding: "4px 6px", fontWeight: 600, textAlign: "center" }}>N</th>
                          <th style={{ padding: "4px 6px", fontWeight: 600, textAlign: "center" }}>Legs</th>
                          <th style={{ padding: "4px 6px", fontWeight: 600, textAlign: "center" }}>Pkt</th>
                        </tr>
                      </thead>
                      <tbody>
                        {tab.map((r, ri) => (
                          <tr key={r.p} style={{ borderTop: `1px solid ${C.line}`, background: qual.has(r.p) ? "rgba(216,167,51,0.09)" : "transparent" }}>
                            <td style={{ padding: "6px", color: qual.has(r.p) ? C.gold : C.dim, fontWeight: 700 }}>{ri + 1}</td>
                            <td style={{ padding: "6px", fontWeight: 600 }}>{name(r.p)}</td>
                            <td style={{ padding: "6px", textAlign: "center" }}>{r.win}</td>
                            <td style={{ padding: "6px", textAlign: "center" }}>{r.loss}</td>
                            <td style={{ padding: "6px", textAlign: "center", fontFamily: "ui-monospace, monospace" }}>{r.lw}:{r.ll}</td>
                            <td style={{ padding: "6px", textAlign: "center", fontWeight: 700, color: C.gold }}>{r.pts}</td>
                          </tr>
                        ))}
                      </tbody>
                    </table>
                    {groupPlan(gi).map((pair, mi) => (
                      <MatchRow
                        key={mi}
                        id={`${gi}-${mi}`}
                        a={grp[pair[0]]}
                        b={grp[pair[1]]}
                        result={gResults[`${gi}-${mi}`]}
                        legs={gLegs}
                        locked={false}
                        onSave={(val) => setGResults({ ...gResults, [`${gi}-${mi}`]: val })}
                      />
                    ))}
                  </div>
                );
              })}
              <button
                style={{ ...btn(true), opacity: groupsDone ? 1 : 0.4 }}
                disabled={!groupsDone}
                onClick={() => (seeds ? goTo("ko") : buildSeeds())}
              >
                {!groupsDone ? "Erst alle Gruppenspiele eintragen" : seeds ? "Weiter zur K.o.-Phase" : "K.o.-Phase auslosen"}
              </button>
              {groupsDone && seeds && (
                <button style={btn(false)} onClick={buildSeeds}>K.o.-Setzliste neu erstellen</button>
              )}
            </div>
          );
        })()}

        {/* ── K.o.-Phase ── */}
        {phase === "ko" && seeds && (() => {
          const k = koDef();
          const saveKo = (id, a, b) => (val) =>
            setKoResults({ ...koResults, [id]: { a, b, la: val[0], lb: val[1] } });
          const section = (title, matches, legs) => (
            <div key={title} style={card}>
              <h3 style={{ margin: "0 0 4px", fontFamily: "'Alfa Slab One', Georgia, serif", fontSize: 16, color: C.chalk }}>{title}</h3>
              {matches.map((m, i) => {
                const r = koResults[m.id];
                const valid = r && r.a === m.a && r.b === m.b ? [r.la, r.lb] : null;
                return (
                  <MatchRow
                    key={m.id}
                    id={m.id}
                    label={m.id === "P3" ? "P3" : `${i + 1}.`}
                    board={m.board}
                    a={m.a}
                    b={m.b}
                    result={valid}
                    legs={legs}
                    locked={m.a === null || m.b === null}
                    onSave={saveKo(m.id, m.a, m.b)}
                  />
                );
              })}
            </div>
          );
          return (
            <div style={{ display: "grid", gap: 14 }}>
              {k.champion !== null && (
                <div style={{ ...card, textAlign: "center", border: `2px solid ${C.gold}` }}>
                  <div style={{ fontSize: 13, color: C.gold, letterSpacing: "0.15em", fontWeight: 700 }}>TURNIERSIEGER</div>
                  <div style={{ fontFamily: "'Alfa Slab One', Georgia, serif", fontSize: 32, margin: "6px 0" }}>{name(k.champion)}</div>
                  <div style={{ color: C.dim, fontSize: 14 }}>🎯 Game Shot! Herzlichen Glückwunsch.</div>
                </div>
              )}
              <div style={{ color: C.dim, fontSize: 13, textAlign: "center" }}>
                Setzliste nach Gruppenplatzierung und Quervergleich. Spiel antippen zum Eintragen oder Ändern.
              </div>
              {k.stages.slice(0, -1).map((st) => section(`${st.name} · Best of 5`, st.matches, 3))}
              {k.p3 && section("Spiel um Platz 3 · Best of 5", [k.p3], 3)}
              {section("Finale · Best of 7", k.stages[k.stages.length - 1].matches, 4)}
              <div style={{ display: "flex", justifyContent: "center", gap: 10, flexWrap: "wrap" }}>
                <button
                  style={btn(false)}
                  onClick={() => {
                    if (window.confirm("Turnier komplett zurücksetzen?")) {
                      setPhase("setup"); wipeTournament(); setOneEighties({});
                    }
                  }}
                >
                  Neues Turnier
                </button>
              </div>
            </div>
          );
        })()}
      </div>
    </div>
  );
}
