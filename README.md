# cheerspick
랜덤 음식점 추천 웹앱 (영등포/동작/관악)
<!doctype html>
<html lang="ko">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>치얼스픽 CheersPick — 랜덤 음식 추천</title>
  <style>
    :root{
      --bg:#0d0f12; --card:#151922; --muted:#6b7280; --text:#e5e7eb; --accent:#8b5cf6; --accent-2:#22c55e; --danger:#ef4444; --ring:rgba(139,92,246,.35)
    }
    *{box-sizing:border-box}
    html,body{height:100%}
    body{margin:0;background:radial-gradient(1200px 600px at 100% -50%, rgba(34,197,94,.12), transparent 60%),
                   radial-gradient(900px 500px at -30% 10%, rgba(139,92,246,.18), transparent 60%), var(--bg);
         color:var(--text); font-family:ui-sans-serif,system-ui,Apple SD Gothic Neo,Noto Sans KR,Segoe UI,Roboto,Helvetica,Arial,"Apple Color Emoji","Segoe UI Emoji"}
    .container{max-width:980px;margin:32px auto;padding:0 16px}
    header{display:flex;gap:12px;align-items:center;justify-content:space-between;margin-bottom:18px}
    .logo{display:flex;gap:12px;align-items:center}
    .logo .mark{width:36px;height:36px;border-radius:12px;background:linear-gradient(135deg,var(--accent),#06b6d4);box-shadow:0 10px 30px rgba(139,92,246,.35)}
    h1{font-size:20px;margin:0 0 2px 0}
    .sub{font-size:12px;color:var(--muted)}

    .panel{background:rgba(255,255,255,.02);backdrop-filter:blur(6px);border:1px solid rgba(255,255,255,.06);
           border-radius:16px;padding:16px;margin:14px 0}
    .grid{display:grid;grid-template-columns:1fr;gap:12px}
    @media(min-width:740px){.grid{grid-template-columns:1fr 1fr 1fr}}

    label{display:block;font-size:12px;color:var(--muted);margin-bottom:6px}
    select, input[type="text"], button{width:100%;padding:12px 14px;border-radius:12px;border:1px solid rgba(255,255,255,.08);
      background:#0f131a;color:var(--text);outline:none}
    select:focus, input:focus{box-shadow:0 0 0 4px var(--ring)}
    .chips{display:flex;flex-wrap:wrap;gap:8px}
    .chip{padding:8px 12px;border-radius:9999px;border:1px solid rgba(255,255,255,.08);cursor:pointer;font-size:13px;user-select:none;background:#0f131a}
    .chip.active{background:linear-gradient(135deg,var(--accent),#06b6d4);border-color:transparent}

    .actions{display:flex;flex-wrap:wrap;gap:10px;margin-top:6px}
    .btn{flex:1 1 160px;display:inline-flex;align-items:center;justify-content:center;gap:8px;padding:12px 14px;border-radius:12px;border:1px solid rgba(255,255,255,.1);cursor:pointer;background:#0f131a}
    .btn.primary{background:linear-gradient(135deg,var(--accent),#06b6d4);border-color:transparent}
    .btn.success{background:linear-gradient(135deg,var(--accent-2),#06b6d4);border-color:transparent}
    .btn.danger{background:linear-gradient(135deg,var(--danger),#f59e0b)}

    .result{margin-top:16px}
    .card{position:relative;background:var(--card);border:1px solid rgba(255,255,255,.06);border-radius:18px;padding:16px;overflow:hidden}
    .badge{font-size:11px;color:#111;background:#a7f3d0;border-radius:9999px;padding:4px 8px;font-weight:700;margin-right:6px}
    .title{font-size:20px;font-weight:800;margin:8px 0 2px}
    .meta{font-size:12px;color:var(--muted)}
    .card .links{display:flex;gap:8px;margin-top:12px}
    .link-btn{flex:1 1 140px;text-align:center;text-decoration:none;color:var(--text);padding:10px 12px;border:1px solid rgba(255,255,255,.1);border-radius:12px;background:#0f131a}
    .link-btn:hover{opacity:.9}

    .empty{padding:12px;border:1px dashed rgba(255,255,255,.15);border-radius:12px;color:var(--muted);text-align:center}

    .small{font-size:12px;color:var(--muted);margin-top:8px}
    .right{margin-left:auto}

    /* Dialog */
    dialog{border:none;border-radius:16px;padding:0;max-width:520px;width:92vw;color:#0f172a}
    .dlg{padding:18px}
    .dlg header{padding:14px 18px;border-bottom:1px solid #e5e7eb}
    .dlg h3{margin:0;font-size:18px}
    .dlg .body{padding:18px;display:grid;gap:12px}
    .dlg .row{display:grid;gap:6px}
    .dlg footer{padding:14px 18px;border-top:1px solid #e5e7eb;display:flex;gap:10px;justify-content:flex-end}
    .dlg input, .dlg select{background:white;color:#111;border:1px solid #d1d5db}

    /* Tiny spin */
    .spin{display:inline-block;animation:spin 1s linear infinite}
    @keyframes spin{to{transform:rotate(360deg)}}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="logo">
        <div class="mark" aria-hidden="true"></div>
        <div>
          <h1>치얼스픽 CheersPick</h1>
          <div class="sub">영등포구 · 동작구 · 관악구 랜덤 음식점 추천</div>
        </div>
      </div>
      <button class="btn success" id="openManage">내 맛집 추가/관리</button>
    </header>

    <section class="panel">
      <div class="grid">
        <div>
          <label for="district">지역</label>
          <select id="district">
            <option value="영등포구">영등포구</option>
            <option value="동작구">동작구</option>
            <option value="관악구">관악구</option>
            <option value="any">전체에서 랜덤</option>
          </select>
        </div>
        <div>
          <label>카테고리 (복수 선택 가능)</label>
          <div class="chips" id="categoryChips"></div>
          <div class="small">원하는 카테고리만 눌러서 선택하세요. 선택이 없으면 전체에서 추천합니다.</div>
        </div>
        <div>
          <label>복불복 강도</label>
          <input type="range" id="chaos" min="0" max="100" value="30"/>
          <div class="small">낮음(정확히 필터 반영) ← <b id="chaosVal">30%</b> → 높음(조금 벗어나도 추천)</div>
        </div>
      </div>
      <div class="actions">
        <button class="btn primary" id="pickBtn">랜덤 추천하기 ✨</button>
        <button class="btn" id="rerollBtn" disabled>다시 뽑기</button>
        <button class="btn" id="copyBtn" disabled>가게명 복사</button>
      </div>
      <div class="result" id="result"></div>
    </section>

    <section class="panel">
      <details>
        <summary>설정 · 데이터 백업/복원</summary>
        <div class="grid" style="margin-top:12px">
          <div>
            <label>내 맛집 데이터 (JSON)</label>
            <textarea id="exportBox" rows="6" style="width:100%;padding:12px;border-radius:12px;background:#0f131a;border:1px solid rgba(255,255,255,.1);color:var(--text)"></textarea>
            <div class="actions">
              <button class="btn" id="exportBtn">내보내기</button>
              <button class="btn" id="importBtn">가져오기</button>
              <button class="btn danger" id="resetBtn">초기화</button>
            </div>
          </div>
        </div>
      </details>
    </section>

    <footer class="small">ⓒ 2025 치얼스픽 · 프론트엔드만으로 동작합니다. 데이터는 브라우저(LocalStorage)에 저장돼요.</footer>
  </div>

  <!-- 관리 다이얼로그 -->
  <dialog id="manageDlg">
    <div class="dlg">
      <header><h3>내 맛집 추가/관리</h3></header>
      <div class="body">
        <div class="row">
          <label>가게명</label>
          <input type="text" id="fName" placeholder="예) 고코 이자카야"/>
        </div>
        <div class="row">
          <label>지역</label>
          <select id="fDistrict">
            <option value="영등포구">영등포구</option>
            <option value="동작구">동작구</option>
            <option value="관악구">관악구</option>
          </select>
        </div>
        <div class="row">
          <label>카테고리</label>
          <select id="fCategory"></select>
        </div>
        <div class="row">
          <label>네이버 맵/검색 URL (선택)</label>
          <input type="text" id="fLink" placeholder="없으면 자동 생성됩니다"/>
        </div>
        <div class="row">
          <button class="btn success" id="addPlace">추가</button>
        </div>
        <div class="row">
          <label>내 목록</label>
          <div id="myList"></div>
        </div>
      </div>
      <footer>
        <button class="btn" id="closeDlg">닫기</button>
      </footer>
    </div>
  </dialog>

  <script>
    // --- 초기 카테고리 & 샘플 데이터 ---
    const CATEGORIES = [
      "회", "고기", "곱창", "라멘", "치킨·피자", "면", "밥", "카페·디저트"
    ];

    const SAMPLE = [
      // 영등포구
      {name:"고코 이자카야", district:"영등포구", category:"고기", link:"https://map.naver.com/p/search/%EA%B3%A0%EC%BD%94%20%EC%9D%B4%EC%9E%90%EC%B9%B4%EC%95%BC"},
      {name:"노량진 수산시장 (모둠회)", district:"동작구", category:"회", link:"https://map.naver.com/p/search/%EB%85%B8%EB%9F%89%EC%A7%84%20%EC%88%98%EC%82%B0%EC%8B%9C%EC%9E%A5"},
      {name:"장림순대국", district:"영등포구", category:"밥", link:"https://map.naver.com/p/search/%EC%98%81%EB%93%B1%ED%8F%AC%EA%B5%AC%20%EC%88%9C%EB%8C%80%EA%B5%AD"},
      {name:"화곡곱창 영등포점", district:"영등포구", category:"곱창", link:"https://map.naver.com/p/search/%ED%99%94%EA%B3%A1%EA%B3%B1%EC%B0%BD%20%EC%98%81%EB%93%B1%ED%8F%AC"},
      {name:"멘야하나비 신림", district:"관악구", category:"라멘", link:"https://map.naver.com/p/search/%EB%A9%98%EC%95%BC%ED%95%98%EB%82%98%EB%B9%84%20%EC%8B%A0%EB%A6%BC"},
      {name:"반미362 신대방삼거리", district:"동작구", category:"면", link:"https://map.naver.com/p/search/%EB%B0%98%EB%AF%B8362%20%EC%8B%A0%EB%8C%80%EB%B0%A9%EC%82%BC%EA%B1%B0%EB%A6%AC"},
      {name:"파파존스 신대방", district:"동작구", category:"치킨·피자", link:"https://map.naver.com/p/search/%ED%8C%8C%ED%8C%8C%EC%A1%B4%EC%8A%A4%20%EC%8B%A0%EB%8C%80%EB%B0%A9"},
      {name:"을밀대 영등포", district:"영등포구", category:"면", link:"https://map.naver.com/p/search/%EC%9D%84%EB%B0%80%EB%8C%80%20%EC%98%81%EB%93%B1%ED%8F%AC"},
      {name:"봉추찜닭 보라매", district:"동작구", category:"밥", link:"https://map.naver.com/p/search/%EB%B4%89%EC%B6%94%EC%B0%9C%EB%8B%AD%20%EB%B3%B4%EB%9D%BC%EB%A7%A4"},
      {name:"교촌치킨 신림", district:"관악구", category:"치킨·피자", link:"https://map.naver.com/p/search/%EA%B5%90%EC%B4%8C%EC%B9%98%ED%82%A8%20%EC%8B%A0%EB%A6%BC"},
      {name:"신림 순대타운", district:"관악구", category:"밥", link:"https://map.naver.com/p/search/%EC%8B%A0%EB%A6%BC%20%EC%88%9C%EB%8C%80%ED%83%80%EC%9A%B4"},
      {name:"한성돈까스 신림", district:"관악구", category:"밥", link:"https://map.naver.com/p/search/%ED%95%9C%EC%84%B1%EB%8F%88%EA%B9%8C%EC%8A%A4%20%EC%8B%A0%EB%A6%BC"}
    ];

    // --- 상태 관리 ---
    const $ = (q)=>document.querySelector(q);
    const $$ = (q)=>document.querySelectorAll(q);
    const storeKey = 'cheerspick:v1';

    const state = {
      places: [],
      selectedCategories: new Set(),
      lastPick: null
    };

    function load(){
      try{
        const raw = localStorage.getItem(storeKey);
        if(raw){ state.places = JSON.parse(raw); }
        else { state.places = SAMPLE; save(); }
      }catch(e){ state.places = SAMPLE; save(); }
    }
    function save(){ localStorage.setItem(storeKey, JSON.stringify(state.places)); }

    // --- UI 초기화 ---
    function initCategories(){
      const wrap = $('#categoryChips');
      wrap.innerHTML = '';
      CATEGORIES.forEach(cat=>{
        const c = document.createElement('button');
        c.type='button'; c.className='chip'; c.textContent = cat; c.dataset.cat=cat;
        c.addEventListener('click',()=>{
          if(state.selectedCategories.has(cat)) state.selectedCategories.delete(cat)
          else state.selectedCategories.add(cat);
          c.classList.toggle('active');
        });
        wrap.appendChild(c);
      });
      const fCat = $('#fCategory');
      fCat.innerHTML = CATEGORIES.map(v=>`<option value="${v}">${v}</option>`).join('');
    }

    function renderResult(place){
      const box = $('#result');
      if(!place){
        box.innerHTML = `<div class="empty">조건에 맞는 후보가 없어요. 카테고리를 풀거나, <b>내 맛집 추가</b>로 목록을 늘려보세요.</div>`
        return;
      }
      const url = place.link && place.link.trim() ? place.link : makeNaverSearch(place.name);
      box.innerHTML = `
        <div class="card">
          <span class="badge">오늘의 픽</span>
          <div class="title">${escapeHtml(place.name)}</div>
          <div class="meta">${place.district} · ${place.category}</div>
          <div class="links">
            <a class="link-btn" target="_blank" rel="noopener" href="${url}">네이버 리뷰 보기</a>
            <a class="link-btn" target="_blank" rel="noopener" href="${makeNaverMap(place.name)}">네이버 지도 검색</a>
          </div>
        </div>`;
      $('#rerollBtn').disabled = false;
      $('#copyBtn').disabled = false;
      state.lastPick = place;
    }

    function makeNaverSearch(q){
      return `https://m.search.naver.com/search.naver?query=${encodeURIComponent(q + ' 리뷰')}`
    }
    function makeNaverMap(q){
      return `https://map.naver.com/p/search/${encodeURIComponent(q)}`
    }

    function pickRandom(){
      const district = $('#district').value;
      const cats = Array.from(state.selectedCategories);
      const chaos = +$('#chaos').value; // 0 ~ 100

      let pool = state.places.slice();
      if(district !== 'any') pool = pool.filter(p=>p.district===district);
      if(cats.length){ pool = pool.filter(p=>cats.includes(p.category)); }

      // 혼돈(chaos): 일부는 필터를 살짝 무시하고 전체에서 섞기
      if(chaos>0){
        const spill = state.places.filter(p=>
          (district==='any' || p.district===district) &&
          (!cats.length || !cats.includes(p.category))
        );
        const spillTake = Math.round(spill.length * (chaos/200)); // 최대 50%까지 유입
        pool = pool.concat(pickMany(spill, spillTake));
      }

      if(pool.length===0){ renderResult(null); return; }
      const pick = pool[Math.floor(Math.random()*pool.length)];
      renderResult(pick);
    }

    function pickMany(arr, n){
      const a = arr.slice(); const res=[]; n=Math.min(n,a.length);
      for(let i=0;i<n;i++){ res.push(a.splice(Math.floor(Math.random()*a.length),1)[0]); }
      return res;
    }

    function escapeHtml(s){
      return s.replace(/[&<>"']/g, m=>({"&":"&amp;","<":"&lt;",">":"&gt;","\"":"&quot;","'":"&#39;"}[m]));
    }

    // --- 관리 다이얼로그 ---
    function openManage(){ $('#manageDlg').showModal(); renderMyList(); }
    function closeManage(){ $('#manageDlg').close(); }

    function addPlace(){
      const name=$('#fName').value.trim();
      const district=$('#fDistrict').value;
      const category=$('#fCategory').value;
      let link=$('#fLink').value.trim();
      if(!name){ alert('가게명을 입력하세요'); return; }
      if(!link) link = makeNaverMap(name);
      state.places.push({name, district, category, link});
      save();
      $('#fName').value=''; $('#fLink').value='';
      renderMyList();
    }

    function removePlace(idx){
      if(!confirm('삭제할까요?')) return;
      state.places.splice(idx,1); save(); renderMyList();
    }

    function renderMyList(){
      const wrap = $('#myList');
      if(state.places.length===0){ wrap.innerHTML='<div class="small">아직 항목이 없어요.</div>'; return; }
      wrap.innerHTML = state.places.map((p,i)=>`
        <div style="display:flex;gap:8px;align-items:center;justify-content:space-between;padding:8px 0;border-bottom:1px solid #e5e7eb">
          <div>
            <div style="font-weight:700">${escapeHtml(p.name)}</div>
            <div style="font-size:12px;color:#6b7280">${p.district} · ${p.category}</div>
          </div>
          <div style="display:flex;gap:8px">
            <a href="${p.link||makeNaverMap(p.name)}" target="_blank" rel="noopener" style="font-size:12px">열기</a>
            <button class="btn danger" style="padding:6px 10px;border-radius:8px" onclick="removePlace(${i})">삭제</button>
          </div>
        </div>`).join('');
    }

    // --- 내보내기/가져오기/초기화 ---
    function exportData(){ $('#exportBox').value = JSON.stringify(state.places, null, 2); }
    function importData(){
      try{
        const data = JSON.parse($('#exportBox').value);
        if(!Array.isArray(data)) throw new Error('형식 오류');
        state.places = data; save(); renderMyList(); alert('가져오기 완료');
      }catch(e){ alert('JSON 형식이 올바르지 않습니다.'); }
    }
    function resetData(){ if(confirm('모든 데이터를 초기화하고 샘플로 되돌릴까요?')){ state.places = SAMPLE.slice(); save(); renderMyList(); }}

    // --- 클립보드 ---
    async function copyName(){
      if(!state.lastPick) return;
      try{ await navigator.clipboard.writeText(state.lastPick.name); $('#copyBtn').textContent='복사 완료!'; setTimeout(()=>$('#copyBtn').textContent='가게명 복사',1200); }catch(e){ alert('복사 실패. 수동으로 복사하세요.'); }
    }

    // --- 이벤트 바인딩 ---
    function bind(){
      $('#pickBtn').addEventListener('click',()=>{ animatePick(); pickRandom(); });
      $('#rerollBtn').addEventListener('click',()=>{ animatePick(); pickRandom(); });
      $('#copyBtn').addEventListener('click',copyName);
      $('#chaos').addEventListener('input', e=> $('#chaosVal').textContent = e.target.value+'%');
      $('#openManage').addEventListener('click',openManage);
      $('#closeDlg').addEventListener('click',closeManage);
      $('#addPlace').addEventListener('click',addPlace);
      $('#exportBtn').addEventListener('click',exportData);
      $('#importBtn').addEventListener('click',importData);
      $('#resetBtn').addEventListener('click',resetData);
    }

    function animatePick(){
      const btn = $('#pickBtn');
      const prev = btn.innerHTML; btn.innerHTML = '<span class="spin">🎲</span> 뽑는 중...';
      btn.disabled = true; setTimeout(()=>{ btn.innerHTML = prev; btn.disabled=false; }, 450);
    }

    // --- 시작 ---
    load();
    initCategories();
    bind();
  </script>
</body>
</html>
