<html lang="ko"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Hamitter</title>
<style>
:root{--bg:#fff;--fg:#0f1419;--mu:#536471;--bd:#eff3f4;--ac:#1d9bf0;--hv:#f7f9f9;--rd:#f4212e;--gr:#00ba7c;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px);color-scheme:light}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#000;--fg:#e7e9ea;--mu:#71767b;--bd:#2f3336;--hv:#080808;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#000;--fg:#e7e9ea;--mu:#71767b;--bd:#2f3336;--hv:#080808;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--fg);font:15px/1.4 -apple-system,"Apple SD Gothic Neo","Noto Sans KR",system-ui,sans-serif}
#app{display:flex;max-width:1100px;margin:auto;min-height:100vh}
nav{width:240px;padding:8px 12px;position:sticky;top:0;height:100vh;display:flex;flex-direction:column;gap:2px}
nav .logo{font-size:30px;font-weight:900;padding:8px 14px}
nav a,.bn a{display:flex;gap:14px;align-items:center;padding:11px 14px;border-radius:30px;font-size:19px;cursor:pointer;position:relative}
nav a:hover{background:var(--hv)}nav a.on{font-weight:800}
.dot{background:var(--ac);color:#fff;border-radius:10px;font-size:11px;padding:0 6px;font-weight:700}
main{flex:1;min-width:0;border-inline:1px solid var(--bd);max-width:600px}
aside{width:300px;padding:12px 16px}
.hd{position:sticky;top:env(safe-area-inset-top,0px);background:color-mix(in srgb,var(--bg) 85%,transparent);backdrop-filter:blur(10px);padding:12px 16px;font-size:19px;font-weight:800;display:flex;gap:14px;align-items:center;z-index:5;border-bottom:1px solid var(--bd)}
.tabs{display:flex;border-bottom:1px solid var(--bd)}.tabs div{flex:1;text-align:center;padding:14px;cursor:pointer;color:var(--mu);font-weight:600}.tabs div.on{color:var(--fg);font-weight:800;box-shadow:inset 0 -4px var(--ac)}
.av{width:40px;height:40px;border-radius:50%;flex:none;color:#fff;font-weight:800;display:flex;align-items:center;justify-content:center;overflow:hidden;cursor:pointer}.av.big{width:84px;height:84px;font-size:34px;border:4px solid var(--bg)}.av.sm{width:22px;height:22px;font-size:11px}
.post{display:flex;gap:10px;padding:12px 16px;border-bottom:1px solid var(--bd);cursor:pointer}.post:hover{background:var(--hv)}
.pb{flex:1;min-width:0}.nm b{cursor:pointer}.mu{color:var(--mu)}.tx{white-space:pre-wrap;word-wrap:break-word;margin:2px 0}
.tx a{color:var(--ac);cursor:pointer}.rtl{padding:8px 16px 0 56px;color:var(--mu);font-size:13px;font-weight:700}
.md{display:grid;gap:2px;margin-top:8px;border-radius:16px;overflow:hidden;border:1px solid var(--bd)}.md.g2{grid-template-columns:1fr 1fr}
.md img,.md video{width:100%;max-height:360px;object-fit:cover;display:block}
.qt{border:1px solid var(--bd);border-radius:14px;padding:10px;margin-top:8px}
.act{display:flex;justify-content:space-between;max-width:420px;margin-top:6px;color:var(--mu)}
.act span{cursor:pointer;padding:4px 6px;border-radius:20px;font-size:13px}.act span:hover{background:var(--hv);color:var(--ac)}.act .l.on{color:var(--rd)}.act .r.on{color:var(--gr)}.act .b.on{color:var(--ac)}
.cmp{display:flex;gap:10px;padding:12px 16px;border-bottom:1px solid var(--bd)}.cb{flex:1}
textarea,input.i{width:100%;background:transparent;color:var(--fg);border:0;outline:0;font:inherit;font-size:18px;resize:none;min-height:56px}
input.i{border:1px solid var(--bd);border-radius:10px;padding:10px;font-size:15px;min-height:0;margin:4px 0}
.cr{display:flex;align-items:center;gap:10px;justify-content:flex-end}.cr label{cursor:pointer;font-size:20px;margin-right:auto}
.btn{background:var(--fg);color:var(--bg);border:0;border-radius:20px;padding:8px 18px;font-weight:700;cursor:pointer;font-size:15px}.btn.ac{background:var(--ac);color:#fff}.btn.ol{background:transparent;color:var(--fg);border:1px solid var(--mu)}
.pv{display:flex;gap:6px;flex-wrap:wrap}.pv img,.pv video{height:70px;border-radius:8px}
.srch{margin:10px 16px;width:calc(100% - 32px)}.box2{background:var(--hv);border-radius:16px;border:1px solid var(--bd);margin-bottom:14px;overflow:hidden}.box2 h3{margin:0;padding:12px 16px}
.tr{padding:8px 16px;cursor:pointer}.tr:hover{background:var(--bd)}.ur{display:flex;gap:10px;align-items:center;padding:10px 16px;cursor:pointer}
.ov{position:fixed;inset:0;background:#0007;display:grid;place-items:center;z-index:20}.bx{background:var(--bg);border-radius:16px;width:min(540px,94vw);max-height:90vh;overflow:auto}
.bub{max-width:75%;padding:8px 12px;border-radius:18px;margin:4px 12px;background:var(--bd)}.bub.me{background:var(--ac);color:#fff;margin-left:auto}
.bn{display:none}body.auth nav,body.auth aside,body.auth .bn{display:none!important}.x{padding:16px;color:var(--mu)}.emp{padding:40px 16px;text-align:center;color:var(--mu)}
@media(max-width:900px){aside{display:none}nav{display:none}.bn{display:flex;position:fixed;bottom:0;left:0;right:0;background:var(--bg);border-top:1px solid var(--bd);justify-content:space-around;padding:6px 0 calc(6px + env(safe-area-inset-bottom,0px));z-index:9}.bn a{padding:8px 12px;font-size:22px}#app{padding-bottom:60px}}
.bnr{height:150px;overflow:hidden}.bnr img{width:100%;height:100%;object-fit:cover;display:block}
.rs{font-size:11px;color:var(--mu);text-align:right;margin:-2px 14px 4px}.rs.rd{color:var(--ac)}
.dmbar{position:sticky;bottom:0;background:var(--bg);border-top:1px solid var(--bd);border-bottom:0;z-index:4}
@media(max-width:900px){.dmbar{bottom:calc(54px + env(safe-area-inset-bottom,0px))}}
.pnl{padding:8px 16px 0;color:var(--mu);font-size:13px;font-weight:700}.act .pn.on,.rtl .pn.on{color:var(--ac);filter:none}.rtl .pn{margin-left:8px}
.tx a{color:var(--ac)!important}.tx a:hover{text-decoration:underline}
.car{position:relative;margin-top:8px;border-radius:16px;overflow:hidden;border:1px solid var(--bd)}
.cs{display:flex;overflow-x:auto;scroll-snap-type:x mandatory;scrollbar-width:none;-webkit-overflow-scrolling:touch;overscroll-behavior-x:contain}
.cs::-webkit-scrollbar{display:none}
.cs>*{flex:0 0 100%;width:100%;height:360px;object-fit:cover;scroll-snap-align:center;scroll-snap-stop:always;display:block;background:var(--hv)}
.cn{position:absolute;top:8px;right:8px;background:#000a;color:#fff;border-radius:12px;padding:2px 8px;font-size:12px;font-weight:700;pointer-events:none}
.cd{position:absolute;bottom:8px;left:0;right:0;display:flex;justify-content:center;gap:5px;pointer-events:none}
.cd i{width:6px;height:6px;border-radius:50%;background:#fff7}.cd i.on{background:#fff}
.ca{position:absolute;top:50%;transform:translateY(-50%);width:32px;height:32px;border-radius:50%;border:0;background:#000a;color:#fff;font-size:18px;line-height:1;cursor:pointer;display:none;align-items:center;justify-content:center;padding:0}
.ca.l{left:8px}.ca.r{right:8px}
@media(hover:hover){.car:hover .ca{display:flex}}
.car[data-i="0"] .ca.l,.car.last .ca.r{display:none!important}
.vb{width:1.15em;height:1.15em;vertical-align:-.2em;margin-left:2px;fill:#1d9bf0;flex:none}
.md.g2 img,.md.g2 video{height:260px;max-height:none}
.twe{margin-top:8px;max-width:100%}.twe .twf{display:block;color:var(--ac);font-size:14px;word-break:break-all}
.poll{margin-top:8px;display:flex;flex-direction:column;gap:6px}
.pob{background:transparent;color:var(--ac);border:1px solid var(--ac);border-radius:20px;padding:8px 14px;font:inherit;font-weight:700;cursor:pointer;text-align:left}.pob:hover{background:var(--hv)}
.po{position:relative;border-radius:8px;overflow:hidden;background:var(--hv);border:1px solid var(--bd);padding:8px 12px;display:flex;justify-content:space-between;gap:8px}
.po .pbar{position:absolute;inset:0 auto 0 0;background:var(--ac);opacity:.22}.po.me .pbar{opacity:.5}
.po .pt,.po .pp{position:relative;z-index:1}.po.me .pt{font-weight:800}.pm{font-size:13px}
.pled{border:1px solid var(--bd);border-radius:12px;padding:8px;margin:6px 0}.pled .i{margin:4px 0}
.pled select{background:var(--bg);color:var(--fg);border:1px solid var(--bd);border-radius:8px;padding:6px;font:inherit}
</style></head><body>
<div id="app"><nav id="nav"></nav><main><div id="top"></div><div id="list"><div class="emp">불러오는 중…</div></div></main><aside id="side"></aside></div>
<div class="bn" id="bn"></div><div id="modal"></div>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.45.4/dist/umd/supabase.min.js"></script>
<script>
const SUPABASE_URL="https://wftdkqotomclxujgnibv.supabase.co";
const SUPABASE_KEY="sb_publishable_EE974_ylYzTCPfxY6G18CQ_H6ujTI5C";
function makeDb(url,key,pre=''){
  const sb=supabase.createClient(url,key),T=()=>sb.from('docs'),rid=()=>Math.random().toString(36).slice(2)+Date.now().toString(36);
  const docRef=(path)=>{const[c0,id]=path.split('/'),col=pre+c0;return{id,
    async get(){const{data,error}=await T().select('data').eq('col',col).eq('id',id).maybeSingle();if(error)throw error;return{exists:!!data,id,data:()=>data&&data.data}},
    async set(d){const{error}=await T().upsert({col,id,data:d});if(error)throw error},
    async update(d){const s=await this.get();const{error}=await T().upsert({col,id,data:{...(s.data()||{}),...d}});if(error)throw error},
    async delete(){const{error}=await T().delete().eq('col',col).eq('id',id);if(error)throw error}}};
  const colRef=(col,f={w:[],o:null,l:null})=>({
    orderBy(k,dir='asc'){return colRef(col,{...f,o:[k,dir]})},
    limit(n){return colRef(col,{...f,l:n})},
    where(k,op,v){return colRef(col,{...f,w:[...f.w,[k,op,v]]})},
    async get(){let q=T().select('id,data').eq('col',col);if(f.o&&!f.w.length){q=q.order('data->>'+f.o[0],{ascending:f.o[1]!=='desc'});if(f.l)q=q.limit(f.l)}
      const{data,error}=await q;if(error)throw error;let rows=data;
      for(const[k,op,v]of f.w)rows=rows.filter(r=>op==='>'?r.data[k]>v:op==='<'?r.data[k]<v:r.data[k]===v);
      if(f.o){const[k,d]=f.o;rows.sort((a,b)=>(a.data[k]>b.data[k]?1:-1)*(d==='desc'?-1:1))}
      if(f.l)rows=rows.slice(0,f.l);
      return{docs:rows.map(r=>({id:r.id,data:()=>r.data}))}},
    onSnapshot(cb,eb){let tries=0;const run=()=>this.get().then(cb).catch(e=>{(eb||console.error)(e);if(tries++<3)setTimeout(run,3000*tries)});run();
      const ch=sb.channel('c-'+col+'-'+rid()).on('postgres_changes',{event:'*',schema:'public',table:'docs'},p=>{const c=(p.new&&p.new.col)||(p.old&&p.old.col);if(c===col)run()}).subscribe();
      return()=>sb.removeChannel(ch)},
    async add(d){const id=rid(),r=docRef(col.slice(pre.length)+'/'+id);await r.set(d);return r}});
  return{doc:docRef,collection:n=>colRef(pre+n),sb}
}
function makeAssets(sb){return{async upload(file){
  const ext=(file.name.split('.').pop()||'bin').toLowerCase().replace(/[^a-z0-9]/g,''),path=Date.now()+'-'+Math.random().toString(36).slice(2)+'.'+ext;
  const{error}=await sb.storage.from('media').upload(path,file,{contentType:file.type});if(error)throw error;
  return{url:sb.storage.from('media').getPublicUrl(path).data.publicUrl,contentType:file.type||'application/octet-stream'}}}}
const $=id=>document.getElementById(id);
const esc=s=>String(s==null?'':s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]));
let db,assets,me,U={},P={},N=[],D=[],RM={},V={t:'home'},TAB='fy',PT='p',M={},ready=false,RC={},RT={},PL={},VT={},PV={},LH=null,TWH={},VX=[];
const ME=()=>me&&U[me.id],nm=u=>U[u]?U[u].name:'알 수 없음',hd=u=>U[u]?U[u].handle:'unknown';
const VERIFIED=['happy_woozi','kookv_vote'];
const isAdm=()=>!!me&&me.id==='test';
const isV=u=>{if(!U[u])return false;const a=String(u).toLowerCase(),b=String(U[u].handle||'').toLowerCase();return VERIFIED.includes(a)||VERIFIED.includes(b)||VX.includes(a)||VX.includes(b)};
const vb=u=>isV(u)?`<svg class="vb" viewBox="0 0 22 22" role="img" aria-label="인증된 계정"><path d="M20.396 11c-.018-.646-.215-1.275-.57-1.816-.354-.54-.852-.972-1.438-1.246.223-.607.27-1.264.14-1.897-.131-.634-.437-1.218-.882-1.687-.47-.445-1.053-.75-1.687-.882-.633-.13-1.29-.083-1.897.14-.273-.587-.704-1.086-1.245-1.44S11.647 1.62 11 1.604c-.646.017-1.273.213-1.813.568s-.969.854-1.24 1.44c-.608-.223-1.267-.272-1.902-.14-.635.13-1.22.436-1.69.882-.445.47-.749 1.055-.878 1.688-.13.633-.08 1.29.144 1.896-.587.274-1.087.705-1.443 1.245-.356.54-.555 1.17-.574 1.817.02.647.218 1.276.574 1.817.356.54.856.972 1.443 1.245-.224.606-.274 1.263-.144 1.896.13.634.433 1.218.877 1.688.47.443 1.054.747 1.687.878.633.132 1.29.084 1.897-.136.274.586.705 1.084 1.246 1.439.54.354 1.17.551 1.816.569.647-.016 1.276-.213 1.817-.567s.972-.854 1.245-1.44c.604.239 1.266.296 1.903.164.636-.132 1.22-.447 1.68-.907.46-.46.776-1.044.908-1.681s.075-1.299-.165-1.903c.586-.274 1.084-.705 1.439-1.246.354-.54.551-1.17.569-1.816zM9.662 14.85l-3.429-3.428 1.293-1.302 2.072 2.072 4.4-4.794 1.347 1.246z"/></svg>`:'';
const hue=s=>[...String(s)].reduce((a,c)=>(a*31+c.charCodeAt(0))%360,7);
const av=(u,s)=>`<div class="av ${s||''}" style="background:hsl(${hue(u)} 55% 45%)" data-a="prof" data-id="${esc(u)}">${U[u]&&U[u].pfp?`<img src="${esc(U[u].pfp)}" alt="" style="width:100%;height:100%;border-radius:50%;object-fit:cover">`:esc((nm(u)||'?')[0])}</div>`;
const HLOGO=z=>`<svg width="${z}" height="${z}" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3.4" stroke-linecap="round"><path d="M5 4v16M19 4v16M5 12h14"/></svg>`;
const bn=u=>`<div class="bnr" style="background:hsl(${hue(u.handle||'')} 40% 35%)">${u.banner?`<img src="${esc(u.banner)}" alt="">`:''}</div>`;
const L=()=>Object.values(P).sort((a,b)=>b.ts-a.ts);
const ago=t=>{const s=(Date.now()-t)/1e3;return s<60?'방금':s<3600?Math.floor(s/60)+'분':s<86400?Math.floor(s/3600)+'시간':new Date(t).toLocaleDateString('ko-KR',{month:'short',day:'numeric'})};
const lk=t=>esc(t).replace(/(^|[^\w&가-힣])#([\w가-힣]+)/g,(m,p,v)=>/^\d+$/.test(v)?m:p+`<a data-a="tag" data-v="${v}">#${v}</a>`).replace(/(^|[^\w&])@(\w+)/g,'$1<a data-a="hdl" data-v="$2">@$2</a>');
const tagsOf=t=>[...String(t||'').matchAll(/(?:^|[^\w&가-힣])#([\w가-힣]+)/g)].map(m=>m[1].toLowerCase());
const byH=h=>Object.keys(U).find(k=>U[k].handle===h);
function idx(){RC={};RT={};PV={};for(const v of Object.values(VT)){const o=PV[v.post]||(PV[v.post]={c:[],n:0,mine:null});o.c[v.opt]=(o.c[v.opt]||0)+1;o.n++;if(me&&v.uid===me.id)o.mine=v.opt}for(const p of Object.values(P)){if(p.reply)RC[p.reply]=(RC[p.reply]||0)+1;const o=p.rt||p.quote;if(o)RT[o]=(RT[o]||0)+1}}
const TWRE=/https?:\/\/(?:www\.|mobile\.)?(?:twitter|x)\.com\/\w{1,15}\/status\/(\d+)\S*/g;
const noTw=t=>String(t||'').replace(TWRE,'').replace(/[ \t]+\n/g,'\n').trim();
const isDark=()=>{const r=document.documentElement;return r.dataset.theme==='dark'||(!r.dataset.theme&&matchMedia('(prefers-color-scheme:dark)').matches)};
const tweetHtml=p=>{const seen=new Set();return[...String(p.text||'').matchAll(TWRE)].filter(x=>!seen.has(x[1])&&seen.add(x[1])).slice(0,2).map(x=>`<div class="twe" data-tid="${x[1]}" style="min-height:${TWH[x[1]]||0}px"><a class="twf" href="${esc(x[0])}" target="_blank" rel="noopener">${esc(x[0])}</a></div>`).join('')};
let twP;const twLoad=()=>twP||(twP=new Promise((ok,no)=>{const s=document.createElement('script');s.src='https://platform.twitter.com/widgets.js';s.async=true;s.onload=()=>window.twttr&&window.twttr.ready?window.twttr.ready(ok):ok(window.twttr);s.onerror=()=>{twP=null;no()};document.head.appendChild(s)}));
function hydrate(){document.querySelectorAll('.twe:not([data-done])').forEach(el=>{el.dataset.done=1;const id=el.dataset.tid;twLoad().then(tw=>tw.widgets.createTweet(id,el,{theme:isDark()?'dark':'light',dnt:true,align:'center',conversation:'none'})).then(r=>{el.style.minHeight='';if(!r)return;const f=el.querySelector('.twf');f&&f.remove();TWH[id]=el.offsetHeight}).catch(()=>{el.style.minHeight=''})})}
const left=ms=>{const m=Math.max(1,Math.ceil(ms/6e4));return m<60?m+'분':m<1440?Math.ceil(m/60)+'시간':Math.ceil(m/1440)+'일'};
function pollHtml(p){const q=p.poll;if(!q||!q.opts)return'';const pv=PV[p.id]||{c:[],n:0,mine:null},ended=Date.now()>=q.end,show=ended||pv.mine!=null;
 return`<div class="poll">${q.opts.map((t,i)=>{const n=pv.c[i]||0,pc=pv.n?Math.round(n/pv.n*100):0;return show?`<div class="po${pv.mine===i?' me':''}"><div class="pbar" style="width:${pc}%"></div><span class="pt">${esc(t)}${pv.mine===i?' ✓':''}</span><span class="pp">${pc}%</span></div>`:`<button class="pob" data-a="vote" data-id="${p.id}:${i}">${esc(t)}</button>`}).join('')}<div class="mu pm">${pv.n}표 · ${ended?'투표 종료':left(q.end-Date.now())+' 남음'}</div></div>`}
function plEd(c){const p=PL[c],e=$('pl-'+c);if(!e)return;e.innerHTML=p?`<div class="pled">${p.opts.map((o,i)=>`<input class="i" data-pc="${c}" data-pi="${i}" maxlength="25" placeholder="선택 ${i+1}${i>1?' (선택)':''}" value="${esc(o)}">`).join('')}<div style="display:flex;gap:8px;align-items:center;flex-wrap:wrap">${p.opts.length<4?`<button class="btn ol" data-a="padd" data-id="${c}">+ 선택지 추가</button>`:''}<select data-pd="${c}">${[['1시간',36e5],['1일',864e5],['3일',2592e5],['7일',6048e5]].map(([n,v])=>`<option value="${v}" ${p.dur===v?'selected':''}>${n}</option>`).join('')}</select><button class="btn ol" style="margin-left:auto" data-a="pollt" data-id="${c}">투표 삭제</button></div></div>`:''}
function media(m){if(!m||!m.length)return'';
 const it=x=>x.v?`<video src="${esc(x.u)}" controls playsinline></video>`:`<img src="${esc(x.u)}" loading="lazy" alt="" draggable="false">`;
 if(m.length<=2)return`<div class="md ${m.length>1?'g2':''}">${m.map(it).join('')}</div>`;
 return`<div class="car" data-i="0"><div class="cs">${m.map(it).join('')}</div><div class="cn">1/${m.length}</div><button class="ca l" data-a="cgo" data-id="-1">‹</button><button class="ca r" data-a="cgo" data-id="1">›</button><div class="cd">${m.map((_,k)=>`<i class="${k?'':'on'}"></i>`).join('')}</div></div>`}
function card(p,emb){
 if(p.rt){const o=P[p.rt];return`<div class="rtl">🔁 ${esc(nm(p.uid))}님이 리포스트했어요${p.uid===me.id?` <span class="pn ${ME().pinned===p.id?'on':''}" data-a="pin" data-id="${p.id}" style="cursor:pointer" title="프로필에 고정">📌</span>`:''}</div>`+(o?card(o):'<div class="x">삭제된 게시물입니다</div>')}
 const me_=me.id,lkd=(p.likes||[]).includes(me_),rt=L().some(x=>x.rt===p.id&&x.uid===me_),bm=(ME().bookmarks||[]).includes(p.id);
 const par=p.reply&&P[p.reply]?`<div class="mu">↪ @${esc(hd(P[p.reply].uid))}님에게 보내는 답글</div>`:'';
 let q='';if(p.quote){const o=P[p.quote];q=o?`<div class="qt" data-a="open" data-id="${o.id}"><div class="nm">${av(o.uid,'sm')} <b>${esc(nm(o.uid))}</b>${vb(o.uid)} <span class="mu">@${esc(hd(o.uid))} · ${ago(o.ts)}</span></div><div class="tx">${lk(o.text)}</div>${media(o.media)}</div>`:'<div class="qt mu">삭제된 게시물입니다</div>'}
 if(emb)return`<div class="qt"><b>${esc(nm(p.uid))}</b>${vb(p.uid)} <span class="mu">@${esc(hd(p.uid))}</span><div class="tx">${lk(p.text)}</div></div>`;
 return`<article class="post" data-a="open" data-id="${p.id}">${av(p.uid)}<div class="pb"><div class="nm"><b data-a="prof" data-id="${esc(p.uid)}">${esc(nm(p.uid))}</b>${vb(p.uid)} <span class="mu">@${esc(hd(p.uid))} · ${ago(p.ts)}</span></div>${par}<div class="tx">${lk(noTw(p.text))}</div>${media(p.media)}${tweetHtml(p)}${pollHtml(p)}${q}
 <div class="act"><span data-a="reply" data-id="${p.id}">💬 ${RC[p.id]||''}</span><span class="r ${rt?'on':''}" data-a="rtm" data-id="${p.id}">🔁 ${RT[p.id]||''}</span><span class="l ${lkd?'on':''}" data-a="like" data-id="${p.id}">${lkd?'❤️':'🤍'} ${(p.likes||[]).length||''}</span><span class="b ${bm?'on':''}" data-a="bm" data-id="${p.id}">${bm?'🔖':'📑'}</span><span data-a="share" data-id="${p.id}">📤</span>${p.uid===me_?`<span class="pn ${ME().pinned===p.id?'on':''}" data-a="pin" data-id="${p.id}" title="프로필에 고정">📌</span><span data-a="del" data-id="${p.id}">🗑️</span>`:''}</div></div></article>`}
function cmp(c,ph,btn){return`<div class="cmp">${av(me.id)}<div class="cb"><textarea id="t-${c}" data-c="${c}" maxlength="280" placeholder="${ph}"></textarea><div class="pv" id="pv-${c}"></div><div id="pl-${c}"></div><div class="cr">${c==='new'?'<span data-a="pollt" data-id="new" title="투표" style="cursor:pointer;font-size:20px;margin-right:10px">📊</span>':''}${assets?`<label>📷<input type="file" hidden multiple accept="image/*,video/*" data-f="${c}"></label>`:'<span style="margin-right:auto"></span>'}<span class="mu" id="n-${c}">280</span><button class="btn ac" data-a="send" data-id="${c}">${btn}</button></div></div></div>`}
const hdr=(t,b)=>`<div class="hd">${b?'<span style="cursor:pointer" data-a="back">←</span>':''}${t}</div>`;
const tabs=(a,cur,act)=>`<div class="tabs">${a.map(x=>`<div class="${x[0]===cur?'on':''}" data-a="${act}" data-id="${x[0]}">${x[1]}</div>`).join('')}</div>`;
function userRow(u){const f=(ME().following||[]).includes(u);return`<div class="ur" data-a="prof" data-id="${esc(u)}">${av(u)}<div style="flex:1"><b>${esc(nm(u))}</b>${vb(u)}<div class="mu">@${esc(hd(u))}</div><div class="mu">${esc(U[u].bio||'')}</div></div>${u!==me.id?`<button class="btn ${f?'ol':''}" data-a="fol" data-id="${esc(u)}">${f?'팔로잉':'팔로우'}</button>`:''}</div>`}
function trends(){
  const cut=Date.now()-864e5,sc={},np={},stop=new Set(['그리고','그냥','진짜','너무','정말','오늘','내일','어제','이거','저거','그거','우리','나는','내가','하는','있는','없는','같은','그런','이런','the','and','you','that','this','with','for','are','was','have','but','not']);
  const norm=w=>{w=w.toLowerCase();if(w.length>=3)w=w.replace(/(에서|으로|하고|입니다|이다|은|는|이|가|을|를|에|의|도|로|과|와|만|요|다)$/,'');return w};
  for(const p of L()){
    if(p.rt||p.ts<cut)continue;
    const w=1+((p.likes||[]).length+(RC[p.id]||0)+(RT[p.id]||0))*.5,txt=p.text||'',seen=new Set();
    for(const m of txt.matchAll(/(?:^|\s)#([\w가-힣]+)/g))seen.add('#'+m[1].toLowerCase());
    const plain=txt.replace(/https?:\/\/\S+/g,' ').replace(/(?:^|\s)[#@][\w가-힣]+/g,' ');
    for(const m of plain.matchAll(/[\w가-힣]{2,}/g)){const k=norm(m[0]);if(k.length<2||/^\d+$/.test(k)||stop.has(k))continue;seen.add(k)}
    seen.forEach(k=>{sc[k]=(sc[k]||0)+w;np[k]=(np[k]||0)+1})
  }
  const t=Object.keys(sc).filter(k=>k[0]==='#'||np[k]>=2).sort((a,b)=>sc[b]-sc[a]).slice(0,6);
  return`<div class="box2"><h3>실시간 트렌드</h3>${t.length?t.map((x,i)=>`<div class="tr" data-a="${x[0]==='#'?'tag':'kw'}" data-v="${esc(x[0]==='#'?x.slice(1):x)}"><div class="mu">${i+1} · ${x[0]==='#'?'해시태그':'키워드'}</div><b>${esc(x)}</b><div class="mu">최근 24시간 게시물 ${np[x]}개</div></div>`).join(''):'<div class="x">최근 24시간 동안 겹치는 키워드가 아직 없어요</div>'}</div>`
}
function who(){const f=ME().following||[],l=Object.keys(U).filter(u=>u!==me.id&&!f.includes(u)).slice(0,4);return`<div class="box2"><h3>팔로우 추천</h3>${l.length?l.map(userRow).join(''):'<div class="x">추천할 계정이 없어요</div>'}</div>`}
const seen=()=>{try{return +localStorage.getItem('seen')||0}catch(e){return 0}};
const unread=()=>N.filter(n=>n.ts>seen()).length;
function shell(){const it=[['home','🏠','홈'],['explore','🔍','탐색'],['notifs','🔔','알림'],['msgs','✉️','쪽지'],['bm','🔖','북마크'],['me','👤','프로필']].concat(isAdm()?[['verify','✔️','인증 관리']]:[]);const u=unread();
 $('nav').innerHTML=`<div class="logo">${HLOGO(32)}</div>`+it.map(x=>`<a class="${V.t===x[0]||(x[0]==='me'&&V.t==='prof'&&V.u===me.id)?'on':''}" data-a="nav" data-id="${x[0]}">${x[1]} ${x[2]}${x[0]==='notifs'&&u?` <span class="dot">${u}</span>`:''}</a>`).join('')+`<a data-a="nav" data-id="home"><button class="btn ac" style="width:100%;padding:14px">게시하기</button></a><a data-a="theme">🌓 테마</a><a data-a="logout">🚪 로그아웃</a>`;
 $('bn').innerHTML=it.map(x=>`<a data-a="nav" data-id="${x[0]}">${x[1]}${x[0]==='notifs'&&u?`<span class="dot">${u}</span>`:''}</a>`).join('');
 $('side').innerHTML=(V.t==='explore'?'':trends())+who()}
function go(t,o){V=Object.assign({t},o||{});LH=null;scrollTo(0,0);let h='';
 document.body.classList.toggle('auth',t==='auth');if(t==='auth'){const su=V.m==='s';$('top').innerHTML=`<div style="padding:40px 24px;max-width:380px;margin:auto"><div style="text-align:center">${HLOGO(48)}</div><h2 style="text-align:center">${su?'계정 만들기':'지금 일어나는 일'}</h2>${tabs([['l','로그인'],['s','회원가입']],su?'s':'l','amode')}<div style="margin-top:14px"><input class="i" id="ai" placeholder="아이디 (영문/숫자/_)" maxlength="15" autocapitalize="none" autocomplete="off">${su?'<input class="i" id="an" placeholder="이름(닉네임)" maxlength="30">':''}<input class="i" id="ap" type="password" inputmode="numeric" maxlength="4" placeholder="핀번호 (숫자 4자리)" autocomplete="off"><button class="btn ac" style="width:100%;padding:12px;margin-top:8px" data-a="${su?'dosignup':'dologin'}">${su?'가입하기':'로그인'}</button><div id="ae" style="color:var(--rd);margin-top:8px"></div></div></div>`;$('list').innerHTML='';return}
 if(t==='setup')h=hdr('프로필을 만들어요')+`<div class="cb" style="padding:16px"><input class="i" id="sn" placeholder="이름" maxlength="30" value="${esc(me.name||'')}"><input class="i" id="sh" placeholder="아이디 (영문/숫자/_)" maxlength="15" value="${esc((me.name||'user').toLowerCase().replace(/[^a-z0-9_]/g,'')||'user'+Math.floor(Math.random()*999))}"><input class="i" id="sb" placeholder="소개" maxlength="100"><button class="btn ac" data-a="setup">시작하기</button><div id="se" style="color:var(--rd)"></div></div>`;
 else if(t==='edit'){const u=ME();h=hdr('프로필 수정',1)+`<div class="cb" style="padding:16px"><input class="i" id="sn" value="${esc(u.name)}" maxlength="30">${bn(u)}<div style="margin-top:-42px;padding-left:12px">${av(me.id,'big')}</div><div style="margin:8px 0;display:flex;gap:8px;flex-wrap:wrap">${assets?'<label class="btn ol">📷 프로필 사진 바꾸기<input type="file" hidden accept="image/*" data-pf="1"></label><label class="btn ol">🖼 배경 사진 바꾸기<input type="file" hidden accept="image/*" data-bf="1"></label>':''}</div><input class="i" id="sh" value="${esc(u.handle)}" disabled><input class="i" id="sb" value="${esc(u.bio||'')}" maxlength="100"><button class="btn ac" data-a="setup">저장</button> <button class="btn ol" data-a="logout">로그아웃</button><div id="se" style="color:var(--rd)"></div></div>`}
 else if(t==='home')h=hdr('홈')+tabs([['fy','추천'],['fl','팔로잉']],TAB,'tab')+cmp('new','무슨 일이 일어나고 있나요?','게시하기');
 else if(t==='explore')h=(V.prev?hdr('검색',1):'')+`<input class="i srch" id="q" placeholder="검색 (키워드, #해시태그, @계정)" value="${esc(V.q||'')}">`;
 else if(t==='notifs'){h=hdr('알림');try{localStorage.setItem('seen',Date.now())}catch(e){}}
 else if(t==='msgs')h=V.p?hdr(esc(nm(V.p))+vb(V.p),1):hdr('쪽지');
 else if(t==='verify')h=hdr('인증 관리',1)+(isAdm()?`<div class="cb" style="padding:16px"><div class="mu">파란 딱지를 줄 아이디를 적어주세요</div><input class="i" id="vi" placeholder="아이디 (@ 없이)" autocapitalize="none" autocomplete="off"><button class="btn ac" data-a="vadd">딱지 주기</button><div id="ve" style="color:var(--rd);margin-top:8px"></div></div>`:'')
 else if(t==='bm')h=hdr('북마크');
 else if(t==='flist')h=hdr(V.k==='f'?'팔로잉':'팔로워',1);
 else if(t==='post'){const p=P[V.id];h=hdr('게시물',1)+(p?cmp('r:'+V.id,'답글을 남겨보세요','답글'):'')}
 else if(t==='prof'){const u=U[V.u];if(!u){go('home');return}const fl=u.following||[],fr=Object.keys(U).filter(k=>(U[k].following||[]).includes(V.u)),f=(ME().following||[]).includes(V.u);
  h=hdr(esc(u.name)+vb(V.u),1)+bn(u)+`<div style="padding:16px"><div style="display:flex;justify-content:space-between;align-items:flex-end"><div style="margin-top:-52px">${av(V.u,'big')}</div><div style="display:flex;gap:8px">${V.u===me.id?'<button class="btn ol" data-a="edit">프로필 수정</button>':`<button class="btn ol" data-a="dm" data-id="${esc(V.u)}">✉️</button><button class="btn ${f?'ol':''}" data-a="fol" data-id="${esc(V.u)}">${f?'팔로잉':'팔로우'}</button>`}</div></div><h2 style="margin:8px 0 0">${esc(u.name)}${vb(V.u)}</h2><div class="mu">@${esc(u.handle)}</div><div class="tx">${lk(u.bio||'')}</div><div class="mu">📅 ${new Date(u.joined||Date.now()).toLocaleDateString('ko-KR')} 가입</div><div style="margin-top:6px"><a style="cursor:pointer" data-a="fl" data-id="f"><b>${fl.length}</b> <span class="mu">팔로잉</span></a> &nbsp; <a style="cursor:pointer" data-a="fl" data-id="r"><b>${fr.length}</b> <span class="mu">팔로워</span></a></div></div>`+tabs([['p','게시물'],['r','답글'],['m','미디어'],['l','좋아요']],PT,'ptab')}
 $('top').innerHTML=h;shell();paint();const q=$('q');if(q){q.oninput=()=>{V.q=q.value;paint()}}}
function markRead(){const me_=me.id,k=me_+'__'+V.p,lt=Math.max(0,...D.filter(d=>d.a===V.p&&d.b===me_).map(d=>d.ts));if(lt>(RM[k]||0)){RM[k]=lt;db.doc('dmread/'+k).set({ts:lt}).catch(console.error)}}
function paint(){if(!ready||!ME())return;const t=V.t,l=$('list');let h='';const me_=me.id;
 if(t==='home'){const f=ME().following||[];h=L().filter(p=>!p.reply&&(TAB==='fy'||p.uid===me_||f.includes(p.uid))).map(p=>card(p)).join('')||'<div class="emp">아직 게시물이 없어요. 첫 글을 써보세요!</div>'}
 else if(t==='explore'){const q=(V.q||'').trim().toLowerCase();if(!q)h=trends().replace('box2','box2" style="border:0')+who();else{const s=q.replace(/^[#@]/,'');const us=Object.keys(U).filter(u=>(U[u].name+U[u].handle).toLowerCase().includes(s));const ps=L().filter(p=>!p.rt&&(q[0]==='#'?tagsOf(p.text).includes(s):(p.text||'').toLowerCase().includes(q)));h=(q[0]==='#'?'':us.map(userRow).join(''))+ps.map(p=>card(p)).join('')||'<div class="emp">검색 결과가 없어요</div>'}}
 else if(t==='notifs'){const ic={like:'❤️ 님이 좋아요를 눌렀어요',rt:'🔁 님이 리포스트했어요',quote:'❝ 님이 인용했어요',reply:'💬 님이 답글을 남겼어요',follow:'👤 님이 팔로우했어요'};h=N.slice().sort((a,b)=>b.ts-a.ts).map(n=>{const p=P[n.post];return`<div class="ur" data-a="${n.post?'open':'prof'}" data-id="${esc(n.post||n.from)}">${av(n.from)}<div><div><b>${esc(nm(n.from))}</b>${vb(n.from)}${(ic[n.type]||'').replace(/^\S+/,'')} <span class="mu">${ago(n.ts)}</span></div>${p?`<div class="mu">${esc((p.text||'').slice(0,80))}</div>`:''}</div></div>`}).join('')||'<div class="emp">아직 알림이 없어요</div>'}
 else if(t==='msgs'){if(V.p){markRead();h=D.filter(d=>(d.a===me_&&d.b===V.p)||(d.a===V.p&&d.b===me_)).sort((a,b)=>a.ts-b.ts).map(d=>`<div class="bub ${d.a===me_?'me':''}">${esc(d.text)}</div>`+(d.a===me_?(((RM[V.p+'__'+me_]||0)>=d.ts)?'<div class="rs rd">읽음</div>':'<div class="rs">안 읽음</div>'):'')).join('')||'<div class="emp">첫 쪽지를 보내보세요</div>';h+=`<div class="cmp dmbar"><input class="i" id="dm" placeholder="메시지 입력..." style="margin:0"><button class="btn ac" data-a="dmsend">전송</button></div>`}else{const m={};D.filter(d=>d.a===me_||d.b===me_).sort((a,b)=>a.ts-b.ts).forEach(d=>m[d.a===me_?d.b:d.a]=d);h=Object.entries(m).sort((a,b)=>b[1].ts-a[1].ts).map(([u,d])=>`<div class="ur" data-a="dm" data-id="${esc(u)}">${av(u)}<div><b>${esc(nm(u))}</b>${vb(u)} <span class="mu">${ago(d.ts)}</span>${d.a!==me_&&d.ts>(RM[me_+'__'+u]||0)?' <span class="dot">●</span>':''}<div class="mu">${esc(d.text.slice(0,50))}</div></div></div>`).join('')+`<div class="x">새 대화 시작</div>`+Object.keys(U).filter(u=>u!==me_).map(userRow).join('')}}
 else if(t==='verify'){if(!isAdm())h='<div class="emp">권한이 없어요</div>';else{const row=(id,del)=>`<div class="ur" style="cursor:default">${U[id]?av(id):''}<div style="flex:1"><b>${esc(U[id]?nm(id):id)}</b>${vb(id)}<div class="mu">@${esc(id)}</div></div>${del?`<button class="btn ol" data-a="vdel" data-id="${esc(id)}">해제</button>`:'<span class="mu">기본</span>'}</div>`;h=VERIFIED.map(x=>row(x,0)).join('')+VX.map(x=>row(x,1)).join('')}}
 else if(t==='bm')h=(ME().bookmarks||[]).map(i=>P[i]).filter(Boolean).map(p=>card(p)).join('')||'<div class="emp">저장한 게시물이 없어요</div>';
 else if(t==='flist'){const u=U[V.u],a=V.k==='f'?(u.following||[]):Object.keys(U).filter(k=>(U[k].following||[]).includes(V.u));h=a.filter(k=>U[k]).map(userRow).join('')||'<div class="emp">아직 없어요</div>'}
 else if(t==='post'){const p=P[V.id];h=p?`<div style="border-bottom:1px solid var(--bd)">${card(p)}</div>`+L().filter(x=>x.reply===V.id).reverse().map(x=>card(x)).join(''):'<div class="emp">삭제된 게시물입니다</div>'}
 else if(t==='prof'){const u=V.u,a=L().filter(p=>{if(PT==='l')return(p.likes||[]).includes(u);if(p.uid!==u)return false;if(PT==='r')return!!p.reply;if(PT==='m')return(p.media||[]).length>0;return!p.reply});const pid=(U[u]||{}).pinned,pp=PT==='p'&&pid&&P[pid]&&P[pid].uid===u?P[pid]:null;h=(pp?'<div class="pnl">📌 고정된 게시물</div>'+card(pp):'')+a.filter(p=>!pp||p.id!==pp.id).map(p=>card(p)).join('')||'<div class="emp">아직 없어요</div>'}
 const dv=$('dm'),dval=dv?dv.value:'',dfoc=document.activeElement===dv;if(LH!==h){l.innerHTML=h;LH=h;hydrate();if(t==='msgs'&&V.p){const ni=$('dm');if(ni){ni.value=dval;if(dfoc)ni.focus()}window.scrollTo(0,document.body.scrollHeight)}}shell()}
function refresh(){if(!ready)return;if(!me){let s;try{s=JSON.parse(localStorage.getItem('acct'))}catch(e){}if(s&&U[s.id]&&U[s.id].pin===s.h)return enter(s.id,s.h);if(V.t!=='auth')go('auth');return}if(!ME())return;idx();paint()}
async function notify(to,type,post){if(to&&to!==me.id)await db.collection('notifs').add({to,from:me.id,type,post:post||'',ts:Date.now()})}
async function upd(path,d){try{await db.doc(path).update(d)}catch(e){console.error(e)}}
const tog=(a,x)=>(a||[]).includes(x)?a.filter(y=>y!==x):[...(a||[]),x];
function modal(h){$('modal').innerHTML=h?`<div class="ov" data-a="mclose"><div class="bx" data-a="noop">${h}</div></div>`:''}
const hs=async s=>[...new Uint8Array(await crypto.subtle.digest('SHA-256',new TextEncoder().encode('xk1:'+s)))].map(b=>b.toString(16).padStart(2,'0')).join('');
function enter(id,h){me={id};try{localStorage.setItem('acct',JSON.stringify({id,h}))}catch(e){}db.collection('notifs').where('to','==',id).onSnapshot(s=>{N=s.docs.map(d=>d.data());refresh()});const w=()=>U[id]?go('home'):setTimeout(w,100);w()}
const A={
 nav:id=>id==='me'?go('prof',{u:me.id}):go(id),back:()=>history.length>1&&V.prev?go(V.prev.t,V.prev):go('home'),
 tab:id=>{TAB=id;go('home')},ptab:id=>{PT=id;V.t==='prof'&&go('prof',{u:V.u})},mclose:()=>modal(''),noop:()=>{},vadd:async()=>{if(!isAdm())return;const e=$('ve'),raw=$('vi').value.trim().replace(/^@/,'').toLowerCase();if(!raw)return;const k=Object.keys(U).find(x=>x.toLowerCase()===raw||String(U[x].handle||'').toLowerCase()===raw);if(!k){e.textContent='그런 계정이 없어요';return}if(isV(k)){e.textContent='이미 인증된 계정이에요';return}const id=k.toLowerCase(),o=VX,n=[...VX,id];e.textContent='';$('vi').value='';VX=n;refresh();try{await db.doc('config/verified').set({ids:n})}catch(x){VX=o;refresh();e.textContent='저장하지 못했어요'}},
 vdel:async id=>{if(!isAdm())return;const o=VX,n=VX.filter(y=>y!==id);VX=n;refresh();try{await db.doc('config/verified').set({ids:n})}catch(x){VX=o;refresh();alert('저장하지 못했어요')}},
 pollt:id=>{if(PL[id])delete PL[id];else PL[id]={opts:['',''],dur:864e5};plEd(id)},padd:id=>{if(PL[id]&&PL[id].opts.length<4){PL[id].opts.push('');plEd(id)}},
 vote:async id=>{const[pid,i]=id.split(':'),p=P[pid];if(!p||!p.poll||Date.now()>=p.poll.end||+i>=p.poll.opts.length)return;if(PV[pid]&&PV[pid].mine!=null)return;const k=pid+'__'+me.id,v={post:pid,uid:me.id,opt:+i,ts:Date.now()};VT[k]=v;refresh();try{await db.doc('votes/'+k).set(v)}catch(e){delete VT[k];refresh();alert('투표하지 못했어요')}},
 cgo:(i,t)=>{const c=t.closest('.car').querySelector('.cs');c.scrollBy({left:+i*c.clientWidth,behavior:'smooth'})},
 open:id=>go('post',{id,prev:V}),prof:id=>go('prof',{u:id,prev:V}),fl:id=>go('flist',{u:V.u,k:id,prev:V}),edit:()=>go('edit',{prev:V}),
 hdl:(i,t)=>{const u=byH(t.dataset.v);u&&go('prof',{u})},tag:(i,t)=>go('explore',{q:'#'+t.dataset.v,prev:V}),
 kw:(i,t)=>go('explore',{q:t.dataset.v}),
 theme:()=>{const r=document.documentElement,d=r.dataset.theme==='dark'||(!r.dataset.theme&&matchMedia('(prefers-color-scheme:dark)').matches);r.dataset.theme=d?'light':'dark'},
 amode:id=>go('auth',{m:id}),logout:()=>{try{localStorage.removeItem('acct')}catch(e){}location.reload()},
 dologin:async()=>{const id=$('ai').value.trim().toLowerCase(),pin=$('ap').value,e=$('ae'),u=U[id];if(!/^\d{4}$/.test(pin)){e.textContent='핀번호는 숫자 4자리예요';return}const h=await hs(id+pin);if(!u||u.pin!==h){e.textContent='아이디 또는 핀번호가 맞지 않아요';return}enter(id,h)},
 dosignup:async()=>{const id=$('ai').value.trim().toLowerCase(),n=$('an').value.trim(),pin=$('ap').value,e=$('ae');if(!/^\w{1,15}$/.test(id)){e.textContent='아이디는 영문/숫자/_ 15자 이하예요';return}if(!/^\d{4}$/.test(pin)){e.textContent='핀번호는 숫자 4자리예요';return}if(U[id]||byH(id)){e.textContent='이미 사용 중인 아이디예요';return}const h=await hs(id+pin);await db.doc('users/'+id).set({name:n||id,handle:id,bio:'',pin:h,following:[],bookmarks:[],joined:Date.now()});enter(id,h)},
 like:async id=>{const p=P[id],on=!(p.likes||[]).includes(me.id);await upd('posts/'+id,{likes:tog(p.likes,me.id)});on&&notify(p.uid,'like',id)},
 bm:id=>upd('users/'+me.id,{bookmarks:tog(ME().bookmarks,id)}),
 share:async id=>{try{await navigator.clipboard.writeText(location.href.split('#')[0]);alert('링크를 복사했어요')}catch(e){alert('복사하지 못했어요')}},
 pin:async id=>{await upd('users/'+me.id,{pinned:ME().pinned===id?'':id})},
 del:async id=>{if(confirm('이 게시물을 삭제할까요?')){await db.doc('posts/'+id).delete();V.t==='post'&&go('home')}},
 fol:async id=>{const f=ME().following||[],on=!f.includes(id);await upd('users/'+me.id,{following:tog(f,id)});on&&notify(id,'follow')},
 dm:id=>go('msgs',{p:id,prev:V}),
 dmsend:async()=>{const i=$('dm'),t=i.value.trim();if(!t)return;i.value='';await db.collection('dms').add({a:me.id,b:V.p,text:t,ts:Date.now()})},
 reply:id=>{modal(card(P[id],1)+cmp('r:'+id,'답글을 남겨보세요','답글'));$('t-r:'+id).focus()},
 rtm:id=>{const mine=L().find(x=>x.rt===id&&x.uid===me.id);modal(`<div class="ur" data-a="dort" data-id="${id}">🔁 <b>${mine?'리포스트 취소':'리포스트'}</b></div><div class="ur" data-a="quote" data-id="${id}">❝ <b>인용하기</b></div>`)},
 dort:async id=>{modal('');const mine=L().find(x=>x.rt===id&&x.uid===me.id);if(mine)await db.doc('posts/'+mine.id).delete();else{await db.collection('posts').add({uid:me.id,rt:id,text:'',ts:Date.now(),likes:[]});notify(P[id].uid,'rt',id)}},
 quote:id=>{modal(cmp('q:'+id,'코멘트를 추가하세요','게시하기')+`<div style="padding:0 16px 16px">${card(P[id],1)}</div>`);$('t-q:'+id).focus()},
 setup:async()=>{const n=$('sn').value.trim(),h=$('sh').value.trim().replace(/^@/,''),b=$('sb').value.trim(),e=$('se');
  if(!n||!/^\w{1,15}$/.test(h)){e.textContent='이름과 영문/숫자/_ 아이디를 입력해요';return}
  const o=byH(h);if(o&&o!==me.id){e.textContent='이미 사용 중인 아이디예요';return}
  const u=ME();if(u){await upd('users/'+me.id,{name:n,handle:h,bio:b});go('prof',{u:me.id})}else{V.done=1;await db.doc('users/'+me.id).set({name:n,handle:h,bio:b,following:[],bookmarks:[],joined:Date.now()});go('home')}},
 send:async c=>{const ta=$('t-'+c),text=ta.value.trim(),m=M[c]||[],pl=PL[c],po=pl?pl.opts.map(x=>x.trim()).filter(Boolean):[];if(pl&&po.length<2){alert('투표 선택지를 2개 이상 입력해 주세요');return}if(!text&&!m.length&&!pl)return;const[k,id]=c.split(':');
  const d={uid:me.id,text,media:m,ts:Date.now(),likes:[]};if(k==='r')d.reply=id;if(k==='q')d.quote=id;if(pl)d.poll={opts:po,end:Date.now()+pl.dur};
  ta.value='';M[c]=[];$('pv-'+c).innerHTML='';delete PL[c];plEd(c);modal('');const r=await db.collection('posts').add(d);if(id&&P[id])notify(P[id].uid,k==='r'?'reply':'quote',r.id)}
};
document.addEventListener('click',e=>{const t=e.target.closest('[data-a]');if(!t)return;if(t.dataset.a==='open'&&e.target.closest('a,video,textarea'))return;const f=A[t.dataset.a];if(f){e.stopPropagation();f(t.dataset.id,t)}});
document.addEventListener('input',e=>{if(e.target.dataset.pc){const p=PL[e.target.dataset.pc];p&&(p.opts[+e.target.dataset.pi]=e.target.value)}const c=e.target.dataset.c;if(c){const n=$('n-'+c);n&&(n.textContent=280-e.target.value.length)}});
document.addEventListener('change',async e=>{if(e.target.dataset.pd){const p=PL[e.target.dataset.pd];p&&(p.dur=+e.target.value);return}if(e.target.dataset.bf){try{const r=await assets.upload(e.target.files[0]);await upd('users/'+me.id,{banner:r.url});go('edit')}catch(x){alert('업로드에 실패했어요')}return}if(e.target.dataset.pf){try{const r=await assets.upload(e.target.files[0]);await upd('users/'+me.id,{pfp:r.url});go('edit')}catch(x){alert('업로드에 실패했어요')}return}const c=e.target.dataset.f;if(!c)return;M[c]=M[c]||[];for(const f of [...e.target.files].slice(0,4-M[c].length)){try{const r=await assets.upload(f),v=r.contentType.startsWith('video');M[c].push({u:r.url,v:v?1:0});$('pv-'+c).insertAdjacentHTML('beforeend',v?`<video src="${esc(r.url)}" muted></video>`:`<img src="${esc(r.url)}" alt="">`)}catch(x){alert('업로드에 실패했어요')}}e.target.value=''});
document.addEventListener('scroll',e=>{const s=e.target;if(!s||!s.classList||!s.classList.contains('cs'))return;const c=s.parentNode,n=s.children.length,i=Math.round(s.scrollLeft/(s.clientWidth||1));if(+c.dataset.i===i)return;c.dataset.i=i;c.querySelector('.cn').textContent=(i+1)+'/'+n;c.querySelectorAll('.cd i').forEach((d,k)=>d.classList.toggle('on',k===i));c.classList.toggle('last',i===n-1)},true);
(async()=>{
 const to=setTimeout(()=>{if(!ready&&!window._cerr)$('list').innerHTML='<div class="emp">연결하지 못했어요. 잠시 뒤 새로고침해 주세요.</div>'},10000);
 try{db=makeDb(SUPABASE_URL,SUPABASE_KEY,'x_');assets=makeAssets(db.sb);db.collection('users').get().catch(e=>{window._cerr=1;$('list').innerHTML='<div class="emp">연결 오류: '+esc((e&&(e.message||e.code))||'알 수 없음')+'</div>'});
  db.collection('users').onSnapshot(s=>{U={};s.docs.forEach(d=>U[d.id]=d.data());ready=true;clearTimeout(to);refresh()});
  db.collection('posts').orderBy('ts','desc').limit(400).onSnapshot(s=>{P={};s.docs.forEach(d=>P[d.id]=Object.assign({id:d.id},d.data()));refresh()});
  
  db.collection('votes').onSnapshot(s=>{VT={};s.docs.forEach(d=>VT[d.id]=d.data());refresh()});
  db.collection('config').onSnapshot(s=>{VX=[];s.docs.forEach(d=>{if(d.id==='verified')VX=(d.data().ids||[]).map(x=>String(x).toLowerCase())});refresh()});
  db.collection('dms').orderBy('ts','desc').limit(600).onSnapshot(s=>{D=s.docs.map(d=>d.data());ready&&V.t==='msgs'&&refresh()});
  db.collection('dmread').onSnapshot(s=>{RM={};s.docs.forEach(d=>RM[d.id]=d.data().ts);ready&&V.t==='msgs'&&refresh()});
 }catch(e){console.error(e)}
})();
</script></body></html>
