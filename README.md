<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Roblox Game Tips</title>
<style>
:root{--bg:#f4f5fb;--card:#fff;--text:#1b1d2a;--muted:#5d6277;--accent:#4f46e5;--accent2:#e8e7ff;--border:#dcdeea;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0f1119;--card:#191c29;--text:#eceefa;--muted:#9aa0b8;--accent:#8b85ff;--accent2:#25284a;--border:#2a2e44;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0f1119;--card:#191c29;--text:#eceefa;--muted:#9aa0b8;--accent:#8b85ff;--accent2:#25284a;--border:#2a2e44;color-scheme:dark}
*{box-sizing:border-box}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
body{margin:0;background:var(--bg);color:var(--text);font-family:system-ui,-apple-system,"Segoe UI",Roboto,sans-serif;line-height:1.5}
header{padding:28px 18px 8px;max-width:820px;margin:0 auto}
h1{margin:0 0 4px;font-size:1.7rem}
header p{margin:0;color:var(--muted)}
main{max-width:820px;margin:0 auto;padding:12px 18px 40px}
input{width:100%;padding:12px 14px;border-radius:12px;border:1px solid var(--border);background:var(--card);color:var(--text);font-size:1rem;margin:10px 0}
.chips{display:flex;gap:8px;overflow-x:auto;padding:4px 0 10px}
.chip{flex:none;border:1px solid var(--border);background:var(--card);color:var(--text);padding:8px 14px;border-radius:999px;font-size:.92rem;cursor:pointer}
.chip.on{background:var(--accent);color:#fff;border-color:var(--accent)}
.game{background:var(--card);border:1px solid var(--border);border-radius:16px;padding:16px;margin:14px 0}
.game h2{margin:0;font-size:1.25rem}
.game .sub{color:var(--muted);font-size:.9rem;margin:2px 0 10px}
.tip{padding:10px 0;border-top:1px solid var(--border)}
.tip:first-of-type{border-top:0}
.tag{display:inline-block;background:var(--accent2);color:var(--accent);font-size:.72rem;font-weight:600;padding:2px 8px;border-radius:999px;margin-right:6px;text-transform:uppercase;letter-spacing:.03em}
.tip b{font-weight:600}
.empty{color:var(--muted);text-align:center;padding:30px 0}
footer{color:var(--muted);font-size:.8rem;text-align:center;padding:0 18px 30px}
</style>
</head>
<body>
<header>
<h1>🎮 Roblox Game Tips</h1>
<p>Quick, practical tips for popular Roblox games.</p>
</header>
<main>
<input id="q" type="search" placeholder="Search tips (e.g. beds, rods, aim)…" aria-label="Search tips">
<div class="chips" id="chips"></div>
<div id="list"></div>
</main>
<footer>Roblox games update often, so details like items and prices may change. Not affiliated with Roblox.</footer>
<script>
var GAMES=[
{id:"bedwars",name:"Bedwars",emoji:"🛏️",sub:"Protect your bed, destroy theirs.",tips:[
["Defense","Cover your bed on every side with blocks right away. Layer stronger blocks on the outside as you earn resources."],
["Economy","Spend iron on upgrades and gear early. Diamonds and emeralds from the generators give the biggest power spikes, so contest them as a team."],
["Offense","Bring extra blocks to bridge safely, and avoid bridging in a straight line while enemies can hit you."],
["Teamwork","Split roles: one player defends, others collect resources and attack. Ping or call out enemy positions."],
["Survival","Don’t rush the middle with starter gear. Fight with an upgraded weapon and armor, and retreat to heal when low."],
["Endgame","Once your bed is gone you can’t respawn, so play safe and trade carefully when fighting for the win."]]},
{id:"forge",name:"The Forge",emoji:"⚒️",sub:"Mine, craft and upgrade your gear.",tips:[
["Progress","Upgrade your pickaxe early so you mine faster and can reach better ores."],
["Efficiency","Fill your inventory before heading back to sell or craft, so each trip earns more."],
["Crafting","Save rarer ores for better items rather than spending everything on the first thing you can make."],
["Exploring","Move to deeper or tougher areas once your gear can handle them. Don’t stay in low-value zones too long."],
["Safety","Bring enough health or defenses before fighting mobs, and retreat if a fight is going badly."]]},
{id:"rivals",name:"Rivals",emoji:"🎯",sub:"Fast-paced first-person duels.",tips:[
["Setup","Tune your sensitivity and crosshair in settings until aiming feels natural, then stick with it."],
["Aim","Keep your crosshair at head height as you move. Track targets smoothly instead of snapping around."],
["Movement","Strafe unpredictably and avoid running in straight lines. Use cover and break line of sight to reset fights."],
["Mindset","Learn your weapons’ range and fire rate, and switch to the best one for the distance."],
["Practice","Review your losses: did you peek badly, miss shots, or waste ammo? Fix one thing at a time."]]},
{id:"fisch",name:"Fisch",emoji:"🎣",sub:"Catch rare fish and upgrade your rod.",tips:[
["Gear","Upgrade your rod regularly. Better rods help you catch rarer fish and make the minigame easier."],
["Bait","Use bait that suits the fish you’re hunting, especially when going for rare catches."],
["Timing","Some fish only show up at certain times, weather or locations. Check conditions before you commit to a spot."],
["Selling","Sell your catches regularly, but hold your most valuable fish until you know what they’re worth."],
["Exploring","Visit new islands as you unlock access. Each area has its own fish to find."]]},
{id:"bloxfruits",name:"Blox Fruits",emoji:"🍎",sub:"Level up, fight bosses, find fruits.",tips:[
["Leveling","Do quests from the NPC for your level. They give steady XP and are safer than random grinding."],
["Build","Pick one main stat focus early, such as melee, sword or fruit, so your damage grows quickly."],
["Fruits","Save or trade strong fruits instead of dropping them, and eat the one that fits your build."],
["Teamwork","Join friends for bosses and raids. Groups clear them much faster than solo players."]]},
{id:"garden",name:"Grow a Garden",emoji:"🌱",sub:"Plant, harvest and expand.",tips:[
["Routine","Check on your garden often and harvest as soon as plants are ready so you keep compounding profit."],
["Investing","Spend early profits on better seeds and more space before buying cosmetic items."],
["Timing","Watch the shop restocks, since rare seeds can appear for limited time."],
["Trading","Compare offers before you trade, and don’t rush rare items into bad deals."]]}
];
var active="all",chips=document.getElementById("chips"),list=document.getElementById("list"),q=document.getElementById("q");
function mkChip(id,label){var b=document.createElement("button");b.className="chip"+(active===id?" on":"");b.textContent=label;b.onclick=function(){active=id;draw()};chips.appendChild(b)}
function draw(){
chips.innerHTML="";mkChip("all","All");
GAMES.forEach(function(g){mkChip(g.id,g.emoji+" "+g.name)});
var term=q.value.trim().toLowerCase(),html="",n=0;
GAMES.forEach(function(g){
if(active!=="all"&&active!==g.id)return;
var tips=g.tips.filter(function(t){return !term||(t[0]+" "+t[1]+" "+g.name).toLowerCase().indexOf(term)>-1});
if(!tips.length)return;n++;
html+='<section class="game"><h2>'+g.emoji+" "+g.name+'</h2><div class="sub">'+g.sub+"</div>";
tips.forEach(function(t){html+='<div class="tip"><span class="tag">'+t[0]+"</span>"+t[1]+"</div>"});
html+="</section>"});
list.innerHTML=n?html:'<div class="empty">No tips found. Try another search.</div>'}
q.addEventListener("input",draw);draw();
</script>
</body>
</html>
