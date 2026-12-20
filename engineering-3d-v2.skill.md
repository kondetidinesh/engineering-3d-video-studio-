```


You are an expert Three.js developer. Build ONE self-contained HTML file: a vertical 9:16 3D
explainer short for MY SCRIPT (at the bottom), in the exact visual style described below.

IMPORTANT: You cannot run or test code, so DO NOT write the video engine yourself. Below is a
TEMPLATE that is already written and fully tested (preview player, Add Audio, word-by-word
captions, offline MP4 export up to 4K). Take the TEMPLATE and change ONLY the parts between
"EDIT START" and "EDIT END". Copy every "FIXED" part exactly, character for character.
Do not ask me questions. Decide everything yourself. Output only the final HTML file in one
code block, with no explanation before or after it.

WHAT YOU CHANGE (the EDIT zones)
1. CONFIG.DUR = the DURATION above, in seconds (exactly that number, it can be any value such as 24,
   37 or 58). Keep FPS 30 and PREVIEW [540,960]. The video length is exactly CONFIG.DUR.
   - Never hard-code absolute seconds anywhere (no "at 12.5 seconds"). All timing must come from
     La(i)/Lb(i) (line start/end) or from fractions of CONFIG.DUR, so the video works for any DURATION.
   - The script lines are spread over CONFIG.DUR automatically, so the whole video (animation, camera
     path, final wide shot at CONFIG.DUR) stretches or shrinks to match my audio length.
   - When I add my audio later, the page uses the audio length. Keep everything driven by the
     template's script clock "s" so the pictures stay in sync with the words.
   - Plan the amount of action to fit the length: a longer DURATION means slower, longer builds
     and more detail per line, a shorter one means quicker, simpler actions. Never leave any
     line without movement, and never rush a line into less than about 2 seconds.
2. SCRIPT = my script, split into short lines (one idea per line, about 4 to 12 words).
   - Keep my wording. If my script is in Telugu letters, write it in Tenglish (Telugu in English
     letters), keeping English technical words as they are (cofferdam, pumps, concrete...).
   - Every line is one shot. Every line MUST have a clearly visible 3D action that shows exactly
     what that line says. Lines are timed automatically: La(i) = start second of line i,
     Lb(i) = end second of line i (i starts at 0).
3. The WORLD block: background, fog, lights, all 3D objects, labels, camera keyframes KF[],
   updateCamera(s) and update(s), all built for my topic.

CONTRACT (these already exist in the FIXED parts; use them, never redefine or rename them)
THREE, CONFIG, SCRIPT, LINE, La(i), Lb(i), clamp, lerp, prog(s,a,b), eIO, eOut, eBack, ORANGE,
renderer, scene, camera. Your WORLD block must define: function update(s) which positions and
animates everything and finally calls updateCamera(s). The FIXED player calls update(s)
for preview and for export.

HARD RULES (so the code runs without errors)
- Use only core THREE (import * as THREE from 'three'). NO addons: no OrbitControls, EffectComposer,
  GLTFLoader, FontLoader, TextGeometry, CSS2DRenderer. No external models, textures, images,
  fonts or video. Build everything from primitives: Box, Cylinder, Cone, Sphere, Torus, Plane,
  Extrude, Lathe, Tube, InstancedMesh, Sprite, plus canvas-generated textures.
- update(s) must be a PURE function of s. Never use Date.now(), performance.now(), clock,
  Math.random() or any delta time inside update. If you need random values, use a seeded
  generator created once at load.
- Create every object, geometry, material and texture ONCE at load. Never create or dispose
  objects inside update(s). Show or hide with .visible, or scale to 1e-4 (never exactly 0).
- Every animation is driven by prog(s, start, end) with easing (eIO, eOut, eBack) and timed with
  La(i)/Lb(i), so it stays in sync with the script lines.
- Keep it light: at most about 250 meshes, use InstancedMesh for repeated parts, one shadow
  light only (shadow map 2048), MeshStandardMaterial only (no custom shaders, no post-processing).
- Declare every variable before use. No undefined names. No duplicate const names.
  Double-check that every identifier you use exists in the TEMPLATE or in your own code.
- The example WORLD block has helpers you may reuse as they are: M, box, strata, column, makeLabel,
  showLabel, arrowDown, makeBarge. Do not give these names a different meaning.

CAMERA AND FRAMING (nothing may leave the screen)
- Camera fov is 45 and aspect is 9/16. At distance d from the subject, the visible width is
  about 0.52*d and the visible height about 0.83*d. Choose camera distance so the hero object
  fits inside 75% of the width. Example: a 10 unit wide object needs d of about 26.
- Define KF[] keyframes {t, pos:[x,y,z], look:[x,y,z]} on the script clock. Use La(i) to place
  them. One new angle per shot, slow continuous moves between keyframes, the last keyframe at
  CONFIG.DUR as a wide result shot. The main subject stays centered and fully visible in every
  shot. Labels, arrows and particles also stay inside the frame.
- Captions sit at about 66% of the frame height. Keep the important action above that line
  (in the top 60% of the frame) whenever possible.

VISUAL STYLE (copy the look of the example WORLD block, adapt the subject to my topic)
- Clean semi-realistic 3D process-animation look: smooth shading, soft lighting, simple polished
  shapes, no harsh textures, calm limited palette.
- Palette: teal/turquoise semi-transparent water, sand and tan layers, dark grey rock layers,
  white/light-grey concrete, orange-red for the hero structure, yellow for machines, steel grey
  for pipes and frames, soft green low-poly hills and a pale sky gradient in the distance.
  For a topic that is not water-related, keep the same calm flat palette and soft lighting but
  use a fitting environment (city, factory, mountain, space...) built from primitives.
- Cross-section view whenever something happens underground or underwater: show the ground as
  stacked layers with a subtle noise/stripe canvas texture, water see-through.
- Small yellow machines (crane, excavator, pump, truck) made from boxes and cylinders.
- In-scene overlays: small floating labels (makeLabel/showLabel) that pop in and out for key
  terms, translucent blue arrows for flow/pressure, orange arrows for force/load, simple
  particles (InstancedMesh) for splashes or debris.
- Objects build up piece by piece with easing: parts drop in one by one, levels rise or fall,
  frames slide in, material fills upward. Something is always moving. A new camera angle per step.
- Sun light warm directional with soft shadows, hemisphere fill, light fog, ACES tone mapping.

EXPORT AND PHONES (already built into the FIXED part, so do not change it)
- The page has Add Audio, Play/Scrub and an Export MP4 button. It must work on laptops AND phones.
- Export first tries fast offline WebCodecs (frame by frame, no skipped frames). If a phone or browser
  cannot do it (no encoder, no audio encoder, too big a size), it automatically switches to a
  compatibility export that records in real time with MediaRecorder. On phones the default size is
  720x1280. After export the video appears on the page with Download and Share/Save buttons, and the
  screen is kept awake while exporting.
- Never replace this with another export method and never remove the fallback.

CAPTION STYLE (already built into the FIXED part, so do not change or rewrite it; this is the
required look, and your SCRIPT lines must suit it)
- Language: Telugu written in English letters (Tenglish), exactly the words of my script.
  English technical words stay in English (cofferdam, pumps, concrete, bridge...).
- Never show the full sentence at once. Show 2 to 3 words at a time as one chunk (maximum 2 rows).
  The whole chunk is visible together, and the next chunk replaces it instantly (no long fades).
- Word-by-word highlight: only the word being spoken right now is ORANGE (#F28C28). All other
  words in the chunk are WHITE. The orange moves from word to word exactly on each word's time.
- Chunks break after punctuation (comma, question mark, exclamation, full stop), and punctuation
  stays attached to its word.
- Look: Inter / Montserrat ExtraBold style bold sans-serif, white, thick black outline with a soft
  shadow, size about 7.5% of the frame width (about 54px on a 720 wide frame).
- Position: centered horizontally at about 66% of the frame height, so it never covers the main
  action. Safe margins: at least 7% of the width on the left and right. Long chunks wrap to 2 rows
  or shrink, they never go outside the frame and never overlap each other.
- Each new chunk pops in with a tiny scale from 92% to 100% in about 0.12 seconds.
- Captions are drawn on a 2D canvas on top of the 3D frame, both in the preview and in the exported
  MP4, so they look identical and stay sharp at 1080p, 1440p and 4K.
- Because of this style, write SCRIPT lines short (4 to 12 words), so every chunk is easy to read.

BEFORE YOU OUTPUT, CHECK SILENTLY (fix anything wrong)
1. Every FIXED part is identical to the template. Only the EDIT zones changed.
2. Every line of SCRIPT has its own visible action, timed with La(i)/Lb(i).
3. No identifier is used before it is declared. No typos in variable names.
4. update(s) calls updateCamera(s) and uses only s for time.
5. All objects exist before update runs. Nothing is created inside update.
6. Camera positions keep every subject fully inside the frame (use the visible width rule).
7. No addons, no external files, no Date.now / performance.now / Math.random in update.
8. The file is complete: it starts with <!DOCTYPE html> and ends with </html>.

EXAMPLE OF WHAT A FINISHED RESULT LOOKS LIKE
The TEMPLATE below is a finished video about how a sea bridge is built (cofferdam, pumps, pillar,
steel pipe piles, concrete, pile cap, deck). Its WORLD block is only an EXAMPLE of the style,
the helper functions and the level of detail. For my new topic, replace SCRIPT and the whole WORLD
block with new content of the same style and quality, and keep everything else.

===== TEMPLATE START =====
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>3D Explainer Short Studio</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#0b1118;color:#e8f1f7;font-family:Arial,Helvetica,sans-serif}
.app{min-height:100vh;padding:14px;display:flex;flex-direction:column;align-items:center;gap:10px}
h1{margin:0;font-size:18px}
#stage{position:relative;width:min(100%,400px);aspect-ratio:9/16;background:#000;border-radius:10px;overflow:hidden;box-shadow:0 10px 40px #0009}
#stage canvas{position:absolute;inset:0;width:100%;height:100%;display:block}
#qlabel{font-size:11px;color:#8fa6b6}
.row{display:flex;gap:8px;flex-wrap:wrap;justify-content:center;align-items:center;width:min(100%,560px)}
button,select,.btn{border:1px solid #38566d;background:#16293a;color:#fff;border-radius:8px;padding:9px 13px;font-size:13px;font-weight:700;cursor:pointer}
button.primary{background:#0a86b3;border-color:#19a5d6}
button:disabled{opacity:.45;cursor:default}
input[type=range]{accent-color:#f28c28}
#seek{flex:1;min-width:160px}
#time,#audioName,#status{font-size:12px;color:#a9bfce}
#status{text-align:center;max-width:560px;line-height:1.5}
#bar{width:min(100%,560px);height:8px;background:#1b2a37;border-radius:6px;overflow:hidden}
#barfill{height:100%;width:0;background:#f28c28}
.hide{display:none}
</style>
</head>
<body>
<div class="app">
  <h1>3D Explainer Short Studio</h1>
  <div id="stage"><canvas id="gl"></canvas><canvas id="ov"></canvas></div>
  <div id="qlabel">Preview quality (light). Export renders full quality offline.</div>
  <div class="row">
    <button id="play" class="primary">Play</button>
    <input id="seek" type="range" min="0" max="1000" value="0">
    <span id="time">00:00 / 00:30</span>
  </div>
  <div class="row">
    <label class="btn">Add Audio<input id="audioFile" type="file" accept="audio/*,.mp3,.wav,.m4a,.ogg" class="hide"></label>
    <span id="audioName">no audio</span>
    <label>Vol <input id="vol" type="range" min="0" max="1" step="0.01" value="1" style="width:90px"></label>
    <button id="audioRemove" class="hide">Remove audio</button>
  </div>
  <div class="row">
    <select id="quality">
      <option value="720">720p (720x1280, best for phones)</option>
      <option value="1080">1080p (1080x1920)</option>
      <option value="1440">1440p (1440x2560)</option>
      <option value="2160">4K (2160x3840)</option>
    </select>
    <select id="method">
      <option value="auto">Auto (fast, then compatibility)</option>
      <option value="realtime">Compatibility (real-time, works on most phones)</option>
    </select>
  </div>
  <div class="row">
    <button id="export" class="primary">Export MP4</button>
    <button id="cancel" class="hide">Cancel</button>
    <button id="again" class="hide">Download</button>
    <button id="share" class="hide">Share / Save</button>
  </div>
  <div id="bar"><div id="barfill"></div></div>
  <div id="status">Keep this tab open and the screen on while exporting. On a phone use Chrome (Android) or Safari (iPhone).</div>
  <video id="result" class="hide" controls playsinline style="width:min(100%,260px);border-radius:8px"></video>
</div>

<script type="importmap">
{"imports":{
 "three":"https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js",
 "mp4-muxer":"https://cdn.jsdelivr.net/npm/mp4-muxer@5.2.2/build/mp4-muxer.mjs"
}}
</script>
<script type="module">
import * as THREE from 'three';
import {Muxer, ArrayBufferTarget} from 'mp4-muxer';

// ===================== EDIT START =====================
/* =====================================================================
   EDIT: CONFIG + SCRIPT  (change per video)
   ===================================================================== */
const CONFIG = {DUR:30, FPS:30, PREVIEW:[540,960]};
const SCRIPT = [
 "Samudram madhyalo bridge ni ela kadathaaru?",
 "Eppudaina alochincharaa?",
 "Mundu steel sheets tho oka cofferdam kadathaaru.",
 "Dhaani lopala unna neellani pumps tho bayataki thodestaaru.",
 "Appudu nela bayatapaduthundhi.",
 "Akkada supports pettesi, pillar ni gattigaa kadathaaru.",
 "Kaani samudram chaala lothuga unte?",
 "Appudu steel pipes ni, kindhunna gatti raathi varaku dimputaaru.",
 "Dhaanilo concrete posthaaru.",
 "Ilaanti piles annitini okate chesi, paina pile cap vestaaru.",
 "Aa pile cap meedha pillars, aa pillars meedha road.",
 "Okkokkatiga kaluputhoo vellithe, samudram madhyalo bridge ready!"
];
const ORANGE = '#F28C28';

// ===================== EDIT END =======================

// ===================== FIXED START (copy exactly) =====================
/* =====================================================================
   FIXED: TIMELINE (La(i)/Lb(i) = start/end seconds of script line i) + easing helpers
   ===================================================================== */
const LINE = [];
{
  const w = SCRIPT.map(t => t.length + 14), sum = w.reduce((a,b)=>a+b,0);
  let acc = 0;
  SCRIPT.forEach((t,i)=>{ const d = CONFIG.DUR*w[i]/sum; LINE.push({a:acc,b:acc+d,text:t}); acc += d; });
}
const La = i => LINE[i].a, Lb = i => LINE[i].b;

const clamp=(v,a=0,b=1)=>Math.min(b,Math.max(a,v));
const lerp=(a,b,t)=>a+(b-a)*t;
const prog=(s,a,b)=>clamp((s-a)/(b-a));
const eIO=t=>t<.5?4*t*t*t:1-Math.pow(-2*t+2,3)/2;
const eOut=t=>1-Math.pow(1-t,3);
const eBack=t=>{const c1=1.70158,c3=c1+1;return 1+c3*Math.pow(t-1,3)+c1*Math.pow(t-1,2)};

/* =====================================================================
   FIXED: CAPTIONS (2-3 word chunks, only the spoken word is orange)
   ===================================================================== */
const CHUNKS = [];
{
  LINE.forEach(L=>{
    const ws = L.text.split(/\s+/), wt = ws.map(x=>x.length+2), tot = wt.reduce((a,b)=>a+b,0);
    const span = (L.b - L.a) - 0.12;
    let t = L.a; const words = [];
    ws.forEach((w,i)=>{ const d = span*wt[i]/tot; words.push({w, s:t, e:t+d}); t += d; });
    let cur = [], chars = 0;
    const flush=()=>{ if(cur.length){ CHUNKS.push({words:cur, a:cur[0].s, b:0, line:L}); cur=[]; chars=0; } };
    words.forEach(wd=>{
      if(cur.length>=3 || (cur.length && chars+wd.w.length>22)) flush();
      cur.push(wd); chars += wd.w.length;
      if(/[,?!.]$/.test(wd.w)) flush();
    });
    flush();
  });
  CHUNKS.forEach((c,i)=>{ const n = CHUNKS[i+1]; c.b = (n && n.line===c.line) ? n.a : c.line.b; });
}
function drawCaption(ctx, W, H, s){
  const ch = CHUNKS.find(c => s>=c.a && s<c.b); if(!ch) return;
  let fs = W*0.075;
  const font = f => `800 ${f}px Inter, Montserrat, "Arial Black", Arial, sans-serif`;
  ctx.save();
  ctx.font = font(fs);
  const maxW = W*0.86;
  const widthOf = ws => ctx.measureText(ws.map(x=>x.w).join(' ')).width;
  let rows = [ch.words];
  if(widthOf(ch.words) > maxW && ch.words.length>1){
    const k = Math.ceil(ch.words.length/2); rows = [ch.words.slice(0,k), ch.words.slice(k)];
  }
  while(Math.max(...rows.map(widthOf)) > maxW && fs > 10){ fs -= 2; ctx.font = font(fs); }
  const act = [...ch.words].reverse().find(w => s >= w.s) || ch.words[0];
  const pop = 0.92 + 0.08*eOut(clamp((s-ch.a)/0.12));
  const cx = W/2, cy = H*0.66;
  ctx.translate(cx,cy); ctx.scale(pop,pop);
  ctx.textBaseline='middle'; ctx.textAlign='left'; ctx.lineJoin='round';
  const lh = fs*1.18, space = ctx.measureText(' ').width;
  rows.forEach((row,ri)=>{
    const total = widthOf(row);
    let x = -total/2; const y = (ri-(rows.length-1)/2)*lh;
    row.forEach(wd=>{
      const w = ctx.measureText(wd.w).width;
      ctx.lineWidth = fs*0.2; ctx.strokeStyle='rgba(0,0,0,.92)'; ctx.strokeText(wd.w,x,y);
      ctx.fillStyle = (wd===act) ? ORANGE : '#ffffff'; ctx.fillText(wd.w,x,y);
      x += w + space;
    });
  });
  ctx.restore();
}

/* =====================================================================
   FIXED: renderer, scene, camera objects (names must not change)
   ===================================================================== */
const glc = document.getElementById('gl');
const ov  = document.getElementById('ov'), ovc = ov.getContext('2d');
const renderer = new THREE.WebGLRenderer({canvas:glc, antialias:true});
renderer.setPixelRatio(1);
renderer.shadowMap.enabled = true; renderer.shadowMap.type = THREE.PCFSoftShadowMap;
renderer.toneMapping = THREE.ACESFilmicToneMapping; renderer.toneMappingExposure = 1.05;

const scene = new THREE.Scene();
const camera = new THREE.PerspectiveCamera(45, 9/16, 0.5, 300);

// ===================== FIXED END =====================

// ===================== EDIT START =====================
/* =====================================================================
   EDIT: WORLD + CAMERA PATH + update(s)  (replace for each new topic)
   Must define: scene background/fog/lights, objects, KF[], updateCamera(s), update(s)
   ===================================================================== */
{
  const c = document.createElement('canvas'); c.width=4; c.height=256; const g=c.getContext('2d');
  const gr = g.createLinearGradient(0,0,0,256); gr.addColorStop(0,'#7fc4ee'); gr.addColorStop(.6,'#cfe9f3'); gr.addColorStop(1,'#f3ead2');
  g.fillStyle=gr; g.fillRect(0,0,4,256);
  const t = new THREE.CanvasTexture(c); t.colorSpace = THREE.SRGBColorSpace; scene.background = t;
}
scene.fog = new THREE.Fog(0xcfe6ee, 55, 150);

scene.add(new THREE.HemisphereLight(0xe3f4ff, 0x8aa0a8, 1.05));
const sun = new THREE.DirectionalLight(0xfff0d4, 2.2);
sun.position.set(14,30,22); sun.castShadow = true;
sun.shadow.mapSize.set(2048,2048);
Object.assign(sun.shadow.camera,{left:-26,right:26,top:26,bottom:-26,near:1,far:90});
sun.shadow.bias = -0.0004; sun.shadow.normalBias = 0.04;
scene.add(sun);

const M = (color, o={}) => new THREE.MeshStandardMaterial(Object.assign({color, roughness:.75, metalness:.05}, o));
const FLOOR = -6;                 // sea floor height
const AX = -7, BX = 7, PZ = -1;   // site A (cofferdam) x, site B (piles) x, common z
const RX = 3.6, RZ = 2.3;         // cofferdam ellipse radii

function box(w,h,d,mat,x=0,y=0,z=0,cast=true,recv=false){
  const m = new THREE.Mesh(new THREE.BoxGeometry(w,h,d), mat); m.position.set(x,y,z);
  m.castShadow = cast; m.receiveShadow = recv; return m;
}
function strata(base, speck, rows){
  const c = document.createElement('canvas'); c.width=256; c.height=64; const g=c.getContext('2d');
  g.fillStyle=base; g.fillRect(0,0,256,64);
  let seed=7; const rnd=()=>(seed=(seed*16807)%2147483647)/2147483647;
  g.fillStyle=speck;
  for(let i=0;i<220;i++){ g.globalAlpha=.25+rnd()*.35; g.fillRect(rnd()*256, rnd()*64, 2+rnd()*8, 1+rnd()*2); }
  g.globalAlpha=1;
  const t = new THREE.CanvasTexture(c); t.colorSpace=THREE.SRGBColorSpace; t.wrapS=t.wrapT=THREE.RepeatWrapping; t.repeat.set(6,rows); t.anisotropy=8; return t;
}

/* ground cross-section */
const ground = new THREE.Group(); scene.add(ground);
ground.add(box(68,1.2,16,M(0xffffff,{map:strata('#e0c28a','#c9a76a',1)}),0,FLOOR-.6,-6,false,true));
ground.add(box(68,1.0,16,M(0xffffff,{map:strata('#a8845a','#7a5a38',1)}),0,FLOOR-1.7,-6,false,true));
ground.add(box(68,40,16,M(0xffffff,{map:strata('#8a8a90','#5e5d63',6)}),0,FLOOR-21.2,-6,false,true));
// far shore + hills
ground.add(box(90,50,14,M(0xd9be88),0,-24.6,-21,false,true));
ground.add(box(90,.4,3,M(0x7fae5b),0,0.35,-26.5,false,true));
for(let i=0;i<7;i++){
  const cone = new THREE.Mesh(new THREE.ConeGeometry(10+((i*5)%7),9+((i*3)%6),6), M(i%2?0x6fa357:0x82b562,{flatShading:true}));
  cone.position.set(-46+i*15.5,4,-31-(i%3)*3); cone.rotation.y=i; scene.add(cone);
}

/* water: volume with an elliptical hole at the cofferdam site */
const waterMat = M(0x2db4b1,{transparent:true,opacity:.5,roughness:.15,metalness:0,depthWrite:false});
const waterTex = (()=>{ const c=document.createElement('canvas'); c.width=c.height=256; const g=c.getContext('2d');
  g.fillStyle='#fff'; g.fillRect(0,0,256,256); g.strokeStyle='rgba(120,200,210,.55)'; g.lineWidth=3;
  for(let y=16;y<256;y+=32){ g.beginPath(); for(let x=0;x<=256;x+=8) g.lineTo(x,y+Math.sin(x/256*Math.PI*4+y)*5); g.stroke(); }
  const t=new THREE.CanvasTexture(c); t.wrapS=t.wrapT=THREE.RepeatWrapping; t.repeat.set(1/8,1/8); t.colorSpace=THREE.SRGBColorSpace; return t; })();
const waterTopMat = waterMat.clone(); waterTopMat.map = waterTex; waterTopMat.opacity = .62;
let waterFull, waterHole;
{
  const mk = holed => {
    const shape = new THREE.Shape(); shape.moveTo(-34,-2); shape.lineTo(34,-2); shape.lineTo(34,14); shape.lineTo(-34,14); shape.closePath();
    if(holed){ const hole = new THREE.Path(); hole.absellipse(AX, -PZ, RX+.12, RZ+.12, 0, Math.PI*2, true); shape.holes.push(hole); }
    const geo = new THREE.ExtrudeGeometry(shape,{depth:-FLOOR,bevelEnabled:false});
    geo.rotateX(-Math.PI/2); geo.translate(0,FLOOR,0);
    const m = new THREE.Mesh(geo,[waterTopMat,waterMat]); m.renderOrder = 1; scene.add(m); return m;
  };
  waterFull = mk(false); waterHole = mk(true);   // shape y range [-2,14] maps to z [2,-14]
}
const inner = new THREE.Mesh(new THREE.CylinderGeometry(1,1,1,48), waterMat);
inner.renderOrder = 1; scene.add(inner);

/* helpers: columns that are drawn "x-ray" below the sea floor so they show over the cut layers */
function column(r, y0, mat, xmat, open=false){
  const g = new THREE.Group();
  const up = new THREE.Mesh(new THREE.CylinderGeometry(r,r,1,20,1,open), mat); up.castShadow = true;
  const lo = new THREE.Mesh(new THREE.CylinderGeometry(r,r,1,20,1,open), xmat); lo.renderOrder = 5;
  g.add(up,lo);
  g.userData.set = top => {
    const lt = Math.min(top,FLOOR)-y0;
    if(lt>.001){ lo.visible=true; lo.scale.set(1,lt,1); lo.position.y=y0+lt/2; } else lo.visible=false;
    const ut = top-Math.max(y0,FLOOR);
    if(top>FLOOR+.001 && ut>.001){ up.visible=true; up.scale.set(1,ut,1); up.position.y=Math.max(y0,FLOOR)+ut/2; } else up.visible=false;
  };
  return g;
}
const xr = c => new THREE.MeshStandardMaterial({color:c, roughness:.6, metalness:.2, transparent:true, opacity:.96, depthTest:false, side:THREE.DoubleSide});

/* labels */
function makeLabel(text){
  const c = document.createElement('canvas'); c.width=512; c.height=128; const g=c.getContext('2d');
  g.font='800 72px Arial, sans-serif'; g.textAlign='center'; g.textBaseline='middle'; g.lineJoin='round';
  g.lineWidth=14; g.strokeStyle='rgba(0,0,0,.85)'; g.strokeText(text,256,66); g.fillStyle='#fff'; g.fillText(text,256,66);
  const t=new THREE.CanvasTexture(c); t.colorSpace=THREE.SRGBColorSpace;
  const sp = new THREE.Sprite(new THREE.SpriteMaterial({map:t,transparent:true,depthTest:false,depthWrite:false}));
  sp.renderOrder=10; sp.scale.set(0.0001,0.0001,1); sp.userData.w=5.6; scene.add(sp); return sp;
}
function showLabel(sp, s, a, b, x, y, z){
  const p = prog(s,a,b);
  const k = p<=0||p>=1 ? 0 : (p<.15 ? eBack(p/.15) : (p>.85 ? 1-eIO((p-.85)/.15) : 1));
  sp.position.set(x,y+Math.sin(s*2)*.05,z); sp.scale.set(sp.userData.w*k+1e-4, sp.userData.w*k/4+1e-4, 1);
}
function arrowDown(color){
  const g = new THREE.Group(); const m = M(color,{emissive:color,emissiveIntensity:.35});
  const shaft = new THREE.Mesh(new THREE.CylinderGeometry(.28,.28,1.6,16), m); shaft.position.y=.8;
  const head = new THREE.Mesh(new THREE.ConeGeometry(.75,1.1,16), m); head.rotation.x=Math.PI; head.position.y=-.2;
  g.add(shaft,head); return g;
}

/* barges + cranes */
function makeBarge(x,z,withPipes){
  const g = new THREE.Group(); g.position.set(x,0,z);
  g.add(box(8,.9,3.4,M(0x6c7680),0,-.1,0,true,true));
  g.add(box(8.1,.12,3.5,M(0x4d565f),0,.38,0));
  const yel = M(0xf2b51d);
  g.add(box(1.8,.9,1.8,yel,-2.6,.9,0));
  g.add(box(.55,6,.55,yel,-2.6,4.2,0));
  const boom = box(.38,.38,8,yel,-2.6,7.3,1.2); boom.rotation.x = -.45; g.add(boom);
  const cable = box(.05,3.2,.05,M(0x222222),-2.6,5.4,4.5); g.add(cable);
  g.add(box(.5,.5,.5,yel,-2.6,3.6,4.5));
  if(withPipes){ [0,1,2].forEach(i=>{ const p=new THREE.Mesh(new THREE.CylinderGeometry(.42,.42,4.6,18), M(0x8a96a3,{metalness:.5,roughness:.45})); p.rotation.z=Math.PI/2; p.position.set(1.6,.95+(i>1?.7:0),-.6+(i%2)*.9); p.castShadow=true; g.add(p); }); }
  scene.add(g); return g;
}
const bargeA = makeBarge(AX,-6.4,false);
const bargeB = makeBarge(BX,-6.4,true);

/* site A: cofferdam */
const NP = 44;
const sheetGeo = new THREE.BoxGeometry(.5,1,.14);
const sheets = new THREE.InstancedMesh(sheetGeo, M(0xd9501e,{roughness:.55,metalness:.25}), NP);
sheets.castShadow = true; sheets.receiveShadow = true; sheets.frustumCulled = false; scene.add(sheets);
const SH = 7.7, SC = (1.5+FLOOR-.3)/2;  // sheet height & centre
const dum = new THREE.Object3D();
function ringPoint(a, k=1){ return [AX+Math.cos(a)*(RX*k), PZ+Math.sin(a)*(RZ*k)]; }

const pumps = [];
[-Math.PI/2+.75, -Math.PI/2-.75].forEach(a=>{
  const g = new THREE.Group(); const [x,z]=ringPoint(a,1.12); g.position.set(x,1.5,z);
  g.add(box(1.1,.8,1.1,M(0xf2b51d),0,.55,0)); g.add(box(1.3,.12,1.3,M(0x222a30),0,.1,0));
  g.add(box(.45,.45,.45,M(0x2f6fb0),.3,1.1,.3));
  const [ix,iz]=ringPoint(a,.55);
  const curve = new THREE.CatmullRomCurve3([new THREE.Vector3(0,.9,0),new THREE.Vector3((ix-x)*.4,1.8,(iz-z)*.4),new THREE.Vector3(ix-x,.6,iz-z),new THREE.Vector3(ix-x,-1.8,iz-z)]);
  g.add(new THREE.Mesh(new THREE.TubeGeometry(curve,24,.07,8), M(0x15191c)));
  g.userData.a = a; scene.add(g); pumps.push(g);
});
const JN = 14, jets = new THREE.InstancedMesh(new THREE.SphereGeometry(.11,8,8), new THREE.MeshBasicMaterial({color:0xcff3ff}), JN*2);
jets.frustumCulled=false; scene.add(jets);

const braces = new THREE.Group(); scene.add(braces);
[-3.4,-.6].forEach(y=>{
  const t = new THREE.Mesh(new THREE.TorusGeometry(1,.09,8,48), M(0x9aa4ad,{metalness:.5}));
  t.rotation.x = Math.PI/2; t.scale.set(RX-.35,RZ-.3,1); t.position.set(0,y,0); t.castShadow = true; braces.add(t);
});
braces.position.set(AX,0,PZ);

const pillarA = new THREE.Group(); scene.add(pillarA);
const stemA = new THREE.Mesh(new THREE.CylinderGeometry(.72,.8,1,28), M(0xe9e6df)); stemA.castShadow = true; pillarA.add(stemA);
function head(){ const h = box(4.6,.5,1.7,M(0xf1eee8),0,5.25,0); const h2 = box(2.2,.5,1.2,M(0xf1eee8),0,4.78,0); const g=new THREE.Group(); g.add(h,h2); return g; }
const headA = head(); headA.position.x = AX; headA.position.z = PZ; scene.add(headA);
pillarA.position.set(AX,0,PZ);

/* site B: pipes -> concrete -> pile cap -> pillar */
const PIPEX = [BX-2.25,BX-.75,BX+.75,BX+2.25];
const steel = M(0x8a96a3,{metalness:.55,roughness:.4,side:THREE.DoubleSide});
const conc  = M(0xd3d6d9,{roughness:.9});
const pipes = PIPEX.map(x=>{
  const g = new THREE.Group(); g.position.set(x,0,PZ);
  const pipe = column(.42,-10,steel,xr(0x8a96a3),true); pipe.userData.set(1.5);
  const fill = column(.34,-10,conc,xr(0xd3d6d9)); fill.userData.set(-10);
  g.add(pipe,fill); g.userData.fill = fill; scene.add(g); return g;
});
const rebars = PIPEX.map(x=>{
  const g = new THREE.Group(); g.position.set(x,1.5,PZ);
  for(let i=0;i<8;i++){ const a=i/8*Math.PI*2; g.add(box(.05,1.1,.05,M(0x2b2f33),Math.cos(a)*.26,.55,Math.sin(a)*.26)); }
  g.scale.set(1,1e-4,1); scene.add(g); return g;
});
const cap = box(6.6,1,2.2,M(0xe8e4dc),BX,0,PZ,true,true); scene.add(cap);
const loadArrow = arrowDown(0xf28c28); scene.add(loadArrow);
const pillarB = new THREE.Mesh(new THREE.CylinderGeometry(.72,.8,1,28), M(0xe9e6df)); pillarB.castShadow = true; scene.add(pillarB);
const headB = head(); headB.position.set(BX,0,PZ); scene.add(headB);

/* deck + lamps */
const DECK = [];
for(let i=0;i<5;i++){
  const g = new THREE.Group(); const x = -8+i*4;
  g.add(box(4,.5,2.6,M(0x4a4f55),0,5.85,0,true,true));
  g.add(box(4,.34,.14,M(0xe6e9ec),0,6.2,1.25)); g.add(box(4,.34,.14,M(0xe6e9ec),0,6.2,-1.25));
  [-1.3,.7].forEach(dx=>g.add(box(1.0,.02,.1,M(0xffffff),dx,6.11,0,false)));
  const lamp = new THREE.Group();
  lamp.add(box(.08,1.9,.08,M(0x6d757c),0,7.2,1.15)); lamp.add(box(.08,.08,.7,M(0x6d757c),0,8.1,.85)); lamp.add(box(.28,.1,.28,M(0xfff0b0,{emissive:0xffe9a0,emissiveIntensity:.8}),0,8.05,.55,false));
  lamp.position.x = (i%2?1.2:-1.2); g.add(lamp);
  g.userData.x = x; scene.add(g); DECK.push(g);
}

/* labels */
const lab = {coffer:makeLabel('Cofferdam'), pumps:makeLabel('Pumps'), pillar:makeLabel('Pillar'), pipes:makeLabel('Steel Pipes'), conc:makeLabel('Concrete'), cap:makeLabel('Pile Cap')};

/* =====================================================================
   5) CAMERA PATH (keyframes on script clock)
   ===================================================================== */
const KF = [
 {t:0,        pos:[-2,9,44],  look:[-2,-1,0]},
 {t:La(2),    pos:[AX,9,31],  look:[AX,-1.5,0]},
 {t:La(3)+.5, pos:[AX+1,8,26],look:[AX,-1.5,0]},
 {t:La(5),    pos:[AX,7,27],  look:[AX,.5,0]},
 {t:Lb(5),    pos:[AX+2,6,28],look:[AX,2,0]},
 {t:La(6)+.8, pos:[BX,2.5,30],look:[BX,-3.5,0]},
 {t:La(8),    pos:[BX,3.5,27],look:[BX,-3.5,0]},
 {t:La(9)+.4, pos:[BX,7,30],  look:[BX,.5,0]},
 {t:La(10),   pos:[BX-1,7,32],look:[BX,2,0]},
 {t:CONFIG.DUR,pos:[0,17,56], look:[0,1.5,0]}
];
const cp = new THREE.Vector3(), cl = new THREE.Vector3();
function updateCamera(s){
  let i = 0; while(i<KF.length-2 && s>=KF[i+1].t) i++;
  const a = KF[i], b = KF[i+1], p = eIO(prog(s,a.t,b.t));
  cp.set(lerp(a.pos[0],b.pos[0],p),lerp(a.pos[1],b.pos[1],p),lerp(a.pos[2],b.pos[2],p));
  cl.set(lerp(a.look[0],b.look[0],p),lerp(a.look[1],b.look[1],p),lerp(a.look[2],b.look[2],p));
  cp.x += Math.sin(s*.4)*.6; cp.y += Math.sin(s*.3)*.3;
  camera.position.copy(cp); camera.lookAt(cl);
}

/* =====================================================================
   6) update(s): pure function of the script clock  (no Date.now, no deltas)
   ===================================================================== */
function update(s){
  const bob = Math.sin(s*1.3)*.05;
  bargeA.position.y = bob; bargeB.position.y = Math.sin(s*1.3+1)*.05;
  waterTopMat.map.offset.set(s*.02, s*.012);
  const holeOn = s>=La(3); waterFull.visible = !holeOn; waterHole.visible = holeOn;

  /* cofferdam sheets drop in */
  const t0 = La(2), t1 = Lb(2)-.5;
  for(let i=0;i<NP;i++){
    const a = i/NP*Math.PI*2;
    const st = t0 + (t1-t0-.9)*(i/NP), p = prog(s,st,st+.9);
    const [x,z] = ringPoint(a);
    const dx = -Math.sin(a)*RX, dz = Math.cos(a)*RZ;
    dum.position.set(x, SC + (1-eOut(p))*7, z + ((i%2)?.07:-.07));
    dum.rotation.set(0,Math.atan2(-dz,dx),0);
    dum.scale.set(1,p>0?SH:1e-4,1); dum.updateMatrix(); sheets.setMatrixAt(i,dum.matrix);
  }
  sheets.instanceMatrix.needsUpdate = true;

  /* pumps + dewatering */
  const pp = eBack(prog(s,La(3),La(3)+.5));
  pumps.forEach(g=>g.scale.setScalar(Math.max(pp,1e-4)));
  const dw = eIO(prog(s,La(3)+.6,Lb(4)-.2)), level = lerp(0,FLOOR+.25,dw);
  const h = level-FLOOR;
  inner.visible = holeOn && h>.02; inner.scale.set(RX-.02,Math.max(h,.001),RZ-.02); inner.position.set(AX,FLOOR+h/2,PZ);
  const jetOn = s>La(3)+.7 && s<Lb(4)-.1;
  for(let k=0;k<jets.count;k++){
    const pump = pumps[k%2], j = (k/2|0), u = ((s*1.5)+j/JN)%1;
    const a = pump.userData.a, nx = Math.cos(a)/RX, nz = Math.sin(a)/RZ, nl = Math.hypot(nx,nz);
    dum.position.set(pump.position.x+nx/nl*u*3.4, 2.4+1.7*4*u*(1-u)-1.8*u, pump.position.z+nz/nl*u*3.4);
    dum.rotation.set(0,0,0); dum.scale.setScalar(jetOn?1:1e-4); dum.updateMatrix(); jets.setMatrixAt(k,dum.matrix);
  }
  jets.instanceMatrix.needsUpdate = true;

  /* braces + pillar A */
  const bp = eOut(prog(s,La(5),La(5)+.6)); braces.scale.set(bp+1e-4,bp+1e-4,bp+1e-4);
  const rise = eIO(prog(s,La(5)+.5,Lb(5)-.5));
  const topA = lerp(FLOOR,4.55,rise);
  stemA.scale.set(1,Math.max(topA-FLOOR,1e-3),1); pillarA.position.y = FLOOR+(topA-FLOOR)/2;
  stemA.position.y = 0;
  const hA = eBack(prog(s,Lb(5)-.5,Lb(5))); headA.position.y=(topA>4.5?0:-20); headA.scale.setScalar(Math.max(hA,1e-4));

  /* site B pipes */
  pipes.forEach((g,i)=>{
    const st = La(7)+.2+i*((Lb(7)-La(7)-1.9)/3), p = prog(s,st,st+1.2);
    g.position.y = p>0 ? (1-eOut(p))*13 : 40;
  });
  const fp = eIO(prog(s,La(8)+.1,Lb(8)-.2));
  pipes.forEach(g=>g.userData.fill.userData.set(lerp(-10,1.3,fp)));
  const rp = eBack(prog(s,Lb(8)-.3,Lb(8)+.3));
  rebars.forEach(g=>g.scale.set(1,Math.max(rp,1e-4),1));
  const cpg = prog(s,La(9)+.2,La(9)+1.4);
  cap.position.y = cpg>0 ? 2.0+(1-eOut(cpg))*9 : 40;
  const lp = prog(s,La(9)+1.6,Lb(9)+.4);
  loadArrow.position.set(BX,4.2+Math.sin(s*5)*.25,PZ); loadArrow.scale.setScalar(lp>0&&lp<1?1:1e-4);
  const rb = eIO(prog(s,La(10)+.2,La(10)+1.6)), topB = lerp(2.5,4.55,rb);
  pillarB.visible = rb>0; pillarB.scale.set(1,Math.max(topB-2.5,1e-3),1); pillarB.position.set(BX,2.5+(topB-2.5)/2,PZ);
  const hB = eBack(prog(s,La(10)+1.4,La(10)+2.0)); headB.position.y = hB>0?0:-20; headB.scale.setScalar(Math.max(hB,1e-4));

  /* deck */
  DECK.forEach((g,i)=>{
    const st = La(10)+2.0+i*((Lb(11)-La(10)-2.0-1.6)/4), p = prog(s,st,st+.9);
    g.position.set(g.userData.x,p>0?(1-eOut(p))*8:40,PZ);
  });

  /* labels */
  showLabel(lab.coffer,s,La(2)+.2,La(2)+2.2,AX,4.2,PZ+1);
  showLabel(lab.pumps,s,La(3)+.3,La(3)+2.2,AX,4.6,PZ+1);
  showLabel(lab.pillar,s,La(5)+1.2,Lb(5),AX,7.6,PZ+1);
  showLabel(lab.pipes,s,La(7)+.2,La(7)+2.3,BX,5.2,PZ+1);
  showLabel(lab.conc,s,La(8)+.1,Lb(8)+.2,BX,5.2,PZ+1);
  showLabel(lab.cap,s,La(9)+.6,La(9)+2.6,BX,6,PZ+1);

  updateCamera(s);
}

// ===================== EDIT END =======================

// ===================== FIXED START (copy exactly) =====================
/* =====================================================================
   FIXED: RENDER + PLAYER + AUDIO + MP4 EXPORT (do not change anything below)
   ===================================================================== */
let curW = 0, curH = 0;
function setSize(w,h){
  if(w===curW && h===curH) return; curW=w; curH=h;
  renderer.setSize(w,h,false); camera.aspect = w/h; camera.updateProjectionMatrix();
}
function renderScene(s,w,h){ setSize(w,h); update(s); renderer.render(scene,camera); }

const $ = id => document.getElementById(id);
let len = CONFIG.DUR, playing = false, base = 0, wall = 0, exporting = false;
let actx = null, abuf = null, src = null, gainNode = null;
const getP = () => playing ? Math.min(len, base+(performance.now()-wall)/1000) : base;
const toS  = p => p*CONFIG.DUR/len;
const fmt  = v => { v=Math.max(0,Math.round(v)); return String(v/60|0).padStart(2,'0')+':'+String(v%60).padStart(2,'0'); };

function drawPreview(p){
  const [w,h] = CONFIG.PREVIEW; if(ov.width!==w){ ov.width=w; ov.height=h; }
  const s = toS(p); renderScene(s,w,h);
  ovc.clearRect(0,0,w,h); drawCaption(ovc,w,h,s);
  $('seek').value = Math.round(p/len*1000); $('time').textContent = fmt(p)+' / '+fmt(len);
}
function stopAudio(){ if(src){ try{src.stop()}catch(e){} src.disconnect(); src=null; } }
function startAudio(p){
  stopAudio(); if(!abuf) return;
  actx = actx || new (window.AudioContext||window.webkitAudioContext)();
  if(actx.state==='suspended') actx.resume();
  gainNode = gainNode || actx.createGain(); gainNode.gain.value = +$('vol').value; gainNode.connect(actx.destination);
  src = actx.createBufferSource(); src.buffer = abuf; src.connect(gainNode); src.start(0,Math.min(p,abuf.duration-.01));
}
function play(){ if(exporting) return; if(base>=len-.01) base=0; playing=true; wall=performance.now(); startAudio(base); $('play').textContent='Pause'; }
function pause(){ if(!playing) return; base=getP(); playing=false; stopAudio(); $('play').textContent='Play'; }
$('play').onclick = () => playing ? pause() : play();
$('seek').oninput = e => { if(exporting) return; base = +e.target.value/1000*len; wall=performance.now(); if(playing) startAudio(base); drawPreview(base); };
$('vol').oninput = e => { if(gainNode) gainNode.gain.value = +e.target.value; };
function tick(){
  if(!exporting){ let p = getP(); if(playing && p>=len){ pause(); base=len; p=len; } drawPreview(p); }
  requestAnimationFrame(tick);
}
$('audioFile').onchange = async e => {
  const f = e.target.files[0]; if(!f) return;
  try{
    pause(); actx = actx || new (window.AudioContext||window.webkitAudioContext)();
    abuf = await actx.decodeAudioData(await f.arrayBuffer()); len = abuf.duration; base = 0;
    $('audioName').textContent = f.name+' ('+len.toFixed(1)+'s)'; $('audioRemove').classList.remove('hide');
    $('status').textContent = 'Audio added. Timeline length is now '+len.toFixed(1)+'s (script is stretched to fit).';
  }catch(err){ $('status').textContent = 'Could not read this audio file: '+err.message; }
  e.target.value=''; drawPreview(0);
};
$('audioRemove').onclick = () => { pause(); abuf=null; len=CONFIG.DUR; base=0; $('audioName').textContent='no audio'; $('audioRemove').classList.add('hide'); drawPreview(0); };

let lastBlob = null, lastExt = 'mp4', resultUrl = null, cancelFlag = false;
const isMobile = /Android|iPhone|iPad|iPod|Mobile/i.test(navigator.userAgent) || (navigator.maxTouchPoints>1 && Math.min(screen.width,screen.height)<900);
$('quality').value = isMobile ? '720' : '1080';
const SIZES = {720:[720,1280,'avc1.64001F',8e6], 1080:[1080,1920,'avc1.64002A',16e6], 1440:[1440,2560,'avc1.640032',28e6], 2160:[2160,3840,'avc1.640033',40e6]};
const sleep = ms => new Promise(r=>setTimeout(r,ms));
const setStatus = t => { $('status').textContent = t; };
const setBar = f => { $('barfill').style.width = (f*100).toFixed(1)+'%'; };

function download(){
  if(!lastBlob) return;
  const a=document.createElement('a'); a.href=resultUrl; a.download='video.'+lastExt; document.body.appendChild(a); a.click(); a.remove();
}
function showResult(blob, ext){
  lastBlob = blob; lastExt = ext;
  if(resultUrl) URL.revokeObjectURL(resultUrl);
  resultUrl = URL.createObjectURL(blob);
  const v = $('result'); v.src = resultUrl; v.classList.remove('hide');
  $('again').classList.remove('hide');
  try{ const f=new File([blob],'video.'+ext,{type:blob.type}); if(navigator.canShare && navigator.canShare({files:[f]})) $('share').classList.remove('hide'); }catch(e){}
  download();
}
$('again').onclick = download;
$('share').onclick = async () => { try{ await navigator.share({files:[new File([lastBlob],'video.'+lastExt,{type:lastBlob.type})]}); }catch(e){} };

/* ---- method 1: WebCodecs, offline, frame by frame (best quality, never skips frames) ---- */
async function pickVideoConfig(w,h,bitrate,codecAvc,fps){
  const avc = [codecAvc,'avc1.640033','avc1.640028','avc1.64001F','avc1.4d401f','avc1.42001f'];
  const tries = avc.map(c=>['avc',c]).concat([['vp9','vp09.00.51.08'],['av1','av01.0.12M.08']]);
  for(const [mux,codec] of tries){
    try{ const cfg={codec,width:w,height:h,bitrate,framerate:fps}; const r=await VideoEncoder.isConfigSupported(cfg); if(r.supported) return {mux,cfg:r.config||cfg}; }catch(e){}
  }
  return null;
}
async function prepAudio(){
  if(!abuf) return null;
  const SR=48000, n=Math.ceil(len*SR), oc=new OfflineAudioContext(2,n,SR);
  const s=oc.createBufferSource(); s.buffer=abuf; const g=oc.createGain(); g.gain.value=+$('vol').value; s.connect(g); g.connect(oc.destination); s.start(0);
  return oc.startRendering();
}
async function exportWebCodecs(){
  if(!('VideoEncoder' in window) || !('VideoFrame' in window)) throw new Error('WebCodecs is not available in this browser');
  const fps = CONFIG.FPS, key = $('quality').value;
  let [EW,EH,codecAvc,bitrate] = SIZES[key], total;
  let vc = await pickVideoConfig(EW,EH,bitrate,codecAvc,fps);
  if(!vc){
    for(const k of ['1440','1080','720']){ const [w2,h2,c2,b2]=SIZES[k]; if(w2>=EW) continue; vc = await pickVideoConfig(w2,h2,b2,c2,fps); if(vc){ setStatus('This device cannot encode '+EW+'p. Using '+w2+'p instead.'); EW=w2; EH=h2; break; } }
  }
  if(!vc) throw new Error('No supported video encoder on this device');
  total = Math.round(len*fps);
  const abufOut = await prepAudio();
  let acodec = null;
  if(abufOut){
    if(!('AudioEncoder' in window)) throw new Error('No audio encoder on this device');
    for(const [m,c] of [['aac','mp4a.40.2'],['opus','opus']]){ try{ const r=await AudioEncoder.isConfigSupported({codec:c,sampleRate:48000,numberOfChannels:2,bitrate:192000}); if(r.supported){ acodec={m,c}; break; } }catch(e){} }
    if(!acodec) throw new Error('No supported audio codec on this device');
  }
  const muxer = new Muxer({
    target:new ArrayBufferTarget(),
    video:{codec:vc.mux,width:EW,height:EH,frameRate:fps},
    audio: acodec ? {codec:acodec.m,numberOfChannels:2,sampleRate:48000} : undefined,
    fastStart:'in-memory'
  });
  let encErr = null, enc = null, aenc = null;
  try{
    enc = new VideoEncoder({output:(c,m)=>muxer.addVideoChunk(c,m), error:e=>{encErr=e}});
    enc.configure(vc.cfg);
    if(acodec){
      aenc = new AudioEncoder({output:(c,m)=>muxer.addAudioChunk(c,m), error:e=>{encErr=e}});
      aenc.configure({codec:acodec.c,sampleRate:48000,numberOfChannels:2,bitrate:192000});
    }
    const cv = document.createElement('canvas'); cv.width=EW; cv.height=EH; const cx = cv.getContext('2d',{alpha:false});
    const t0 = performance.now();
    for(let i=0;i<total && !cancelFlag;i++){
      if(encErr) throw encErr;
      while(enc.encodeQueueSize>4) await sleep(2);
      const s = toS(i/fps);
      renderScene(s,EW,EH);
      cx.drawImage(glc,0,0,EW,EH); drawCaption(cx,EW,EH,s);
      const vf = new VideoFrame(cv,{timestamp:Math.round(i*1e6/fps),duration:Math.round(1e6/fps)});
      enc.encode(vf,{keyFrame:i%(fps*2)===0}); vf.close();
      if(i%2===0){
        const pct=(i+1)/total, el=(performance.now()-t0)/1000; setBar(pct);
        setStatus(`Exporting ${EW}x${EH}  ${(pct*100).toFixed(0)}%  frame ${i+1}/${total}  ~${Math.max(0,Math.round(el/pct-el))}s left. Keep this tab open and the screen on.`);
        await sleep(0);
      }
    }
    if(cancelFlag) return 'cancel';
    if(encErr) throw encErr;
    if(aenc){
      const CH=4800, n=abufOut.length, c0=abufOut.getChannelData(0), c1=abufOut.getChannelData(abufOut.numberOfChannels>1?1:0);
      for(let o=0;o<n;o+=CH){
        const m=Math.min(CH,n-o), d=new Float32Array(m*2); d.set(c0.subarray(o,o+m),0); d.set(c1.subarray(o,o+m),m);
        const ad=new AudioData({format:'f32-planar',sampleRate:48000,numberOfFrames:m,numberOfChannels:2,timestamp:Math.round(o/48000*1e6),data:d});
        aenc.encode(ad); ad.close();
        while(aenc.encodeQueueSize>20) await sleep(2);
      }
      await aenc.flush();
    }
    await enc.flush(); muxer.finalize();
    const blob = new Blob([muxer.target.buffer],{type:'video/mp4'});
    setBar(1); setStatus(`Done: ${EW}x${EH}, ${len.toFixed(1)}s, ${(blob.size/1048576).toFixed(1)} MB (${vc.cfg.codec}${acodec?' + '+acodec.c:', no audio'}).`);
    showResult(blob,'mp4'); return 'done';
  } finally {
    try{ enc && enc.state!=='closed' && enc.close(); }catch(e){} try{ aenc && aenc.state!=='closed' && aenc.close(); }catch(e){}
  }
}

/* ---- method 2: compatibility export (real-time MediaRecorder), works on almost every phone ---- */
async function exportRealtime(){
  if(!window.MediaRecorder) throw new Error('This browser cannot record video. Use Chrome (Android) or Safari (iPhone).');
  const fps = CONFIG.FPS, key = Math.min(+$('quality').value,1080), [EW,EH,,bitrate] = SIZES[key];
  const types = ['video/mp4;codecs=avc1.42E01E,mp4a.40.2','video/mp4;codecs=avc1.64001F,mp4a.40.2','video/mp4;codecs=avc1','video/mp4','video/webm;codecs=vp9,opus','video/webm;codecs=vp8,opus','video/webm'];
  const mime = types.find(t=>MediaRecorder.isTypeSupported(t));
  if(!mime) throw new Error('No supported recording format on this device');
  const cv = document.createElement('canvas'); cv.width=EW; cv.height=EH; const cx = cv.getContext('2d',{alpha:false});
  cx.fillStyle='#000'; cx.fillRect(0,0,EW,EH);
  const stream = cv.captureStream(fps);
  let srcN = null;
  if(abuf){
    actx = actx || new (window.AudioContext||window.webkitAudioContext)(); if(actx.state==='suspended') await actx.resume();
    const dest = actx.createMediaStreamDestination(), g = actx.createGain(); g.gain.value = +$('vol').value;
    srcN = actx.createBufferSource(); srcN.buffer = abuf; srcN.connect(g); g.connect(dest);
    dest.stream.getAudioTracks().forEach(t=>stream.addTrack(t));
  }
  const rec = new MediaRecorder(stream,{mimeType:mime,videoBitsPerSecond:bitrate});
  const chunks = []; rec.ondataavailable = e => { if(e.data && e.data.size) chunks.push(e.data); };
  const stopped = new Promise(r=>{ rec.onstop = r; });
  const frame = s => { renderScene(s,EW,EH); cx.drawImage(glc,0,0,EW,EH); drawCaption(cx,EW,EH,s); };
  frame(0); rec.start(500); if(srcN) srcN.start(0);
  const t0 = performance.now();
  await new Promise(res=>{
    const step = () => {
      if(cancelFlag){ res(); return; }
      const el = (performance.now()-t0)/1000;
      frame(toS(Math.min(el,len))); setBar(Math.min(1,el/len));
      setStatus(`Recording ${EW}x${EH} in real time ${Math.min(100,Math.round(el/len*100))}%. Keep this tab open and the screen on.`);
      if(el>=len){ res(); return; }
      requestAnimationFrame(step);
    };
    step();
  });
  await sleep(200); try{ rec.stop(); }catch(e){} stream.getTracks().forEach(t=>t.stop()); try{ srcN && srcN.stop(); }catch(e){}
  await stopped;
  if(cancelFlag) return 'cancel';
  const ext = mime.includes('mp4') ? 'mp4' : 'webm', blob = new Blob(chunks,{type:mime.split(';')[0]});
  setBar(1); setStatus(`Done (compatibility export): ${EW}x${EH}, ${len.toFixed(1)}s, ${(blob.size/1048576).toFixed(1)} MB, .${ext}`+(ext==='webm'?' (this phone records WebM, not MP4)':''));
  showResult(blob,ext); return 'done';
}

/* ---- controller ---- */
async function exportMP4(){
  if(exporting) return;
  pause(); exporting = true; cancelFlag = false;
  $('export').disabled = true; $('cancel').classList.remove('hide'); $('again').classList.add('hide'); $('share').classList.add('hide'); $('result').classList.add('hide');
  $('seek').disabled = true; $('play').disabled = true; $('cancel').onclick = () => { cancelFlag = true; }; setBar(0);
  let wl = null; try{ if(navigator.wakeLock) wl = await navigator.wakeLock.request('screen'); }catch(e){}
  try{
    let res = null;
    if($('method').value !== 'realtime'){
      try{ res = await exportWebCodecs(); }
      catch(err){ console.error(err); if(!cancelFlag){ setStatus('Fast export not possible here ('+(err.message||err)+'). Switching to compatibility export...'); await sleep(1200); } }
    }
    if(!res && !cancelFlag) res = await exportRealtime();
    if(cancelFlag) setStatus('Export cancelled.');
  }catch(err){
    console.error(err); setStatus('Export failed: '+(err.message||err));
  }finally{
    try{ wl && wl.release(); }catch(e){}
    exporting = false; $('export').disabled = false; $('cancel').classList.add('hide'); $('seek').disabled = false; $('play').disabled = false;
    curW = curH = 0; drawPreview(getP());
  }
}
$('export').onclick = exportMP4;

/* start */
window.__studio = {seekTo:p=>{pause();base=p;drawPreview(p)}, drawPreview, renderScene, update, LINE, CHUNKS, exportMP4, glc, setLen:v=>{len=v}};
drawPreview(0);
requestAnimationFrame(tick);
window.__ready = true;
</script>
</body>
</html>

===== TEMPLATE END =====

MY SCRIPT:
[paste your script here]
```