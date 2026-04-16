<!DOCTYPE html>

<html lang="de">
<head>
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no, viewport-fit=cover"/>
  <meta name="apple-mobile-web-app-capable" content="yes"/>
  <meta name="mobile-web-app-capable" content="yes"/>
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent"/>
  <meta name="theme-color" content="#080814"/>
  <title>Kniffel</title>
  <style>
    html,body{margin:0;padding:0;height:100%;background:#080814;overflow:hidden}
    #root{height:100%}
  </style>
  <script>
    // Suppress Babel in-browser transformer warning
    const _cw = console.warn;
    console.warn = function(...a) {
      if (typeof a[0] === 'string' && a[0].includes('Babel')) return;
      _cw.apply(console, a);
    };
    // Trick Babel into thinking we are in production
    window.process = { env: { NODE_ENV: 'production' } };
  </script>
</head>
<body>
  <div id="root"></div>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/react/18.2.0/umd/react.production.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/react-dom/18.2.0/umd/react-dom.production.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/babel-standalone/7.23.2/babel.min.js"></script>
  <script type="text/babel" data-presets="react,env" data-type="module">
const { useState, useEffect, useRef } = React;

// ─── CATEGORIES ───────────────────────────────────────────────────────────────
const CATEGORIES = [
{ id:“ones”,          label:“Einser”,        upper:true,  desc:“Summe aller Einser” },
{ id:“twos”,          label:“Zweier”,        upper:true,  desc:“Summe aller Zweier” },
{ id:“threes”,        label:“Dreier”,        upper:true,  desc:“Summe aller Dreier” },
{ id:“fours”,         label:“Vierer”,        upper:true,  desc:“Summe aller Vierer” },
{ id:“fives”,         label:“Fünfer”,        upper:true,  desc:“Summe aller Fünfer” },
{ id:“sixes”,         label:“Sechser”,       upper:true,  desc:“Summe aller Sechser” },
{ id:“threeOfAKind”,  label:“Dreierpasch”,   upper:false, desc:“Summe aller Würfel” },
{ id:“fourOfAKind”,   label:“Viererpasch”,   upper:false, desc:“Summe aller Würfel” },
{ id:“fullHouse”,     label:“Full House”,    upper:false, desc:“25 Punkte” },
{ id:“smallStraight”, label:“Kleine Straße”, upper:false, desc:“30 Punkte” },
{ id:“largeStraight”, label:“Große Straße”,  upper:false, desc:“40 Punkte” },
{ id:“kniffel”,       label:“Kniffel”,       upper:false, desc:“50 Punkte” },
{ id:“chance”,        label:“Chance”,        upper:false, desc:“Summe aller Würfel” },
];

// ─── SKINS — each has 3D properties ──────────────────────────────────────────
// topLight: highlight gradient on top-left (as if lit from top-left)
// sideShade: the right/bottom edge shade color for 3D depth illusion
// baseColor: main face color
// accentColor: held accent / outline
const SKINS = [
{ id:“classic”,    name:“Klassisch”,        price:0,    rarity:“free”,
base:”#ffffff”, baseGrad:“linear-gradient(145deg,#fff 0%,#e8e8e8 60%,#d0d0d0 100%)”,
baseHeld:“linear-gradient(145deg,#fff9aa 0%,#f5e642 60%,#d4c200 100%)”,
side:”#b0b0b0”, sideHeld:”#9a8a00”,
dot:”#1a1a2e”, dotHeld:”#4a3a00”,
glow:“none”, glowHeld:“0 0 20px rgba(245,230,66,.4)”,
accent:”#f5e642” },

{ id:“midnight”,   name:“Mitternacht”,      price:60,   rarity:“common”,
base:”#1a1a2e”, baseGrad:“linear-gradient(145deg,#2a2a4a 0%,#1a1a2e 60%,#0d0d1a 100%)”,
baseHeld:“linear-gradient(145deg,#3a3a6e 0%,#2a2a4e 60%,#1a1a3e 100%)”,
side:”#060612”, sideHeld:”#0d0d2e”,
dot:”#6db8ff”, dotHeld:”#a0d4ff”,
glow:“none”, glowHeld:“0 0 20px rgba(109,184,255,.35)”,
accent:”#6db8ff” },

{ id:“forest”,     name:“Waldgrün”,         price:60,   rarity:“common”,
base:”#2d5a27”, baseGrad:“linear-gradient(145deg,#3d6a35 0%,#2d5a27 60%,#1a3a15 100%)”,
baseHeld:“linear-gradient(145deg,#6cee88 0%,#4cde78 60%,#2db855 100%)”,
side:”#0d2010”, sideHeld:”#1a5530”,
dot:”#a8f0b0”, dotHeld:”#0a2a0f”,
glow:“none”, glowHeld:“0 0 20px rgba(76,222,120,.35)”,
accent:”#4cde78” },

{ id:“slate”,      name:“Schiefergrau”,     price:60,   rarity:“common”,
base:”#3a3a4a”, baseGrad:“linear-gradient(145deg,#4a4a5e 0%,#3a3a4a 60%,#22222e 100%)”,
baseHeld:“linear-gradient(145deg,#8a8aaa 0%,#6a6a8a 60%,#4a4a6a 100%)”,
side:”#111118”, sideHeld:”#2a2a4a”,
dot:”#ccccee”, dotHeld:”#fff”,
glow:“none”, glowHeld:“0 0 18px rgba(106,106,138,.4)”,
accent:”#6a6a8a” },

{ id:“cream”,      name:“Vanille”,          price:60,   rarity:“common”,
base:”#f5e6cc”, baseGrad:“linear-gradient(145deg,#fff5e0 0%,#f5e6cc 60%,#e8d4aa 100%)”,
baseHeld:“linear-gradient(145deg,#ffe080 0%,#ffcc66 60%,#ffaa33 100%)”,
side:”#c8a870”, sideHeld:”#8a6010”,
dot:”#3a2a10”, dotHeld:”#1a1000”,
glow:“none”, glowHeld:“0 0 18px rgba(255,204,102,.4)”,
accent:”#ffcc66” },

{ id:“crimson”,    name:“Karmesin”,         price:100,  rarity:“rare”,
base:”#6b1a1a”, baseGrad:“linear-gradient(145deg,#8a2a2a 0%,#6b1a1a 60%,#3d0f0f 100%)”,
baseHeld:“linear-gradient(145deg,#ff6666 0%,#ff4444 60%,#cc2222 100%)”,
side:”#1a0000”, sideHeld:”#880000”,
dot:”#ffaaaa”, dotHeld:”#fff”,
glow:“none”, glowHeld:“0 0 22px rgba(255,68,68,.5)”,
accent:”#ff4444” },

{ id:“ocean”,      name:“Ozean”,            price:100,  rarity:“rare”,
base:”#0a3a5a”, baseGrad:“linear-gradient(145deg,#1a4a6a 0%,#0a3a5a 60%,#051a2e 100%)”,
baseHeld:“linear-gradient(145deg,#22aadd 0%,#0099cc 60%,#007aaa 100%)”,
side:”#020e1a”, sideHeld:”#005080”,
dot:”#7de8ff”, dotHeld:”#001a2e”,
glow:“none”, glowHeld:“0 0 22px rgba(0,153,204,.45)”,
accent:”#0099cc” },

{ id:“mint”,       name:“Minze”,            price:100,  rarity:“rare”,
base:”#1a4a3a”, baseGrad:“linear-gradient(145deg,#2a5a4a 0%,#1a4a3a 60%,#0d2e24 100%)”,
baseHeld:“linear-gradient(145deg,#66eebb 0%,#44ddaa 60%,#22bb88 100%)”,
side:”#051510”, sideHeld:”#1a6644”,
dot:”#aaffd8”, dotHeld:”#001a10”,
glow:“none”, glowHeld:“0 0 22px rgba(68,221,170,.45)”,
accent:”#44ddaa” },

{ id:“rose”,       name:“Roségold”,         price:100,  rarity:“rare”,
base:”#5a2a3a”, baseGrad:“linear-gradient(145deg,#6a3a4a 0%,#5a2a3a 60%,#3a1825 100%)”,
baseHeld:“linear-gradient(145deg,#ffaacc 0%,#ff88aa 60%,#dd6688 100%)”,
side:”#1a0810”, sideHeld:”#882244”,
dot:”#ffe0ea”, dotHeld:”#2a0010”,
glow:“none”, glowHeld:“0 0 22px rgba(255,136,170,.45)”,
accent:”#ff88aa” },

{ id:“lava”,       name:“Lava”,             price:100,  rarity:“rare”,
base:”#4a1a00”, baseGrad:“linear-gradient(145deg,#5a2a00 0%,#4a1a00 60%,#2e0d00 100%)”,
baseHeld:“linear-gradient(145deg,#ff8833 0%,#ff6600 60%,#ff3300 100%)”,
side:”#150500”, sideHeld:”#882200”,
dot:”#ffcc88”, dotHeld:”#1a0000”,
glow:“none”, glowHeld:“0 0 24px rgba(255,102,0,.55)”,
accent:”#ff6600” },

{ id:“royal”,      name:“Royal Lila”,       price:180,  rarity:“epic”,
base:”#3a1a6b”, baseGrad:“linear-gradient(145deg,#4a2a7e 0%,#3a1a6b 60%,#1f0d3d 100%)”,
baseHeld:“linear-gradient(145deg,#bb77ff 0%,#9b59ff 60%,#7b33ee 100%)”,
side:”#0d0520”, sideHeld:”#5500bb”,
dot:”#d4aaff”, dotHeld:”#1a0040”,
glow:“none”, glowHeld:“0 0 26px rgba(155,89,255,.55)”,
accent:”#9b59ff” },

{ id:“sunset”,     name:“Sonnenuntergang”,  price:180,  rarity:“epic”,
base:”#cc4400”, baseGrad:“linear-gradient(145deg,#dd5500 0%,#cc4400 60%,#994400 100%)”,
baseHeld:“linear-gradient(145deg,#ffaa22 0%,#ff8800 60%,#ff5500 100%)”,
side:”#441500”, sideHeld:”#883300”,
dot:”#ffe0aa”, dotHeld:”#3a1000”,
glow:“none”, glowHeld:“0 0 26px rgba(255,136,0,.55)”,
accent:”#ff8800” },

{ id:“neon”,       name:“Neon”,             price:180,  rarity:“epic”,
base:”#001a00”, baseGrad:“linear-gradient(145deg,#003300 0%,#001a00 60%,#000a00 100%)”,
baseHeld:“linear-gradient(145deg,#44ff66 0%,#00ff44 60%,#00cc33 100%)”,
side:”#000300”, sideHeld:”#007700”,
dot:”#00ff88”, dotHeld:”#000a00”,
glow:“0 0 14px rgba(0,255,68,.25)”, glowHeld:“0 0 30px rgba(0,255,68,.7),0 0 60px rgba(0,255,68,.2)”,
accent:”#00ff44” },

{ id:“ice”,        name:“Eis”,              price:180,  rarity:“epic”,
base:”#c8eeff”, baseGrad:“linear-gradient(145deg,#e8f8ff 0%,#c8eeff 40%,#a0d8f0 100%)”,
baseHeld:“linear-gradient(145deg,#f0fbff 0%,#e0f4ff 50%,#b0e8ff 100%)”,
side:”#70b8d8”, sideHeld:”#4090bb”,
dot:”#003355”, dotHeld:”#001a33”,
glow:“none”, glowHeld:“0 0 26px rgba(176,232,255,.6)”,
accent:”#88ccee” },

{ id:“obsidian”,   name:“Obsidian”,         price:180,  rarity:“epic”,
base:”#0e0e0e”, baseGrad:“linear-gradient(145deg,#222 0%,#111 50%,#050505 100%)”,
baseHeld:“linear-gradient(145deg,#555 0%,#333 50%,#1a1a1a 100%)”,
side:”#000”, sideHeld:”#1a1a1a”,
dot:”#888888”, dotHeld:”#cccccc”,
glow:“none”, glowHeld:“0 0 22px rgba(120,120,120,.4)”,
accent:”#555555” },

{ id:“galaxy”,     name:“Galaxie”,          price:300,  rarity:“legendary”,
base:”#0d0520”, baseGrad:“linear-gradient(145deg,#1e0a3a 0%,#0d0520 40%,#0a0e28 100%)”,
baseHeld:“linear-gradient(145deg,#6600aa 0%,#4a0080 40%,#200060 100%)”,
side:”#030110”, sideHeld:”#2a0055”,
dot:”#e0c0ff”, dotHeld:”#ffe080”,
glow:“0 0 16px rgba(100,0,200,.3)”, glowHeld:“0 0 30px rgba(150,50,255,.65),0 0 60px rgba(100,0,200,.3)”,
accent:”#aa44ff” },

{ id:“gold”,       name:“Massivgold”,       price:300,  rarity:“legendary”,
base:”#b8860b”, baseGrad:“linear-gradient(145deg,#d4a820 0%,#b8860b 50%,#8b6914 100%)”,
baseHeld:“linear-gradient(145deg,#ffe44d 0%,#ffd700 50%,#ffb800 100%)”,
side:”#5a3e00”, sideHeld:”#8a6a00”,
dot:”#3d2800”, dotHeld:”#1a0f00”,
glow:“0 0 14px rgba(200,150,0,.25)”, glowHeld:“0 0 30px rgba(255,215,0,.65),0 0 60px rgba(200,150,0,.3)”,
accent:”#ffd700” },

{ id:“chrome”,     name:“Chrom”,            price:400,  rarity:“legendary”,
base:”#c0c0c0”, baseGrad:“linear-gradient(145deg,#e8e8e8 0%,#c0c0c0 30%,#808080 70%,#a0a0a0 100%)”,
baseHeld:“linear-gradient(145deg,#fff 0%,#e0e0e0 30%,#aaaaaa 70%,#cccccc 100%)”,
side:”#484848”, sideHeld:”#606060”,
dot:”#1a1a1a”, dotHeld:”#111”,
glow:“none”, glowHeld:“0 0 26px rgba(200,200,200,.5)”,
accent:”#c0c0c0” },

{ id:“inferno”,    name:“Inferno”,          price:400,  rarity:“legendary”,
base:”#1a0000”, baseGrad:“linear-gradient(145deg,#3a0800 0%,#2a0400 40%,#1a0000 100%)”,
baseHeld:“linear-gradient(145deg,#ffcc00 0%,#ff6600 40%,#ff2200 100%)”,
side:”#080000”, sideHeld:”#660000”,
dot:”#ffaa55”, dotHeld:”#fff”,
glow:“0 0 14px rgba(255,50,0,.25)”, glowHeld:“0 0 32px rgba(255,68,0,.75),0 0 60px rgba(255,100,0,.35)”,
accent:”#ff4400” },

{ id:“diamond”,    name:“Diamant”,          price:500,  rarity:“legendary”,
base:”#d8f4ff”, baseGrad:“linear-gradient(145deg,#fff 0%,#d0f0ff 20%,#a8e4ff 55%,#e8f8ff 100%)”,
baseHeld:“linear-gradient(145deg,#fff 0%,#e0f8ff 30%,#c0f0ff 70%,#fff 100%)”,
side:”#80c8e8”, sideHeld:”#50a8cc”,
dot:”#004466”, dotHeld:”#002233”,
glow:“0 0 16px rgba(136,221,255,.35)”, glowHeld:“0 0 32px rgba(136,221,255,.75),0 0 64px rgba(180,240,255,.35)”,
accent:”#88ddff” },
];

const RC={ free:”#888”, common:”#6db8ff”, rare:”#4cde78”, epic:”#9b59ff”, legendary:”#ffd700” };
const RL={ free:“GRATIS”, common:“GEWÖHNLICH”, rare:“SELTEN”, epic:“EPISCH”, legendary:“LEGENDÄR” };

// ─── PACKS ────────────────────────────────────────────────────────────────────
const PACKS = [
{ id:“common_pack”,    name:“Gewöhnliches Pack”,  price:120,  rarity:“common”,    color:”#6db8ff”,
desc:“Enthält 1 gewöhnlichen oder selteneren Skin”,
pool:[“common”,“rare”],
weights:[70,30],
packVisual:“linear-gradient(145deg,#1a2a4a,#0d1a2e)”,
packBorder:”#6db8ff”,
packGlow:“0 0 20px rgba(109,184,255,.3)” },
{ id:“rare_pack”,      name:“Seltenes Pack”,      price:250,  rarity:“rare”,      color:”#4cde78”,
desc:“Enthält 1 seltenen oder epischen Skin”,
pool:[“rare”,“epic”],
weights:[65,35],
packVisual:“linear-gradient(145deg,#0a2a1a,#052010)”,
packBorder:”#4cde78”,
packGlow:“0 0 20px rgba(76,222,120,.35)” },
{ id:“epic_pack”,      name:“Episches Pack”,      price:450,  rarity:“epic”,      color:”#9b59ff”,
desc:“Enthält 1 epischen oder legendären Skin”,
pool:[“epic”,“legendary”],
weights:[60,40],
packVisual:“linear-gradient(145deg,#1a0a3a,#0d0520)”,
packBorder:”#9b59ff”,
packGlow:“0 0 24px rgba(155,89,255,.4)” },
{ id:“legendary_pack”, name:“Legendäres Pack”,    price:700,  rarity:“legendary”, color:”#ffd700”,
desc:“Garantiert ein legendärer Skin”,
pool:[“legendary”],
weights:[100],
packVisual:“linear-gradient(145deg,#2a1a00,#1a0e00)”,
packBorder:”#ffd700”,
packGlow:“0 0 30px rgba(255,215,0,.5)” },
];

function getPackResult(pack, ownedSkins) {
const weights = pack.weights;
const total = weights.reduce((a,b)=>a+b,0);
let r = Math.random()*total, chosenRarity = pack.pool[pack.pool.length-1];
for (let i=0;i<weights.length;i++){r-=weights[i];if(r<=0){chosenRarity=pack.pool[i];break;}}
const candidates = SKINS.filter(s=>s.rarity===chosenRarity&&!ownedSkins.includes(s.id));
if (!candidates.length) {
// fallback: any skin of that rarity (even owned) — return null to signal duplicate
const all = SKINS.filter(s=>s.rarity===chosenRarity);
return { skin: all[Math.floor(Math.random()*all.length)], duplicate: true };
}
return { skin: candidates[Math.floor(Math.random()*candidates.length)], duplicate: false };
}

// ─── TROPHIES ─────────────────────────────────────────────────────────────────
const TROPHIES = [
{ id:“score_100”,    cat:“Punkte”,     icon:“🥉”, title:“Erste Punkte”,        desc:“Erreiche 100 Punkte”,                   check:s=>s.bestScore>=100 },
{ id:“score_200”,    cat:“Punkte”,     icon:“⭐”,  title:“Guter Start”,         desc:“Erreiche 200 Punkte”,                   check:s=>s.bestScore>=200 },
{ id:“score_250”,    cat:“Punkte”,     icon:“🌟”,  title:“Starkes Spiel”,       desc:“Erreiche 250 Punkte”,                   check:s=>s.bestScore>=250 },
{ id:“score_300”,    cat:“Punkte”,     icon:“💎”,  title:“Meisterklasse”,       desc:“Erreiche 300 Punkte”,                   check:s=>s.bestScore>=300 },
{ id:“score_320”,    cat:“Punkte”,     icon:“🔮”,  title:“Fast Perfektion”,     desc:“Erreiche 320 Punkte”,                   check:s=>s.bestScore>=320 },
{ id:“score_350”,    cat:“Punkte”,     icon:“👑”,  title:“Kniffel-Legende”,     desc:“Erreiche 350 Punkte”,                   check:s=>s.bestScore>=350 },
{ id:“total_1000”,   cat:“Punkte”,     icon:“📈”,  title:“Tausender”,           desc:“1000 Gesamtpunkte”,                     check:s=>s.totalScore>=1000 },
{ id:“total_5000”,   cat:“Punkte”,     icon:“📊”,  title:“Fünftausender”,       desc:“5000 Gesamtpunkte”,                     check:s=>s.totalScore>=5000 },
{ id:“first_game”,   cat:“Spiele”,     icon:“🎲”,  title:“Erstmals Gewürfelt”,  desc:“Schließe dein erstes Spiel ab”,         check:s=>s.gamesPlayed>=1 },
{ id:“games_5”,      cat:“Spiele”,     icon:“🎮”,  title:“Routinier”,           desc:“Spiele 5 Spiele”,                       check:s=>s.gamesPlayed>=5 },
{ id:“games_10”,     cat:“Spiele”,     icon:“🎯”,  title:“Fleißig”,             desc:“Spiele 10 Spiele”,                      check:s=>s.gamesPlayed>=10 },
{ id:“games_25”,     cat:“Spiele”,     icon:“🏅”,  title:“Veteran”,             desc:“Spiele 25 Spiele”,                      check:s=>s.gamesPlayed>=25 },
{ id:“games_50”,     cat:“Spiele”,     icon:“🥈”,  title:“Halbhundert”,         desc:“Spiele 50 Spiele”,                      check:s=>s.gamesPlayed>=50 },
{ id:“games_100”,    cat:“Spiele”,     icon:“🏆”,  title:“Kniffel-Gott”,        desc:“Spiele 100 Spiele”,                     check:s=>s.gamesPlayed>=100 },
{ id:“kniffel_hit”,  cat:“Kniffel”,    icon:“🎯”,  title:“Kniffel!”,            desc:“Würfle deinen ersten Kniffel”,          check:s=>s.kniffelCount>=1 },
{ id:“kniffel_3”,    cat:“Kniffel”,    icon:“🔥”,  title:“Kniffel-Profi”,       desc:“3 Kniffel insgesamt”,                   check:s=>s.kniffelCount>=3 },
{ id:“kniffel_10”,   cat:“Kniffel”,    icon:“💥”,  title:“Kniffel-Maschine”,    desc:“10 Kniffel insgesamt”,                  check:s=>s.kniffelCount>=10 },
{ id:“kniffel_25”,   cat:“Kniffel”,    icon:“🌋”,  title:“Kniffel-Vulkan”,      desc:“25 Kniffel insgesamt”,                  check:s=>s.kniffelCount>=25 },
{ id:“bonus_earned”, cat:“Bonus”,      icon:“🎁”,  title:“Bonus-Jäger”,         desc:“Erreiche den Oberen Block Bonus”,       check:s=>s.bonusCount>=1 },
{ id:“bonus_5”,      cat:“Bonus”,      icon:“💰”,  title:“Bonus-König”,         desc:“Bonus 5 Mal erreicht”,                  check:s=>s.bonusCount>=5 },
{ id:“bonus_20”,     cat:“Bonus”,      icon:“🏦”,  title:“Bonus-Baron”,         desc:“Bonus 20 Mal erreicht”,                 check:s=>s.bonusCount>=20 },
{ id:“streak_3”,     cat:“Serien”,     icon:“🔆”,  title:“Heiße Serie”,         desc:“3× in Folge 200+ Punkte”,              check:s=>s.highScoreStreak>=3 },
{ id:“streak_5”,     cat:“Serien”,     icon:“⚡”,  title:“Donnerstreak”,        desc:“5× in Folge 200+ Punkte”,              check:s=>s.highScoreStreak>=5 },
{ id:“streak_10”,    cat:“Serien”,     icon:“🌪️”,  title:“Unaufhaltbar”,        desc:“10× in Folge 200+ Punkte”,             check:s=>s.highScoreStreak>=10 },
{ id:“no_zeros”,     cat:“Perfektion”, icon:“✨”,  title:“Makellos”,            desc:“Kein Null-Eintrag in einem Spiel”,      check:s=>s.noZeroGames>=1 },
{ id:“no_zeros_5”,   cat:“Perfektion”, icon:“💫”,  title:“Immer Makellos”,      desc:“5 makellose Spiele”,                    check:s=>s.noZeroGames>=5 },
{ id:“large_str”,    cat:“Würfe”,      icon:“📏”,  title:“Straßenkehrer”,       desc:“Würfle eine Große Straße”,              check:s=>s.largeStraightCount>=1 },
{ id:“large_str_10”, cat:“Würfe”,      icon:“🛣️”,  title:“Straßen-Profi”,       desc:“10 Große Straßen insgesamt”,            check:s=>s.largeStraightCount>=10 },
{ id:“fullhouse_10”, cat:“Würfe”,      icon:“🏠”,  title:“Hausmeister”,         desc:“10 Full Houses insgesamt”,              check:s=>s.fullHouseCount>=10 },
{ id:“chance_30”,    cat:“Würfe”,      icon:“🎰”,  title:“Glücksritter”,        desc:“Chance mit 30+ Punkten gespielt”,       check:s=>s.bestChance>=30 },
{ id:“xp_500”,       cat:“Fortschritt”,icon:“⬆️”,  title:“XP-Sammler”,          desc:“Sammle 500 XP”,                         check:s=>s.xp>=500 },
{ id:“xp_2000”,      cat:“Fortschritt”,icon:“🚀”,  title:“XP-Profi”,            desc:“Sammle 2000 XP”,                        check:s=>s.xp>=2000 },
{ id:“xp_5000”,      cat:“Fortschritt”,icon:“🌠”,  title:“XP-Legende”,          desc:“Sammle 5000 XP”,                        check:s=>s.xp>=5000 },
{ id:“level_5”,      cat:“Fortschritt”,icon:“🎖️”,  title:“Aufsteiger”,          desc:“Erreiche Level 5”,                      check:s=>getLvl(s.xp).cur.lvl>=5 },
{ id:“level_10”,     cat:“Fortschritt”,icon:“🏅”,  title:“Maximallevel”,        desc:“Erreiche Level 10”,                     check:s=>getLvl(s.xp).cur.lvl>=10 },
{ id:“first_skin”,   cat:“Shop”,       icon:“🎨”,  title:“Stil bewusst”,        desc:“Kaufe deinen ersten Skin”,              check:s=>(s.ownedSkins||[]).length>=2 },
{ id:“collector”,    cat:“Shop”,       icon:“🖼️”,  title:“Sammler”,             desc:“Besitze 5 Skins”,                       check:s=>(s.ownedSkins||[]).length>=5 },
{ id:“fashionista”,  cat:“Shop”,       icon:“💅”,  title:“Fashionista”,         desc:“Besitze 10 Skins”,                      check:s=>(s.ownedSkins||[]).length>=10 },
{ id:“skin_legend”,  cat:“Shop”,       icon:“👸”,  title:“Skin-Legende”,        desc:“Besitze alle 20 Skins”,                 check:s=>(s.ownedSkins||[]).length>=20 },
{ id:“pack_opener”,  cat:“Shop”,       icon:“📦”,  title:“Pack-Öffner”,         desc:“Öffne deinen ersten Pack”,              check:s=>(s.packsOpened||0)>=1 },
{ id:“pack_10”,      cat:“Shop”,       icon:“🎁”,  title:“Pack-Jäger”,          desc:“Öffne 10 Packs”,                        check:s=>(s.packsOpened||0)>=10 },
{ id:“custom_set”,   cat:“Shop”,       icon:“🎭”,  title:“Individualist”,       desc:“5 verschiedene Würfel-Skins ausgerüstet”,check:s=>(new Set(Object.values(s.dieSlots||{}))).size>=5 },
];

const TROPHY_CATS=[“Punkte”,“Spiele”,“Kniffel”,“Bonus”,“Serien”,“Würfe”,“Perfektion”,“Fortschritt”,“Shop”];

// ─── LEVELS ───────────────────────────────────────────────────────────────────
const LEVELS=[
{lvl:1,name:“Anfänger”,xpNeeded:0,color:”#888”},{lvl:2,name:“Lehrling”,xpNeeded:100,color:”#6db8ff”},
{lvl:3,name:“Spieler”,xpNeeded:250,color:”#6db8ff”},{lvl:4,name:“Routinier”,xpNeeded:500,color:”#4cde78”},
{lvl:5,name:“Kenner”,xpNeeded:900,color:”#4cde78”},{lvl:6,name:“Experte”,xpNeeded:1400,color:”#f5e642”},
{lvl:7,name:“Meister”,xpNeeded:2100,color:”#f5e642”},{lvl:8,name:“Champion”,xpNeeded:3000,color:”#ffaa00”},
{lvl:9,name:“Großmeister”,xpNeeded:4200,color:”#ffaa00”},{lvl:10,name:“Legende”,xpNeeded:6000,color:”#ff6b6b”},
];

function getLvl(xp){let c=LEVELS[0],n=LEVELS[1];for(let i=LEVELS.length-1;i>=0;i–){if(xp>=LEVELS[i].xpNeeded){c=LEVELS[i];n=LEVELS[i+1]||null;break;}}return{cur:c,next:n,prog:n?(xp-c.xpNeeded)/(n.xpNeeded-c.xpNeeded):1};}
function calcXP(sc,bon,kn,nz){let x=Math.floor(sc/5);if(bon)x+=20;x+=kn*30;if(nz)x+=15;if(sc>=300)x+=40;if(sc>=350)x+=60;return x;}
function calcScore(id,dice){const c=Array(7).fill(0);dice.forEach(d=>c[d]++);const sum=dice.reduce((a,b)=>a+b,0),v=[1,2,3,4,5,6];switch(id){case”ones”:return c[1];case”twos”:return c[2]*2;case”threes”:return c[3]*3;case”fours”:return c[4]*4;case”fives”:return c[5]*5;case”sixes”:return c[6]*6;case”threeOfAKind”:return v.some(x=>c[x]>=3)?sum:0;case”fourOfAKind”:return v.some(x=>c[x]>=4)?sum:0;case”fullHouse”:return v.some(x=>c[x]===3)&&v.some(x=>c[x]===2)?25:0;case”smallStraight”:{const s=[…new Set(dice)].sort().join(””);return(s.includes(“1234”)||s.includes(“2345”)||s.includes(“3456”))?30:0;}case”largeStraight”:{const s=[…new Set(dice)].sort().join(””);return(s===“12345”||s===“23456”)?40:0;}case”kniffel”:return v.some(x=>c[x]===5)?50:0;case”chance”:return sum;default:return 0;}}
function getTier(pts,id){if(id===“kniffel”&&pts===50)return”legendary”;if(pts>=40)return”great”;if(pts>=20)return”good”;if(pts>0)return”ok”;return”zero”;}
const TIER={legendary:{bg:“linear-gradient(135deg,rgba(255,180,0,.2),rgba(255,120,0,.1))”,border:”#ffaa00”,dot:”#ffaa00”,label:“LEGENDÄR”,lc:”#ffaa00”},great:{bg:“linear-gradient(135deg,rgba(80,255,120,.13),rgba(40,180,90,.06))”,border:”#4cde78”,dot:”#4cde78”,label:“TOP”,lc:”#4cde78”},good:{bg:“linear-gradient(135deg,rgba(245,230,66,.11),rgba(200,180,0,.05))”,border:”#f5e642”,dot:”#f5e642”,label:“GUT”,lc:”#c8b800”},ok:{bg:“rgba(255,255,255,.04)”,border:“rgba(255,255,255,.1)”,dot:”#777”,label:“OK”,lc:”#777”},zero:{bg:“rgba(255,50,50,.03)”,border:“rgba(255,80,80,.12)”,dot:”#cc4444”,label:“0 PKT”,lc:”#cc4444”}};
const DOTS={1:[[50,50]],2:[[25,25],[75,75]],3:[[25,25],[50,50],[75,75]],4:[[25,25],[75,25],[25,75],[75,75]],5:[[25,25],[75,25],[50,50],[25,75],[75,75]],6:[[25,20],[75,20],[25,50],[75,50],[25,80],[75,80]]};

// ─── STORAGE ──────────────────────────────────────────────────────────────────
const SK=“kniffel_v4”;
const DEF={xp:0,gamesPlayed:0,bestScore:0,totalScore:0,kniffelCount:0,bonusCount:0,highScoreStreak:0,currentStreak:0,noZeroGames:0,fullHouseCount:0,largeStraightCount:0,bestChance:0,unlockedTrophies:[],ownedSkins:[“classic”],dieSlots:{0:“classic”,1:“classic”,2:“classic”,3:“classic”,4:“classic”},packsOpened:0};
function loadP(){try{const raw=localStorage.getItem(SK);if(raw){const p={…DEF,…JSON.parse(raw)};if(!p.dieSlots)p.dieSlots={0:“classic”,1:“classic”,2:“classic”,3:“classic”,4:“classic”};return p;}return{…DEF};}catch{return{…DEF};}}
function saveP(p){try{localStorage.setItem(SK,JSON.stringify(p));}catch{}}

// ─── DIE ─────────────────────────────────────────────────────────────────────
const Die3D = ({ value, held, rolling, onClick, skin, size=56, rollId=0 }) => {
const s = skin || SKINS[0];
const r = Math.round(size * 0.17);
const dots = DOTS[value] || DOTS[1];
return (
<div onClick={onClick} style={{
width:size, height:size, flexShrink:0, cursor:“pointer”,
userSelect:“none”, WebkitTapHighlightColor:“transparent”,
borderRadius:r,
background: held ? s.baseHeld : s.baseGrad,
boxShadow: held
? `0 0 0 3px ${s.accent}, 0 6px 20px rgba(0,0,0,.4), inset 0 1px 0 rgba(255,255,255,.3)`
: `0 4px 14px rgba(0,0,0,.45), inset 0 1px 0 rgba(255,255,255,.25)`,
animation: rolling ? “dieRoll .45s cubic-bezier(.4,0,.2,1)” : “none”,
transform: rolling ? “none” : held ? “scale(1.08) translateY(-3px)” : “scale(1)”,
transition: rolling ? “none” : “transform .2s cubic-bezier(.34,1.56,.64,1)”,
filter: held && s.glowHeld !== “none” ? `drop-shadow(${s.glowHeld})` : “none”,
overflow:“hidden”, position:“relative”,
}}>
<svg width={size} height={size} viewBox=“0 0 100 100” style={{display:“block”}}>
{dots.map(([cx,cy],i) => (
<g key={i}>
<circle cx={cx} cy={cy} r={10} fill={held ? s.dotHeld : s.dot}/>
</g>
))}
</svg>
</div>
);
};

// Mini die for shop/header
const MiniDie3D = ({ skin, size=34, value=2 }) => {
const s = skin || SKINS[0];
const r = Math.round(size * 0.18);
const dots = DOTS[value] || DOTS[2];
return (
<div style={{width:size,height:size,flexShrink:0,userSelect:“none”,borderRadius:r,background:s.baseGrad,
boxShadow:`0 3px 10px rgba(0,0,0,.4), inset 0 1px 0 rgba(255,255,255,.2)`,overflow:“hidden”}}>
<svg width={size} height={size} viewBox=“0 0 100 100” style={{display:“block”}}>
{dots.map(([cx,cy],i)=>(<circle key={i} cx={cx} cy={cy} r={9} fill={s.dot}/>))}
</svg>
</div>
);
};

// ─── PACK VISUAL ──────────────────────────────────────────────────────────────
const Pack3D = ({ pack, size=100, onClick, flipping=false, opened=false }) => {
const edgeW = Math.round(size * 0.06);
const r = Math.round(size * 0.12);
return (
<div onClick={onClick} style={{
position:“relative”, width:size, height:size*1.4,
cursor:“pointer”, userSelect:“none”, WebkitTapHighlightColor:“transparent”,
transform: flipping ? “rotateY(180deg) scale(.9)” : opened ? “scale(.95) rotateX(20deg)” : “scale(1)”,
transition:“transform .5s cubic-bezier(.4,0,.2,1)”,
filter:`drop-shadow(${pack.packGlow})`,
}}>
{/* Shadow base */}
<div style={{position:“absolute”,inset:0,borderRadius:r,background:“rgba(0,0,0,.5)”,transform:`translate(${edgeW}px,${edgeW}px)`,zIndex:0}}/>
{/* Pack body */}
<div style={{position:“absolute”,inset:0,borderRadius:r,background:pack.packVisual,border:`1px solid ${pack.packBorder}44`,zIndex:1,overflow:“hidden”,
boxShadow:`inset 0 2px 0 rgba(255,255,255,.15), inset -${edgeW}px -${edgeW}px 0 rgba(0,0,0,.3)`}}>
{/* Shine */}
<div style={{position:“absolute”,inset:0,background:“linear-gradient(135deg,rgba(255,255,255,.2) 0%,rgba(255,255,255,.05) 30%,transparent 60%)”,zIndex:2}}/>
{/* Rarity stripe */}
<div style={{position:“absolute”,top:“30%”,left:0,right:0,height:“40%”,background:`linear-gradient(90deg,transparent,${pack.color}22,${pack.color}44,${pack.color}22,transparent)`,zIndex:3}}/>
{/* Icon */}
<div style={{position:“absolute”,inset:0,display:“flex”,flexDirection:“column”,alignItems:“center”,justifyContent:“center”,zIndex:4}}>
<div style={{fontSize:size*.3,lineHeight:1,marginBottom:size*.06}}>📦</div>
<div style={{fontSize:size*.08,color:pack.color,fontFamily:”‘DM Mono’,monospace”,letterSpacing:2,fontWeight:700,textAlign:“center”,padding:“0 8px”}}>{RL[pack.rarity]}</div>
</div>
{/* Stars decoration for legendary */}
{pack.rarity===“legendary”&&[…Array(6)].map((_,i)=>(
<div key={i} style={{position:“absolute”,fontSize:size*.08,opacity:.4,
top:`${15+Math.random()*70}%`,left:`${5+Math.random()*90}%`,zIndex:3}}>✦</div>
))}
</div>
</div>
);
};

// ─── PACK OPENING OVERLAY ─────────────────────────────────────────────────────
function PackOpenOverlay({ pack, onResult, ownedSkins }) {
const [phase, setPhase] = useState(“idle”); // idle > shaking > flip > reveal
const [result, setResult] = useState(null);

const handleTap = () => {
if (phase === “idle”) {
setPhase(“shaking”);
setTimeout(() => {
const res = getPackResult(pack, ownedSkins);
setResult(res);
setPhase(“flip”);
setTimeout(() => setPhase(“reveal”), 550);
}, 700);
} else if (phase === “reveal” && result) {
onResult(result);
}
};

const skin = result ? SKINS.find(s=>s.id===result.skin.id)||SKINS[0] : null;

return (
<div onClick={handleTap} style={{position:“fixed”,inset:0,background:“rgba(0,0,0,.95)”,display:“flex”,flexDirection:“column”,alignItems:“center”,justifyContent:“center”,zIndex:300,backdropFilter:“blur(16px)”,cursor:“pointer”}}>
<style>{`@keyframes shake{0%,100%{transform:translateX(0) rotate(0)}20%{transform:translateX(-8px) rotate(-4deg)}40%{transform:translateX(8px) rotate(4deg)}60%{transform:translateX(-5px) rotate(-2deg)}80%{transform:translateX(5px) rotate(2deg)}} @keyframes float{0%,100%{transform:translateY(0)}50%{transform:translateY(-8px)}} @keyframes reveal-in{from{opacity:0;transform:scale(.5) rotateY(90deg)}to{opacity:1;transform:scale(1) rotateY(0)}}`}</style>

```
  {phase !== "reveal" && (
    <>
      <div style={{fontSize:12,color:"#444",letterSpacing:3,fontFamily:"'DM Mono',monospace",marginBottom:24}}>
        {phase==="idle"?"ANTIPPEN ZUM ÖFFNEN":phase==="shaking"?"ÖFFNET ...":""}
      </div>
      <div style={{animation:phase==="shaking"?"shake .4s ease 2":phase==="idle"?"float 2s ease infinite":"none",marginBottom:28}}>
        <Pack3D pack={pack} size={120} flipping={phase==="flip"}/>
      </div>
      <div style={{fontSize:10,color:"#555",fontFamily:"'DM Mono',monospace",letterSpacing:2}}>{pack.name}</div>
      <div style={{fontSize:9,color:pack.color,fontFamily:"'DM Mono',monospace",letterSpacing:1,marginTop:4}}>{pack.desc}</div>
    </>
  )}

  {phase === "reveal" && result && skin && (
    <div style={{textAlign:"center",animation:"reveal-in .5s cubic-bezier(.34,1.56,.64,1)"}}>
      <div style={{fontSize:9,color:"#555",letterSpacing:3,fontFamily:"'DM Mono',monospace",marginBottom:16}}>
        {result.duplicate?"DUPLIKAT — ERSTATTUNG":"NEUER SKIN"}
      </div>
      {/* Big 3D die preview */}
      <div style={{display:"flex",gap:10,justifyContent:"center",marginBottom:20}}>
        {[1,2,3,4,5].map(v=>(
          <Die3D key={v} value={v} held={false} rolling={false} onClick={()=>{}} skin={skin} size={52}/>
        ))}
      </div>
      <div style={{fontSize:26,fontWeight:700,color:"#fff",fontFamily:"'Bebas Neue',sans-serif",letterSpacing:3,marginBottom:4}}>{skin.name}</div>
      <div style={{fontSize:10,color:RC[skin.rarity],letterSpacing:2,fontFamily:"'DM Mono',monospace",fontWeight:700,marginBottom:8}}>{RL[skin.rarity]}</div>
      {result.duplicate&&<div style={{fontSize:9,color:"#888",fontFamily:"'DM Mono',monospace",marginBottom:8}}>+{Math.round(pack.price*0.3)} XP Erstattung</div>}
      <div style={{fontSize:9,color:"#333",fontFamily:"'DM Mono',monospace",marginTop:16,letterSpacing:2}}>TIPPEN ZUM FORTFAHREN</div>
    </div>
  )}
</div>
```

);
}

// ─── TOAST ────────────────────────────────────────────────────────────────────
function Toast({items,onDone}){
const [idx,setIdx]=useState(0),[vis,setVis]=useState(true);
useEffect(()=>{const t=setTimeout(()=>{setVis(false);setTimeout(()=>{if(idx+1<items.length){setIdx(i=>i+1);setVis(true);}else onDone();},300);},2500);return()=>clearTimeout(t);},[idx]);
if(!items.length)return null;
const it=items[idx];
const cols={purchase:[”#1a4a2a”,”#4cde78”],level:[”#1a2a4a”,”#6db8ff”],trophy:[”#3a2a00”,”#ffaa00”]};
const [bg,ac]=cols[it.type]||cols.trophy;
return(
<div style={{position:“fixed”,top:12,left:“50%”,transform:vis?“translateX(-50%) translateY(0)”:“translateX(-50%) translateY(-70px)”,zIndex:500,background:bg,border:`1px solid ${ac}44`,borderRadius:16,padding:“11px 15px”,maxWidth:“calc(100vw - 28px)”,boxShadow:`0 8px 32px rgba(0,0,0,.6)`,opacity:vis?1:0,transition:“all .3s cubic-bezier(.34,1.56,.64,1)”,display:“flex”,alignItems:“center”,gap:11,minWidth:210,userSelect:“none”}}>
<div style={{fontSize:24,lineHeight:1,flexShrink:0}}>{it.icon}</div>
<div style={{flex:1,minWidth:0}}>
<div style={{fontSize:7,color:ac,letterSpacing:2,fontFamily:”‘DM Mono’,monospace”,fontWeight:700,marginBottom:1}}>{it.type===“purchase”?“GEKAUFT”:it.type===“level”?“LEVEL AUFSTIEG”:“TROPHÄE”}</div>
<div style={{fontSize:12,fontWeight:700,color:”#fff”,fontFamily:”‘Bebas Neue’,sans-serif”,letterSpacing:1,whiteSpace:“nowrap”,overflow:“hidden”,textOverflow:“ellipsis”}}>{it.title}</div>
<div style={{fontSize:8,color:“rgba(255,255,255,.5)”,fontFamily:”‘DM Mono’,monospace”}}>{it.desc}</div>
</div>
</div>
);
}

// ─── GAME SCREEN ──────────────────────────────────────────────────────────────
function GameScreen({dice,held,rollsLeft,rolling,scores,lastRolled,hoverCat,dieSlots,bonus,bonusProg,totalScore,rollCount,onRoll,onToggleHold,onScoreCategory,onHoverCat}){
const getSkin=i=>SKINS.find(s=>s.id===(dieSlots[i]||“classic”))||SKINS[0];
const suggestions=lastRolled?CATEGORIES.filter(c=>scores[c.id]===undefined).map(c=>({…c,pts:calcScore(c.id,dice)})).sort((a,b)=>b.pts-a.pts):[];
return(
<div style={{flex:1,overflowY:“auto”,padding:“12px 14px 0”}}>
<div style={{background:“rgba(255,255,255,.03)”,border:“1px solid rgba(255,255,255,.06)”,borderRadius:18,padding:“18px 10px 14px”,marginBottom:10}}>
<div style={{fontSize:8,color:”#1e1e3a”,letterSpacing:3,textAlign:“center”,marginBottom:14,fontFamily:”‘DM Mono’,monospace”}}>{rollsLeft===3?“TIPPEN ZUM WÜRFELN”:rollsLeft===0?“KATEGORIE WÄHLEN ↓”:“WÜRFEL HALTEN · NOCHMAL WÜRFELN”}</div>
<div style={{display:“flex”,gap:7,justifyContent:“center”}}>
{dice.map((d,i)=>(
<div key={i} style={{display:“flex”,flexDirection:“column”,alignItems:“center”,gap:6}}>
<Die3D key={`die-${i}-${rollCount}`} value={d} held={held[i]} rolling={rolling&&!held[i]} onClick={()=>onToggleHold(i)} skin={getSkin(i)} size={56} rollId={rollCount}/>
<div style={{width:56,height:2,borderRadius:2,background:held[i]?”#f5e642”:“transparent”,transition:“background .2s”,marginTop:2}}/>
</div>
))}
</div>
</div>
<button onClick={onRoll} disabled={rollsLeft===0||rolling} style={{width:“100%”,padding:“14px”,borderRadius:14,border:“none”,marginBottom:10,background:rollsLeft===0?“rgba(255,255,255,.04)”:“linear-gradient(135deg,#f5e642,#e6c800)”,color:rollsLeft===0?”#333”:”#1a1200”,fontFamily:”‘Bebas Neue’,sans-serif”,fontSize:22,letterSpacing:4,cursor:rollsLeft===0?“not-allowed”:“pointer”,boxShadow:rollsLeft>0?“0 4px 20px rgba(245,230,66,.3)”:“none”,transition:“all .2s”,WebkitTapHighlightColor:“transparent”}}>
{rolling?“WÜRFELT …”:rollsLeft===0?“KATEGORIE WÄHLEN”:`WÜRFELN (${rollsLeft})`}
</button>
<div style={{display:“grid”,gridTemplateColumns:“1fr 1fr”,gap:8,marginBottom:10}}>
<div style={{background:“rgba(245,230,66,.05)”,border:“1px solid rgba(245,230,66,.12)”,borderRadius:12,padding:“10px 12px”,textAlign:“center”}}>
<div style={{fontSize:7,color:”#555”,letterSpacing:2,fontFamily:”‘DM Mono’,monospace”}}>PUNKTE</div>
<div style={{fontFamily:”‘Bebas Neue’,sans-serif”,fontSize:30,color:”#f5e642”,lineHeight:1.1}}>{totalScore}</div>
</div>
<div style={{background:“rgba(255,255,255,.03)”,border:“1px solid rgba(255,255,255,.06)”,borderRadius:12,padding:“10px 12px”}}>
<div style={{display:“flex”,justifyContent:“space-between”,marginBottom:5}}><span style={{fontSize:7,color:”#555”,fontFamily:”‘DM Mono’,monospace”}}>BONUS</span><span style={{fontSize:7,fontWeight:700,color:bonus>0?”#f5e642”:”#333”,fontFamily:”‘DM Mono’,monospace”}}>{bonusProg}/63{bonus>0?” ✓”:””}</span></div>
<div style={{height:5,background:“rgba(255,255,255,.07)”,borderRadius:3,overflow:“hidden”}}><div style={{height:“100%”,width:`${(bonusProg/63)*100}%`,background:bonus>0?”#f5e642”:“linear-gradient(90deg,#f5e642,#e6c800)”,borderRadius:3,transition:“width .5s ease”}}/></div>
<div style={{fontSize:7,color:”#1e1e2a”,marginTop:4,fontFamily:”‘DM Mono’,monospace”}}>+35 bei ≥63</div>
</div>
</div>
{!lastRolled?(
<div style={{background:“rgba(255,255,255,.02)”,border:“1px solid rgba(255,255,255,.04)”,borderRadius:16,padding:“26px 16px”,textAlign:“center”}}>
<div style={{fontSize:32,marginBottom:8}}>🎲</div>
<div style={{color:”#1a1a2a”,fontSize:10,letterSpacing:2,lineHeight:1.8,fontFamily:”‘DM Mono’,monospace”}}>WÜRFLE UM MÖGLICHKEITEN ZU SEHEN</div>
</div>
):(
<>
<div style={{fontSize:8,color:”#1e1e3a”,letterSpacing:2,marginBottom:7,fontFamily:”‘DM Mono’,monospace”}}>MÖGLICHKEITEN — TIPPEN ZUM EINTRAGEN</div>
{suggestions.map((cat,idx)=>{
const tier=getTier(cat.pts,cat.id),ts=TIER[tier],isHov=hoverCat===cat.id;
return(
<div key={cat.id} onClick={()=>onScoreCategory(cat.id)} onTouchStart={()=>onHoverCat(cat.id)} onTouchEnd={()=>onHoverCat(null)} onMouseEnter={()=>onHoverCat(cat.id)} onMouseLeave={()=>onHoverCat(null)}
style={{display:“flex”,alignItems:“center”,justifyContent:“space-between”,padding:“11px 13px”,borderRadius:12,marginBottom:5,cursor:“pointer”,background:isHov?ts.bg:tier===“zero”?“rgba(255,255,255,.01)”:“rgba(255,255,255,.03)”,border:`1px solid ${isHov?ts.border:"rgba(255,255,255,.04)"}`,transition:“all .15s”,WebkitTapHighlightColor:“transparent”,animation:`pop-in .15s ease ${idx*.03}s both`}}>
<div style={{display:“flex”,alignItems:“center”,gap:10}}>
<div style={{width:24,height:24,borderRadius:7,display:“flex”,alignItems:“center”,justifyContent:“center”,flexShrink:0,background:idx===0&&cat.pts>0?ts.bg:“rgba(255,255,255,.03)”,border:`1px solid ${idx===0&&cat.pts>0?ts.border:"rgba(255,255,255,.06)"}`,fontSize:9,fontWeight:700,color:idx===0&&cat.pts>0?ts.dot:”#2a2a2a”,fontFamily:”‘DM Mono’,monospace”}}>{idx+1}</div>
<div>
<div style={{fontSize:13,fontWeight:600,color:cat.pts>0?”#ddd”:”#3a3a3a”,fontFamily:”‘DM Mono’,monospace”}}>{cat.label}</div>
<div style={{fontSize:7,color:ts.lc,letterSpacing:1,fontWeight:700,marginTop:1,fontFamily:”‘DM Mono’,monospace”}}>{ts.label}</div>
</div>
</div>
<div style={{display:“flex”,alignItems:“center”,gap:5}}>
<div style={{fontFamily:”‘Bebas Neue’,sans-serif”,fontSize:26,color:cat.pts>0?ts.dot:”#cc4444”,lineHeight:1}}>{cat.pts}</div>
<div style={{fontSize:10,color:isHov?ts.dot:”#1a1a2a”}}>›</div>
</div>
</div>
);
})}
<div style={{fontSize:7,color:”#1a1a2a”,textAlign:“center”,marginTop:4,marginBottom:4,fontFamily:”‘DM Mono’,monospace”,letterSpacing:1}}>{rollsLeft>0?`NOCH ${rollsLeft} WURF${rollsLeft>1?"VERSUCHE":"VERSUCH"}`:“KEINE WÜRFE MEHR”}</div>
</>
)}
</div>
);
}

// ─── BLOCK SCREEN ─────────────────────────────────────────────────────────────
function BlockScreen({scores,dice,lastRolled,hoverCat,onScoreCategory,onHoverCat}){
function Row({cat}){const scored=scores[cat.id]!==undefined,canScore=!scored&&lastRolled,isHov=hoverCat===cat.id;const pts=canScore?calcScore(cat.id,dice):null,tier=pts!==null?getTier(pts,cat.id):null,ts=tier?TIER[tier]:null;return(<div onClick={()=>canScore&&onScoreCategory(cat.id)} onMouseEnter={()=>onHoverCat(cat.id)} onMouseLeave={()=>onHoverCat(null)} onTouchStart={()=>canScore&&onHoverCat(cat.id)} onTouchEnd={()=>onHoverCat(null)} style={{display:“flex”,justifyContent:“space-between”,alignItems:“center”,padding:“11px 13px”,borderRadius:10,marginBottom:3,cursor:canScore?“pointer”:“default”,transition:“all .15s”,WebkitTapHighlightColor:“transparent”,background:isHov&&canScore&&ts?ts.bg:scored?“rgba(245,230,66,.05)”:“rgba(255,255,255,.02)”,borderLeft:scored?“3px solid #f5e642”:canScore&&ts?`3px solid ${ts.border}`:“3px solid transparent”}}><div style={{display:“flex”,alignItems:“center”,gap:7}}>{canScore&&ts&&<div style={{width:5,height:5,borderRadius:“50%”,background:ts.dot,flexShrink:0}}/>}<div><div style={{fontSize:13,fontWeight:600,color:scored?”#f5e642”:canScore?”#ccc”:”#3a3a3a”,fontFamily:”‘DM Mono’,monospace”}}>{cat.label}</div><div style={{fontSize:7,color:”#1e1e1e”,fontFamily:”‘DM Mono’,monospace”}}>{cat.desc}</div></div></div><div style={{fontSize:15,fontWeight:700,fontFamily:”‘DM Mono’,monospace”,color:scored?”#fff”:pts!==null?(pts===0?”#cc4444”:ts?.dot):”#222”,minWidth:30,textAlign:“right”}}>{scored?scores[cat.id]:pts!==null?pts:”—”}</div></div>);}
return(<div style={{flex:1,overflowY:“auto”,padding:“12px 14px 0”}}><div style={{background:“rgba(255,255,255,.03)”,border:“1px solid rgba(255,255,255,.06)”,borderRadius:16,padding:“13px”,marginBottom:9}}><div style={{fontSize:8,color:”#f5e642”,letterSpacing:2,marginBottom:9,fontWeight:700,fontFamily:”‘DM Mono’,monospace”}}>OBERER BLOCK</div>{CATEGORIES.filter(c=>c.upper).map(cat=><Row key={cat.id} cat={cat}/>)}</div><div style={{background:“rgba(255,255,255,.03)”,border:“1px solid rgba(255,255,255,.06)”,borderRadius:16,padding:“13px”}}><div style={{fontSize:8,color:”#f5e642”,letterSpacing:2,marginBottom:9,fontWeight:700,fontFamily:”‘DM Mono’,monospace”}}>UNTERER BLOCK</div>{CATEGORIES.filter(c=>!c.upper).map(cat=><Row key={cat.id} cat={cat}/>)}</div></div>);
}

// ─── TROPHY SCREEN ────────────────────────────────────────────────────────────
function TrophyScreen({profile}){
const owned=profile?.unlockedTrophies||[];
const pct=Math.round((owned.length/TROPHIES.length)*100);
return(
<div style={{flex:1,display:“flex”,flexDirection:“column”,overflow:“hidden”}}>
<div style={{padding:“10px 14px 8px”,flexShrink:0,display:“flex”,alignItems:“center”,justifyContent:“space-between”}}>
<div style={{fontSize:9,color:”#ffaa00”,fontFamily:”‘DM Mono’,monospace”,fontWeight:700,letterSpacing:1}}>TROPHÄEN</div>
<div style={{display:“flex”,alignItems:“center”,gap:8}}>
<div style={{width:80,height:5,background:“rgba(255,255,255,.07)”,borderRadius:3,overflow:“hidden”}}>
<div style={{height:“100%”,width:`${pct}%`,background:“linear-gradient(90deg,#ffaa00,#f5e642)”,borderRadius:3,transition:“width .6s ease”}}/>
</div>
<div style={{fontSize:9,color:”#ffaa00”,fontFamily:”‘DM Mono’,monospace”,fontWeight:700,whiteSpace:“nowrap”}}>{owned.length}/{TROPHIES.length}</div>
</div>
</div>
<div style={{flex:1,overflowY:“auto”,padding:“0 14px”}}>
{TROPHIES.map(t=>{
const u=owned.includes(t.id);
return(
<div key={t.id} style={{display:“flex”,alignItems:“center”,gap:12,padding:“11px 13px”,borderRadius:13,marginBottom:6,background:u?“linear-gradient(135deg,rgba(255,170,0,.07),rgba(200,130,0,.04))”:“rgba(255,255,255,.02)”,border:`1px solid ${u?"rgba(255,170,0,.16)":"rgba(255,255,255,.04)"}`,opacity:u?1:.4}}>
<div style={{fontSize:22,filter:u?“none”:“grayscale(1) brightness(.3)”,flexShrink:0,lineHeight:1}}>{t.icon}</div>
<div style={{flex:1}}>
<div style={{fontSize:11,fontWeight:700,color:u?”#ffaa00”:”#1e1e1e”,fontFamily:”‘DM Mono’,monospace”}}>{t.title}</div>
<div style={{fontSize:8,color:u?”#555”:”#141414”,marginTop:2,fontFamily:”‘DM Mono’,monospace”}}>{t.desc}</div>
</div>
<div style={{fontSize:13,color:u?”#ffaa00”:”#1a1a1a”,flexShrink:0}}>{u?“✓”:“○”}</div>
</div>
);
})}
</div>
</div>
);
}

// ─── SHOP SCREEN ──────────────────────────────────────────────────────────────
function ShopScreen({profile,onBuy,onEquipDie,onOpenPack}){
const [tab,setTab]=useState(“packs”); // packs | equip
const [selectedPack,setSelectedPack]=useState(null); // pack detail view
const [equipping,setEquipping]=useState(null);
const owned=profile?.ownedSkins||[“classic”];
const dieSlots=profile?.dieSlots||{0:“classic”,1:“classic”,2:“classic”,3:“classic”,4:“classic”};
const xp=profile?.xp||0;

// Pack detail overlay
if (selectedPack) {
const pack = selectedPack;
const canAfford = xp >= pack.price;
// Only show skins that could possibly drop from this pack
const possibleSkins = SKINS.filter(s => pack.pool.includes(s.rarity));
return (
<div style={{flex:1,display:“flex”,flexDirection:“column”,overflow:“hidden”}}>
<div style={{flex:1,overflowY:“auto”,padding:“12px 14px 0”}}>
{/* Back */}
<button onClick={()=>setSelectedPack(null)} style={{display:“flex”,alignItems:“center”,gap:6,background:“none”,border:“none”,color:”#555”,fontFamily:”‘DM Mono’,monospace”,fontSize:10,letterSpacing:1,cursor:“pointer”,marginBottom:12,padding:0,WebkitTapHighlightColor:“transparent”}}>
← ZURÜCK
</button>
{/* Big pack preview */}
<div style={{display:“flex”,justifyContent:“center”,marginBottom:16}}>
<Pack3D pack={pack} size={110}/>
</div>
<div style={{textAlign:“center”,marginBottom:16}}>
<div style={{fontFamily:”‘Bebas Neue’,sans-serif”,fontSize:28,color:”#fff”,letterSpacing:2}}>{pack.name}</div>
<div style={{fontSize:8,color:pack.color,letterSpacing:2,fontWeight:700,fontFamily:”‘DM Mono’,monospace”,marginTop:2}}>{RL[pack.rarity]}</div>
<div style={{fontSize:10,color:”#444”,marginTop:6,fontFamily:”‘DM Mono’,monospace”}}>{pack.desc}</div>
</div>
{/* Chances */}
<div style={{background:“rgba(255,255,255,.03)”,border:“1px solid rgba(255,255,255,.06)”,borderRadius:12,padding:“12px 14px”,marginBottom:14}}>
<div style={{fontSize:8,color:”#555”,letterSpacing:2,marginBottom:10,fontFamily:”‘DM Mono’,monospace”}}>CHANCEN</div>
{pack.pool.map((r,i)=>(
<div key={r} style={{display:“flex”,alignItems:“center”,justifyContent:“space-between”,marginBottom:8}}>
<div style={{display:“flex”,alignItems:“center”,gap:8}}>
<div style={{width:10,height:10,borderRadius:“50%”,background:RC[r],flexShrink:0}}/>
<span style={{fontSize:10,color:”#888”,fontFamily:”‘DM Mono’,monospace”}}>{RL[r]}</span>
</div>
<div style={{flex:1,height:4,background:“rgba(255,255,255,.06)”,borderRadius:2,margin:“0 10px”,overflow:“hidden”}}>
<div style={{height:“100%”,width:`${pack.weights[i]}%`,background:RC[r],borderRadius:2}}/>
</div>
<span style={{fontSize:10,fontWeight:700,color:RC[r],fontFamily:”‘DM Mono’,monospace”}}>{pack.weights[i]}%</span>
</div>
))}
</div>
{/* Possible skins preview — blurred/hidden to keep mystery, just show silhouettes */}
<div style={{marginBottom:14}}>
<div style={{fontSize:8,color:”#444”,letterSpacing:2,marginBottom:10,fontFamily:”‘DM Mono’,monospace”}}>MÖGLICHE RARITÄTEN ({possibleSkins.length} Skins)</div>
<div style={{display:“flex”,gap:6,flexWrap:“wrap”}}>
{pack.pool.map(r=>{
const count = SKINS.filter(s=>s.rarity===r).length;
return(
<div key={r} style={{display:“flex”,alignItems:“center”,gap:6,padding:“6px 10px”,borderRadius:8,background:`${RC[r]}18`,border:`1px solid ${RC[r]}33`}}>
<div style={{width:8,height:8,borderRadius:“50%”,background:RC[r]}}/>
<span style={{fontSize:9,color:RC[r],fontFamily:”‘DM Mono’,monospace”,fontWeight:700}}>{RL[r]} · {count} Skins</span>
</div>
);
})}
</div>
</div>
{/* Open button */}
<button onClick={()=>canAfford&&onOpenPack(pack)} style={{width:“100%”,padding:“15px”,borderRadius:14,border:“none”,background:canAfford?`linear-gradient(135deg,${pack.color},${pack.color}99)`:“rgba(255,255,255,.04)”,color:canAfford?”#000”:”#2a2a2a”,fontFamily:”‘Bebas Neue’,sans-serif”,fontSize:22,letterSpacing:4,cursor:canAfford?“pointer”:“not-allowed”,boxShadow:canAfford?`0 4px 20px ${pack.color}44`:“none”,WebkitTapHighlightColor:“transparent”}}>
{canAfford?`ÖFFNEN — ${pack.price} XP`:`ZU WENIG XP (${pack.price})`}
</button>
{!canAfford&&<div style={{fontSize:8,color:”#333”,textAlign:“center”,marginTop:8,fontFamily:”‘DM Mono’,monospace”}}>Dir fehlen {pack.price-xp} XP · Spiel mehr um XP zu verdienen</div>}
</div>
</div>
);
}

return(
<div style={{flex:1,display:“flex”,flexDirection:“column”,overflow:“hidden”}}>
<div style={{padding:“8px 14px 0”,flexShrink:0}}>
<div style={{display:“flex”,justifyContent:“space-between”,alignItems:“center”,background:“rgba(109,184,255,.06)”,border:“1px solid rgba(109,184,255,.12)”,borderRadius:12,padding:“9px 13px”,marginBottom:8}}>
<div><div style={{fontSize:7,color:”#333”,letterSpacing:2,fontFamily:”‘DM Mono’,monospace”}}>GUTHABEN</div><div style={{fontFamily:”‘Bebas Neue’,sans-serif”,fontSize:24,color:”#6db8ff”,lineHeight:1}}>{xp} XP</div></div>
<div style={{fontSize:8,color:”#1e1e2e”,fontFamily:”‘DM Mono’,monospace”,textAlign:“right”,lineHeight:1.7}}>Durch Spielen<br/>verdienen</div>
</div>
<div style={{display:“flex”,gap:0,borderRadius:10,overflow:“hidden”,border:“1px solid rgba(255,255,255,.07)”,marginBottom:0}}>
{[[“packs”,“📦 Packs”],[“equip”,“🎨 Ausrüsten”]].map(([id,lbl])=>(
<button key={id} onClick={()=>setTab(id)} style={{flex:1,padding:“9px 4px”,border:“none”,background:tab===id?“rgba(245,230,66,.1)”:“rgba(255,255,255,.02)”,color:tab===id?”#f5e642”:”#333”,fontFamily:”‘DM Mono’,monospace”,fontSize:9,letterSpacing:1,cursor:“pointer”,fontWeight:tab===id?700:400,borderBottom:tab===id?“2px solid #f5e642”:“2px solid transparent”,transition:“all .2s”,WebkitTapHighlightColor:“transparent”}}>{lbl}</button>
))}
</div>
</div>
<div style={{flex:1,overflowY:“auto”,padding:“10px 14px 0”}}>
{/* PACKS TAB */}
{tab===“packs”&&(
<div>
<div style={{fontSize:8,color:”#1e1e2e”,letterSpacing:2,marginBottom:10,fontFamily:”‘DM Mono’,monospace”}}>PACK KAUFEN & ÖFFNEN — ZUFÄLLIGER SKIN</div>
{PACKS.map(pack=>{
const canAfford=xp>=pack.price;
return(
<div key={pack.id} onClick={()=>setSelectedPack(pack)}
style={{marginBottom:10,padding:“14px”,background:“rgba(255,255,255,.03)”,border:`1px solid ${pack.color}2a`,borderRadius:14,cursor:“pointer”,WebkitTapHighlightColor:“transparent”,transition:“border-color .15s”}}>
<div style={{display:“flex”,alignItems:“center”,gap:14,marginBottom:10}}>
<Pack3D pack={pack} size={70}/>
<div style={{flex:1}}>
<div style={{fontSize:14,fontWeight:700,color:”#ccc”,fontFamily:”‘DM Mono’,monospace”}}>{pack.name}</div>
<div style={{fontSize:7,color:pack.color,letterSpacing:2,fontWeight:700,marginTop:2,fontFamily:”‘DM Mono’,monospace”}}>{RL[pack.rarity]}</div>
<div style={{fontSize:9,color:”#3a3a3a”,marginTop:4,fontFamily:”‘DM Mono’,monospace”}}>{pack.desc}</div>
<div style={{fontSize:8,color:”#2a2a2a”,marginTop:3,fontFamily:”‘DM Mono’,monospace”}}>
{pack.pool.map((r,i)=>`${RL[r]} ${pack.weights[i]}%`).join(” / “)}
</div>
</div>
<div style={{fontSize:18,color:”#2a2a3a”}}>›</div>
</div>
<div style={{height:36,borderRadius:10,background:canAfford?`linear-gradient(135deg,${pack.color}22,${pack.color}11)`:“rgba(255,255,255,.03)”,border:`1px solid ${canAfford?pack.color+"44":"rgba(255,255,255,.05)"}`,display:“flex”,alignItems:“center”,justifyContent:“center”}}>
<span style={{fontFamily:”‘Bebas Neue’,sans-serif”,fontSize:16,letterSpacing:3,color:canAfford?pack.color:”#333”}}>{canAfford?`DETAILS & ÖFFNEN — ${pack.price} XP`:`ZU WENIG XP (${pack.price})`}</span>
</div>
</div>
);
})}
</div>
)}
{/* EQUIP TAB */}
{tab===“equip”&&(
<div>
<div style={{fontSize:8,color:”#1e1e2e”,letterSpacing:2,marginBottom:12,fontFamily:”‘DM Mono’,monospace”}}>JEDEN WÜRFEL EINZELN ANPASSEN</div>
<div style={{display:“flex”,gap:8,justifyContent:“center”,marginBottom:14}}>
{[0,1,2,3,4].map(i=>{
const s=SKINS.find(x=>x.id===(dieSlots[i]||“classic”))||SKINS[0];
const isActive=equipping===i;
return(
<div key={i} onClick={()=>setEquipping(isActive?null:i)} style={{display:“flex”,flexDirection:“column”,alignItems:“center”,gap:5,cursor:“pointer”,WebkitTapHighlightColor:“transparent”}}>
<div style={{padding:3,borderRadius:12,border:`2px solid ${isActive?"#f5e642":"transparent"}`,transition:“border .2s”}}>
<Die3D value={i+1} held={isActive} rolling={false} onClick={()=>{}} skin={s} size={50} rollId={0}/>
</div>
<div style={{fontSize:7,color:isActive?”#f5e642”:”#1e1e2e”,fontFamily:”‘DM Mono’,monospace”,fontWeight:isActive?700:400}}>W{i+1}</div>
</div>
);
})}
</div>
{equipping!==null&&(
<div style={{animation:“pop-in .15s ease”}}>
<div style={{fontSize:8,color:”#555”,letterSpacing:2,marginBottom:10,fontFamily:”‘DM Mono’,monospace”}}>SKIN FÜR WÜRFEL {equipping+1} WÄHLEN:</div>
<div style={{display:“grid”,gridTemplateColumns:“repeat(3,1fr)”,gap:8}}>
{owned.map(sid=>{
const s=SKINS.find(x=>x.id===sid)||SKINS[0];
const active=dieSlots[equipping]===sid;
return(
<div key={sid} onClick={()=>onEquipDie(equipping,sid)} style={{display:“flex”,flexDirection:“column”,alignItems:“center”,gap:5,cursor:“pointer”,padding:“10px 6px”,borderRadius:12,background:active?“rgba(245,230,66,.08)”:“rgba(255,255,255,.03)”,border:`1px solid ${active?"rgba(245,230,66,.3)":"rgba(255,255,255,.06)"}`,WebkitTapHighlightColor:“transparent”}}>
<MiniDie3D skin={s} size={40} value={2}/>
<div style={{fontSize:7,color:active?”#f5e642”:”#444”,fontFamily:”‘DM Mono’,monospace”,textAlign:“center”,lineHeight:1.3,maxWidth:60,overflow:“hidden”,textOverflow:“ellipsis”,whiteSpace:“nowrap”}}>{s.name}</div>
<div style={{fontSize:6,color:RC[s.rarity],fontFamily:”‘DM Mono’,monospace”,letterSpacing:1}}>{RL[s.rarity]}</div>
</div>
);
})}
</div>
</div>
)}
{equipping===null&&<div style={{fontSize:9,color:”#1e1e2e”,textAlign:“center”,marginTop:20,fontFamily:”‘DM Mono’,monospace”,letterSpacing:1}}>WÜRFEL OBEN ANTIPPEN UM SKIN ZU WÄHLEN</div>}
</div>
)}
</div>
</div>
);
}

// ─── PROFILE SCREEN ───────────────────────────────────────────────────────────
function ProfileScreen({profile,levelInfo}){
const lvl=levelInfo;
return(
<div style={{flex:1,overflowY:“auto”,padding:“12px 14px 0”}}>
{lvl&&(<div style={{background:`linear-gradient(135deg,${lvl.cur.color}12,${lvl.cur.color}05)`,border:`1px solid ${lvl.cur.color}25`,borderRadius:16,padding:“15px”,marginBottom:10,textAlign:“center”}}><div style={{fontSize:7,color:lvl.cur.color,letterSpacing:3,fontFamily:”‘DM Mono’,monospace”,marginBottom:3}}>LEVEL {lvl.cur.lvl}</div><div style={{fontFamily:”‘Bebas Neue’,sans-serif”,fontSize:32,color:lvl.cur.color,lineHeight:1,marginBottom:9}}>{lvl.cur.name}</div><div style={{height:6,background:“rgba(255,255,255,.07)”,borderRadius:3,overflow:“hidden”,marginBottom:5}}><div style={{height:“100%”,width:`${lvl.prog*100}%`,background:lvl.cur.color,borderRadius:3,transition:“width .6s ease”}}/></div><div style={{fontSize:8,color:”#333”,fontFamily:”‘DM Mono’,monospace”}}>{lvl.next?`${profile.xp-lvl.cur.xpNeeded}/${lvl.next.xpNeeded-lvl.cur.xpNeeded} XP bis ${lvl.next.name}`:“MAXIMALES LEVEL”}</div></div>)}
<div style={{background:“rgba(255,255,255,.03)”,border:“1px solid rgba(255,255,255,.06)”,borderRadius:16,padding:“13px”}}>
<div style={{fontSize:8,color:”#333”,letterSpacing:2,marginBottom:10,fontFamily:”‘DM Mono’,monospace”,fontWeight:700}}>STATISTIKEN</div>
{[[“🎮”,“Spiele”,profile?.gamesPlayed||0],[“🏆”,“Bestes Ergebnis”,profile?.bestScore||0],[“📊”,“Gesamtpunkte”,profile?.totalScore||0],[“🎯”,“Kniffels”,profile?.kniffelCount||0],[“🎁”,“Bonus”,profile?.bonusCount+“×”],[“✨”,“Makellos”,profile?.noZeroGames||0],[“📏”,“Große Straßen”,profile?.largeStraightCount||0],[“🏠”,“Full Houses”,profile?.fullHouseCount||0],[“📦”,“Packs geöffnet”,profile?.packsOpened||0],[“⭐”,“Gesamt-XP”,profile?.xp||0],[“🎨”,“Skins”,(profile?.ownedSkins||[]).length+”/”+SKINS.length],[“🏅”,“Trophäen”,(profile?.unlockedTrophies||[]).length+”/”+TROPHIES.length]].map(([ic,lbl,val])=>(
<div key={lbl} style={{display:“flex”,alignItems:“center”,justifyContent:“space-between”,padding:“8px 0”,borderBottom:“1px solid rgba(255,255,255,.03)”}}>
<div style={{display:“flex”,alignItems:“center”,gap:9}}><span style={{fontSize:14}}>{ic}</span><span style={{fontSize:11,color:”#333”,fontFamily:”‘DM Mono’,monospace”}}>{lbl}</span></div>
<span style={{fontSize:12,fontWeight:700,color:”#555”,fontFamily:”‘DM Mono’,monospace”}}>{val}</span>
</div>
))}
</div>
</div>
);
}

// ─── MAIN APP ─────────────────────────────────────────────────────────────────
function KniffelApp(){
const [dice,setDice]=useState([1,1,1,1,1]);
const [held,setHeld]=useState([false,false,false,false,false]);
const [rollsLeft,setRollsLeft]=useState(3);
const [scores,setScores]=useState({});
const [rolling,setRolling]=useState(false);
const [gameOver,setGameOver]=useState(false);
const [hoverCat,setHoverCat]=useState(null);
const [lastRolled,setLastRolled]=useState(false);
const [screen,setScreen]=useState(“game”);
const [profile,setProfile]=useState(null);
const [toasts,setToasts]=useState([]);
const [showToast,setShowToast]=useState(false);
const [gameResult,setGameResult]=useState(null);
const [openingPack,setOpeningPack]=useState(null);
const [rollCount,setRollCount]=useState(0);

useEffect(()=>{setProfile(loadP());},[]);

const totalUpper=CATEGORIES.filter(c=>c.upper).reduce((a,c)=>a+(scores[c.id]??0),0);
const bonus=totalUpper>=63?35:0;
const bonusProg=Math.min(totalUpper,63);
const totalScore=Object.values(scores).reduce((a,b)=>a+b,0)+bonus;
const filledCount=Object.keys(scores).length;
const levelInfo=profile?getLvl(profile.xp):null;
const dieSlots=profile?.dieSlots||{0:“classic”,1:“classic”,2:“classic”,3:“classic”,4:“classic”};

const roll=()=>{if(rollsLeft===0||rolling)return;setRolling(true);setLastRolled(true);setRollCount(c=>c+1);setTimeout(()=>{setDice(p=>p.map((d,i)=>held[i]?d:Math.ceil(Math.random()*6)));setRollsLeft(r=>r-1);setRolling(false);},450);};
const toggleHold=i=>{if(rollsLeft===3||rolling)return;setHeld(p=>p.map((h,j)=>j===i?!h:h));};

const scoreCategory=catId=>{
if(scores[catId]!==undefined||!lastRolled)return;
const pts=calcScore(catId,dice),ns={…scores,[catId]:pts};
setScores(ns);
if(Object.keys(ns).length===CATEGORIES.length){finalizeGame(ns);}
else{setDice([1,1,1,1,1]);setHeld([false,false,false,false,false]);setRollsLeft(3);setLastRolled(false);}
};

const finalizeGame=async(fs)=>{
const upper=CATEGORIES.filter(c=>c.upper).reduce((a,c)=>a+(fs[c.id]??0),0);
const gotBonus=upper>=63,total=Object.values(fs).reduce((a,b)=>a+b,0)+(gotBonus?35:0);
const kn=fs[“kniffel”]===50?1:0,nz=Object.values(fs).every(v=>v>0)?1:0;
const fh=fs[“fullHouse”]===25?1:0,ls=fs[“largeStraight”]===40?1:0,ch=fs[“chance”]||0;
const old=loadP();
const earnedXP=calcXP(total,gotBonus,kn,nz===1);
const ns={…old,xp:old.xp+earnedXP,gamesPlayed:old.gamesPlayed+1,bestScore:Math.max(old.bestScore,total),totalScore:old.totalScore+total,kniffelCount:old.kniffelCount+kn,bonusCount:old.bonusCount+(gotBonus?1:0),currentStreak:total>=200?old.currentStreak+1:0,highScoreStreak:Math.max(old.highScoreStreak,total>=200?old.currentStreak+1:0),noZeroGames:old.noZeroGames+nz,fullHouseCount:(old.fullHouseCount||0)+fh,largeStraightCount:old.largeStraightCount+ls,bestChance:Math.max(old.bestChance||0,ch),unlockedTrophies:[…old.unlockedTrophies],ownedSkins:old.ownedSkins||[“classic”],dieSlots:old.dieSlots||{0:“classic”,1:“classic”,2:“classic”,3:“classic”,4:“classic”},packsOpened:old.packsOpened||0};
const newT=[];TROPHIES.forEach(t=>{if(!ns.unlockedTrophies.includes(t.id)&&t.check(ns)){newT.push(t);ns.unlockedTrophies=[…ns.unlockedTrophies,t.id];}});
const oldLvl=getLvl(old.xp).cur.lvl,newLvl=getLvl(ns.xp).cur.lvl;
const lvlUps=[];for(let l=oldLvl+1;l<=newLvl;l++){const lv=LEVELS.find(x=>x.lvl===l);if(lv)lvlUps.push({type:“level”,icon:“⬆️”,title:`Level ${lv.lvl} — ${lv.name}`,desc:“Neues Level!”});}
saveP(ns);setProfile(ns);
setGameResult({total,earnedXP,gotBonus,kn,nz:nz===1,newT,prevBest:old.bestScore});setGameOver(true);
const all=[…newT.map(t=>({type:“trophy”,icon:t.icon,title:t.title,desc:t.desc})),…lvlUps];
if(all.length){setToasts(all);setShowToast(true);}
};

const handleBuy=async sk=>{
if(!profile||profile.xp<sk.price)return;
const old=loadP();if(old.ownedSkins.includes(sk.id))return;
const nOwned=[…old.ownedSkins,sk.id];
const ns={…old,xp:old.xp-sk.price,ownedSkins:nOwned};
TROPHIES.filter(t=>t.cat===“Shop”).forEach(t=>{if(!ns.unlockedTrophies.includes(t.id)&&t.check(ns))ns.unlockedTrophies=[…ns.unlockedTrophies,t.id];});
saveP(ns);setProfile(ns);
setToasts([{type:“purchase”,icon:“🎲”,title:`${sk.name} freigeschaltet!`,desc:`-${sk.price} XP`}]);setShowToast(true);
};

const handleEquipDie=async(dieIdx,skinId)=>{
const old=loadP();
const ns={…old,dieSlots:{…old.dieSlots,[dieIdx]:skinId}};
TROPHIES.filter(t=>t.id===“custom_set”).forEach(t=>{if(!ns.unlockedTrophies.includes(t.id)&&t.check(ns))ns.unlockedTrophies=[…ns.unlockedTrophies,t.id];});
saveP(ns);setProfile(ns);
};

const handleOpenPack=pack=>{ setOpeningPack(pack); };

const handlePackResult=async(result)=>{
setOpeningPack(null);
const old=loadP();
const pack=PACKS.find(p=>p.id===openingPack?.id)||openingPack;
const refund=result.duplicate?Math.round(pack.price*.3):0;
const ns={…old,xp:old.xp-pack.price+refund,packsOpened:(old.packsOpened||0)+1};
if(!result.duplicate){ns.ownedSkins=[…old.ownedSkins,result.skin.id];}
if(result.duplicate){ns.xp=old.xp-pack.price+refund;}
TROPHIES.filter(t=>t.cat===“Shop”).forEach(t=>{if(!ns.unlockedTrophies.includes(t.id)&&t.check(ns))ns.unlockedTrophies=[…ns.unlockedTrophies,t.id];});
saveP(ns);setProfile(ns);
const label=result.duplicate?`Duplikat! +${refund} XP Erstattung`:`${result.skin.name} erhalten!`;
setToasts([{type:“purchase”,icon:result.duplicate?“💫”:“🎲”,title:result.duplicate?“Duplikat”:result.skin.name,desc:label}]);setShowToast(true);
};

const resetGame=()=>{setDice([1,1,1,1,1]);setHeld([false,false,false,false,false]);setRollsLeft(3);setScores({});setGameOver(false);setLastRolled(false);setHoverCat(null);setGameResult(null);setScreen(“game”);setRollCount(0);};

const NAV=[{id:“game”,icon:“🎲”,label:“Spiel”},{id:“block”,icon:“📋”,label:“Block”},{id:“trophies”,icon:“🏆”,label:“Pokale”},{id:“shop”,icon:“🛒”,label:“Shop”},{id:“profile”,icon:“📊”,label:“Profil”}];
const headerSkin=SKINS.find(s=>s.id===(dieSlots[0]||“classic”))||SKINS[0];

return(
<div style={{position:“fixed”,inset:0,background:“linear-gradient(160deg,#080814 0%,#11112a 55%,#0e1626 100%)”,display:“flex”,flexDirection:“column”,fontFamily:”‘DM Mono’,monospace”,color:”#fff”,overflow:“hidden”}}>
<style>{`@import url('https://fonts.googleapis.com/css2?family=DM+Mono:wght@300;400;500&family=Bebas+Neue&display=swap'); *{box-sizing:border-box;-webkit-tap-highlight-color:transparent} ::-webkit-scrollbar{width:0} @keyframes pop-in{from{opacity:0;transform:scale(.93)}to{opacity:1;transform:scale(1)}} @keyframes slide-up{from{opacity:0;transform:translateY(18px)}to{opacity:1;transform:translateY(0)}} @keyframes reveal-in{from{opacity:0;transform:scale(.5) rotateY(90deg)}to{opacity:1;transform:scale(1) rotateY(0)}} @keyframes float{0%,100%{transform:translateY(0)}50%{transform:translateY(-8px)}} @keyframes shake{0%,100%{transform:translateX(0) rotate(0)}20%{transform:translateX(-8px) rotate(-4deg)}40%{transform:translateX(8px) rotate(4deg)}60%{transform:translateX(-5px) rotate(-2deg)}80%{transform:translateX(5px) rotate(2deg)}} @keyframes dieRoll{0%{transform:rotate(0deg) scale(1)}20%{transform:rotate(120deg) scale(.82) translateY(-4px)}50%{transform:rotate(540deg) scale(.78) translateY(-8px)}80%{transform:rotate(800deg) scale(.85) translateY(-3px)}100%{transform:rotate(720deg) scale(1)}}`}</style>

```
  {showToast&&toasts.length>0&&<Toast items={toasts} onDone={()=>setShowToast(false)}/>}
  {openingPack&&<PackOpenOverlay pack={openingPack} onResult={handlePackResult} ownedSkins={profile?.ownedSkins||["classic"]}/>}

  {/* TOP BAR */}
  <div style={{flexShrink:0,padding:"10px 14px 8px",background:"rgba(0,0,0,.4)",backdropFilter:"blur(14px)",borderBottom:"1px solid rgba(255,255,255,.04)",display:"flex",alignItems:"center",justifyContent:"space-between"}}>
    <div style={{fontFamily:"'Bebas Neue',sans-serif",fontSize:26,letterSpacing:5,background:"linear-gradient(90deg,#f5e642,#fff 50%,#f5e642)",WebkitBackgroundClip:"text",WebkitTextFillColor:"transparent",lineHeight:1}}>KNIFFEL</div>
    <div style={{display:"flex",alignItems:"center",gap:8}}>
      {levelInfo&&(<div style={{display:"flex",alignItems:"center",gap:6}}><div><div style={{fontSize:6,color:"#2a2a3a",letterSpacing:2,textAlign:"right",fontFamily:"'DM Mono',monospace"}}>LVL {levelInfo.cur.lvl}</div><div style={{fontSize:9,fontWeight:700,color:levelInfo.cur.color,fontFamily:"'Bebas Neue',sans-serif",letterSpacing:1,lineHeight:1}}>{levelInfo.cur.name}</div></div><div style={{width:44,height:3,background:"rgba(255,255,255,.07)",borderRadius:2,overflow:"hidden"}}><div style={{height:"100%",width:`${levelInfo.prog*100}%`,background:levelInfo.cur.color,borderRadius:2,transition:"width .5s ease"}}/></div></div>)}
      <MiniDie3D skin={headerSkin} size={26} value={2}/>
      <div style={{fontSize:9,fontWeight:700,color:"#6db8ff",fontFamily:"'DM Mono',monospace"}}>{profile?.xp||0}</div>
    </div>
  </div>

  {/* HINT */}
  <div style={{flexShrink:0,padding:"5px 14px 2px",display:"flex",justifyContent:"space-between"}}>
    <div style={{fontSize:7,color:"#151528",letterSpacing:3,fontFamily:"'DM Mono',monospace"}}>{screen==="game"&&`${filledCount}/${CATEGORIES.length} · ${gameOver?"BEENDET":rollsLeft===0?"EINTRAGEN":rollsLeft+" WÜRFE"}`}{screen==="block"&&"WERTUNGSBLOCK"}{screen==="trophies"&&`POKALE · ${profile?.unlockedTrophies?.length||0}/${TROPHIES.length}`}{screen==="shop"&&"SHOP"}{screen==="profile"&&"PROFIL"}</div>
    {screen==="game"&&<div style={{fontSize:9,color:"#f5e642",fontFamily:"'DM Mono',monospace",fontWeight:700}}>{totalScore} P</div>}
  </div>

  {/* CONTENT */}
  <div style={{flex:1,overflow:"hidden",display:"flex",flexDirection:"column"}}>
    {screen==="game"    &&<GameScreen    dice={dice} held={held} rollsLeft={rollsLeft} rolling={rolling} scores={scores} lastRolled={lastRolled} hoverCat={hoverCat} dieSlots={dieSlots} bonus={bonus} bonusProg={bonusProg} totalScore={totalScore} rollCount={rollCount} onRoll={roll} onToggleHold={toggleHold} onScoreCategory={scoreCategory} onHoverCat={setHoverCat}/>}
    {screen==="block"   &&<BlockScreen   scores={scores} dice={dice} lastRolled={lastRolled} hoverCat={hoverCat} onScoreCategory={scoreCategory} onHoverCat={setHoverCat}/>}
    {screen==="trophies"&&<TrophyScreen  profile={profile}/>}
    {screen==="shop"    &&<ShopScreen    profile={profile} onBuy={handleBuy} onEquipDie={handleEquipDie} onOpenPack={handleOpenPack}/>}
    {screen==="profile" &&<ProfileScreen profile={profile} levelInfo={levelInfo}/>}
  </div>

  {/* BOTTOM NAV */}
  <div style={{flexShrink:0,background:"rgba(5,5,14,.97)",backdropFilter:"blur(18px)",borderTop:"1px solid rgba(255,255,255,.04)",display:"flex",paddingBottom:"env(safe-area-inset-bottom,0)"}}>
    {NAV.map(n=>{const active=screen===n.id;return(<button key={n.id} onClick={()=>setScreen(n.id)} style={{flex:1,padding:"9px 4px 10px",border:"none",background:"transparent",cursor:"pointer",display:"flex",flexDirection:"column",alignItems:"center",gap:3,position:"relative",WebkitTapHighlightColor:"transparent"}}><div style={{fontSize:18,lineHeight:1,transition:"transform .2s",transform:active?"scale(1.2)":"scale(1)"}}>{n.icon}</div><div style={{fontSize:7,fontFamily:"'DM Mono',monospace",letterSpacing:1,fontWeight:active?700:400,color:active?"#f5e642":"#1a1a2a",transition:"color .2s"}}>{n.label}</div>{active&&<div style={{position:"absolute",bottom:0,left:"25%",right:"25%",height:2,background:"#f5e642",borderRadius:1}}/>}</button>);})}
  </div>

  {/* GAME OVER */}
  {gameOver&&gameResult&&(
    <div style={{position:"fixed",inset:0,background:"rgba(0,0,0,.94)",display:"flex",alignItems:"center",justifyContent:"center",zIndex:200,backdropFilter:"blur(14px)",padding:"16px",overflowY:"auto"}}>
      <div style={{textAlign:"center",animation:"slide-up .35s ease",maxWidth:340,width:"100%"}}>
        <div style={{fontFamily:"'Bebas Neue',sans-serif",fontSize:46,background:"linear-gradient(90deg,#f5e642,#fff 55%,#f5e642)",WebkitBackgroundClip:"text",WebkitTextFillColor:"transparent",lineHeight:1}}>SPIELENDE!</div>
        <div style={{fontFamily:"'Bebas Neue',sans-serif",fontSize:68,color:"#f5e642",lineHeight:1,margin:"4px 0"}}>{gameResult.total}</div>
        <div style={{fontSize:9,color:"#333",letterSpacing:3,marginBottom:10,fontFamily:"'DM Mono',monospace"}}>{gameResult.total>=300?"👑 LEGENDÄR":gameResult.total>=250?"🌟 SEHR GUT":gameResult.total>=200?"⭐ GUT":gameResult.total>=150?"👍 SOLIDE":"💪 ÜBEN"}</div>
        {gameResult.total>gameResult.prevBest&&gameResult.total>0&&<div style={{fontSize:10,color:"#4cde78",marginBottom:8,letterSpacing:1,fontFamily:"'DM Mono',monospace"}}>🎉 NEUES BESTES ERGEBNIS!</div>}
        <div style={{background:"rgba(109,184,255,.07)",border:"1px solid rgba(109,184,255,.13)",borderRadius:12,padding:"12px",marginBottom:10}}>
          <div style={{fontFamily:"'Bebas Neue',sans-serif",fontSize:28,color:"#6db8ff",marginBottom:5}}>+{gameResult.earnedXP} XP</div>
          <div style={{display:"flex",flexWrap:"wrap",gap:4,justifyContent:"center",marginBottom:levelInfo?7:0}}>
            {[[`+${Math.floor(gameResult.total/5)}`,"Basis"],...(gameResult.gotBonus?[["+20","Bonus"]]:[]),(gameResult.kn?[["+30","Kniffel"]]:[]),(gameResult.nz?[["+15","Makellos"]]:[]),...(gameResult.total>=300?[["+40","300+"]]:[])]
              .filter(x=>Array.isArray(x)&&x.length===2)
              .map(([v,l])=>(<div key={l} style={{background:"rgba(109,184,255,.08)",borderRadius:5,padding:"3px 7px",fontSize:8,color:"#6db8ff",fontFamily:"'DM Mono',monospace"}}><span style={{fontWeight:700}}>{v}</span> {l}</div>))}
          </div>
          {levelInfo&&<div style={{height:4,background:"rgba(255,255,255,.07)",borderRadius:2,overflow:"hidden"}}><div style={{height:"100%",width:`${levelInfo.prog*100}%`,background:levelInfo.cur.color,borderRadius:2,transition:"width .8s ease"}}/></div>}
        </div>
        {gameResult.newT.length>0&&(
          <div style={{background:"rgba(255,170,0,.06)",border:"1px solid rgba(255,170,0,.12)",borderRadius:12,padding:"10px 12px",marginBottom:10}}>
            <div style={{fontSize:7,color:"#ffaa00",letterSpacing:2,marginBottom:6,fontFamily:"'DM Mono',monospace"}}>NEUE TROPHÄEN</div>
            {gameResult.newT.map(t=>(<div key={t.id} style={{display:"flex",alignItems:"center",gap:9,marginBottom:4}}><div style={{fontSize:17}}>{t.icon}</div><div><div style={{fontSize:10,fontWeight:700,color:"#ffaa00",fontFamily:"'DM Mono',monospace"}}>{t.title}</div><div style={{fontSize:7,color:"#444",fontFamily:"'DM Mono',monospace"}}>{t.desc}</div></div></div>))}
          </div>
        )}
        <div style={{display:"flex",gap:8}}>
          <button onClick={resetGame} style={{flex:2,padding:"13px",borderRadius:13,border:"none",background:"linear-gradient(135deg,#f5e642,#e6c800)",color:"#1a1200",fontFamily:"'Bebas Neue',sans-serif",fontSize:20,letterSpacing:4,cursor:"pointer",boxShadow:"0 4px 20px rgba(245,230,66,.25)",WebkitTapHighlightColor:"transparent"}}>NOCHMAL</button>
          <button onClick={()=>{resetGame();setTimeout(()=>setScreen("shop"),50);}} style={{flex:1,padding:"13px",borderRadius:13,border:"1px solid rgba(76,222,120,.2)",background:"rgba(76,222,120,.05)",color:"#4cde78",fontFamily:"'Bebas Neue',sans-serif",fontSize:16,cursor:"pointer",WebkitTapHighlightColor:"transparent"}}>🛒</button>
        </div>
      </div>
    </div>
  )}
</div>
```

);
}

const root = ReactDOM.createRoot(document.getElementById(‘root’));
root.render(React.createElement(KniffelApp));
</script>

</body>
</html>
