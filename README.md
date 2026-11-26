# nguyennguyenwriter.github.io:root{--ink:#1B2A49;--paper:#F2F4EE;--gold:#B8892D;--leaf:#2F5D50;--mute:#5B6478;--line:#CBD2C6}
*{box-sizing:border-box;margin:0}
body{font:17px/1.7 "Be Vietnam Pro",system-ui,sans-serif;color:var(--ink);background:var(--paper)}
h1,h2,h3{font-family:"Noto Serif",Georgia,serif;line-height:1.25;font-weight:700}
h1{font-size:clamp(2rem,5vw,3.4rem)}h2{font-size:1.6rem;margin-bottom:.8rem}h3{font-size:1.2rem}
a{color:var(--leaf)}a:hover{color:var(--gold)}
:focus-visible{outline:3px solid var(--gold);outline-offset:3px}
.wrap{max-width:1000px;margin:0 auto;padding:0 24px}
header{background:var(--ink);position:sticky;top:0;z-index:5}
header .wrap{display:flex;justify-content:space-between;align-items:center;gap:16px;flex-wrap:wrap;padding-top:12px;padding-bottom:12px}
header a{color:var(--paper);text-decoration:none}
.logo{font-family:"Noto Serif",serif;font-weight:700}
nav{display:flex;gap:20px;font-size:.95rem}
nav a[aria-current]{border-bottom:2px solid var(--gold)}
section{padding:56px 0;border-bottom:1px solid var(--line)}
.hero{display:grid;grid-template-columns:1.4fr 1fr;gap:48px;align-items:center;padding:72px 0}
.hero p{max-width:34em;margin-top:1rem;color:var(--mute)}
.tarot{aspect-ratio:2/3;border:2px solid var(--ink);border-radius:10px;outline:1px solid var(--gold);outline-offset:-10px;background:var(--ink);color:var(--paper);display:flex;flex-direction:column;justify-content:space-between;align-items:center;padding:22px 14px;text-align:center;overflow:hidden}
.tarot b{font-family:"Noto Serif",serif;font-size:1.1rem}.tarot small{color:var(--gold)}
.tarot img{width:100%;flex:1;object-fit:cover;margin:10px 0}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:28px;margin-top:24px}
.item{display:block;color:inherit;text-decoration:none}
.ph{aspect-ratio:4/3;background:#DCE2D8;border:1px dashed var(--mute);display:grid;place-items:center;color:var(--mute);font-size:.9rem;text-align:center;padding:8px;margin-bottom:12px}
.item img,.fig img{width:100%;display:block;margin-bottom:12px}
.item:hover h3{color:var(--gold)}
.tags{color:var(--mute);font-size:.9rem}
.cols{display:grid;grid-template-columns:1fr 2fr;gap:32px}
.cols h2{margin:0}
p+p{margin-top:1rem}
ul.plain{padding-left:1.2rem}
.btn{display:inline-block;margin-top:1.4rem;background:var(--gold);color:var(--ink);padding:10px 22px;border-radius:4px;text-decoration:none;font-weight:600}
.btn:hover{background:var(--ink);color:var(--paper)}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:20px;margin-top:24px}
footer{background:var(--ink);color:var(--paper);padding:48px 0}
footer a{color:var(--gold)}footer h2{color:var(--paper)}
@media(max-width:720px){.hero,.cols{grid-template-columns:1fr}.hero{padding:40px 0}.tarot{max-width:260px}}
