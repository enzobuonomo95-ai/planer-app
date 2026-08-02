<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
  <title>Planner 2026 — Enzo</title>
  
  <!-- Configuración PWA / WebApp Mobile -->
  <meta name="theme-color" content="#1e293b">
  <meta name="apple-mobile-web-app-capable" content="yes">
  <meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
  <meta name="apple-mobile-web-app-title" content="Planner Enzo">
  
  <style>
    :root {
      --bg-primary: #0f172a;
      --bg-card: #1e293b;
      --accent: #3b82f6;
      --accent-success: #10b981;
      --text-main: #f8fafc;
      --text-muted: #94a3b8;
      --border: #334155;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; -webkit-tap-highlight-color: transparent; }
    body { background-color: var(--bg-primary); color: var(--text-main); padding-bottom: 90px; }

    /* Header */
    header { background: var(--bg-card); padding: 16px; position: sticky; top: 0; z-index: 100; border-bottom: 1px solid var(--border); display: flex; justify-content: space-between; align-items: center; }
    header h1 { font-size: 1.1rem; font-weight: 700; color: var(--text-main); }
    .badge { background: #1e3a8a; color: #93c5fd; font-size: 0.75rem; padding: 4px 8px; border-radius: 12px; font-weight: 600; }

    /* Nav Tabs */
    nav { position: fixed; bottom: 0; left: 0; right: 0; background: var(--bg-card); border-top: 1px solid var(--border); display: flex; justify-content: space-around; padding: 8px 0; z-index: 100; }
    .nav-btn { background: none; border: none; color: var(--text-muted); display: flex; flex-direction: column; align-items: center; font-size: 0.7rem; gap: 4px; width: 20%; cursor: pointer; }
    .nav-btn.active { color: var(--accent); font-weight: bold; }

    /* Container & Views */
    .container { padding: 16px; max-width: 600px; margin: 0 auto; }
    .view { display: none; }
    .view.active { display: block; }

    /* Cards & UI Elements */
    .card { background: var(--bg-card); border: 1px solid var(--border); border-radius: 12px; padding: 16px; margin-bottom: 16px; }
    .card-title { font-size: 1rem; font-weight: 600; margin-bottom: 12px; display: flex; justify-content: space-between; align-items: center; }
    
    /* Progress Bar */
    .progress-bar-bg { background: var(--border); height: 10px; border-radius: 5px; overflow: hidden; margin: 8px 0; }
    .progress-bar-fill { background: var(--accent-success); height: 100%; width: 0%; transition: width 0.3s ease; }

    /* Checkboxes & Lists */
    .checklist-item { display: flex; align-items: center; gap: 12px; padding: 8px 0; border-bottom: 1px solid rgba(255,255,255,0.05); }
    .checklist-item:last-child { border-bottom: none; }
    .checklist-item input[type="checkbox"] { width: 20px; height: 20px; accent-color: var(--accent); cursor: pointer; }

    /* Inputs & Buttons */
    input[type="text"], input[type="number"], select, textarea { width: 100%; background: var(--bg-primary); border: 1px solid var(--border); color: var(--text-main); padding: 10px; border-radius: 8px; margin-top: 4px; margin-bottom: 8px; outline: none; font-size: 0.9rem; }
    button.btn { background: var(--accent); color: white; border: none; padding: 10px 16px; border-radius: 8px; font-weight: 600; width: 100%; cursor: pointer; }
    button.btn:active { opacity: 0.8; }

    /* Custom Tables / Grids */
    .grid-2 { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; }

    /* Day Selector Bar */
    .day-selector { display: flex; gap: 4px; overflow-x: auto; padding-bottom: 8px; margin-bottom: 12px; }
    .day-btn { background: var(--bg-primary); border: 1px solid var(--border); color: var(--text-muted); padding: 8px 12px; border-radius: 8px; font-size: 0.8rem; font-weight: 600; cursor: pointer; white-space: nowrap; flex: 1; text-align: center; }
    .day-btn.active { background: var(--accent); color: white; border-color: var(--accent); }

    /* Hourly Schedule Rows */
    .schedule-row { display: flex; align-items: center; gap: 10px; margin-bottom: 6px; }
    .schedule-time { width: 50px; font-size: 0.8rem; font-weight: 700; color: var(--text-muted); text-align: right; }
    .schedule-row input { margin: 0; }
  </style>
</head>
<body>

  <header>
    <h1>Planner Personal 2026</h1>
    <span class="badge" id="saveStatus">Guardado local</span>
  </header>

  <main class="container">
    
    <!-- 1. PESTAÑA SEMANAL & HORARIO DIARIO -->
    <section id="tab-semanal" class="view active">
      <div class="card">
        <div class="card-title">🎯 Prioridades de la Semana</div>
        <input type="text" id="prio1" placeholder="1. Trabajo / Cliente clave..." onchange="saveData()">
        <input type="text" id="prio2" placeholder="2. Meta espiritual..." onchange="saveData()">
        <input type="text" id="prio3" placeholder="3. Hogar / Pareja..." onchange="saveData()">
      </div>

      <!-- HORARIO HORA POR HORA -->
      <div class="card">
        <div class="card-title">⏰ Planificación Horaria (08:00 a 00:00)</div>
        
        <!-- Selector de Días -->
        <div class="day-selector">
          <button class="day-btn active" onclick="selectScheduleDay('lun', this)">Lun</button>
          <button class="day-btn" onclick="selectScheduleDay('mar', this)">Mar</button>
          <button class="day-btn" onclick="selectScheduleDay('mie', this)">Mié</button>
          <button class="day-btn" onclick="selectScheduleDay('jue', this)">Jue</button>
          <button class="day-btn" onclick="selectScheduleDay('vie', this)">Vie</button>
          <button class="day-btn" onclick="selectScheduleDay('sab', this)">Sáb</button>
          <button class="day-btn" onclick="selectScheduleDay('dom', this)">Dom</button>
        </div>

        <!-- Grilla de Horarios -->
        <div id="scheduleGrid">
          <!-- Se genera dinámicamente con JS -->
        </div>
      </div>

      <div class="card">
        <div class="card-title">✅ Hábitos Diarios</div>
        <div class="checklist-item">
          <input type="checkbox" id="h1" onchange="saveData()">
          <label for="h1">Biblia (20 min)</label>
        </div>
        <div class="checklist-item">
          <input type="checkbox" id="h2" onchange="saveData()">
          <label for="h2">Oración diaria</label>
        </div>
        <div class="checklist-item">
          <input type="checkbox" id="h3" onchange="saveData()">
          <label for="h3">Agua suficiente (2-3L)</label>
        </div>
        <div class="checklist-item">
          <input type="checkbox" id="h4" onchange="saveData()">
          <label for="h4">Lectura de Crecimiento</label>
        </div>
        <div class="checklist-item">
          <input type="checkbox" id="h5" onchange="saveData()">
          <label for="h5">Menos uso de celular</label>
        </div>
        <div class="checklist-item">
          <input type="checkbox" id="h6" onchange="saveData()">
          <label for="h6">Dormir antes de 00:30</label>
        </div>
      </div>
    </section>

    <!-- 2. PESTAÑA COMERCIAL & RUTAS -->
    <section id="tab-comercial" class="view">
      <div class="card">
        <div class="card-title">📍 Plan de Recorrida Regional</div>
        <label style="font-size: 0.8rem; color: var(--text-muted);">Seleccionar Localidad:</label>
        <select id="localidadSelect" onchange="saveData()">
          <option value="trelew">Trelew</option>
          <option value="madryn">Puerto Madryn</option>
          <option value="rawson">Rawson</option>
          <option value="gaiman">Gaiman</option>
          <option value="dolavon">Dolavon</option>
        </select>
        
        <input type="text" id="zonaTarget" placeholder="Zona a recorrer / Objetivo del día..." onchange="saveData()">
        <textarea id="clientesPrioritarios" rows="3" placeholder="Clientes prioritarios a visitar..." onchange="saveData()"></textarea>
      </div>

      <div class="card">
        <div class="card-title">💼 Registro de Ventas Semanal</div>
        <div class="grid-2">
          <div>
            <label style="font-size: 0.8rem; color: var(--text-muted);">Objetivo ($):</label>
            <input type="number" id="metaVentas" placeholder="0" onchange="saveData()">
          </div>
          <div>
            <label style="font-size: 0.8rem; color: var(--text-muted);">Concretado ($):</label>
            <input type="number" id="realVentas" placeholder="0" onchange="saveData()">
          </div>
        </div>
      </div>
    </section>

    <!-- 3. PESTAÑA MINISTERIO (50H) -->
    <section id="tab-ministerio" class="view">
      <div class="card">
        <div class="card-title">
          <span>📖 Meta de Horas (50h)</span>
          <span id="horasText">0 / 50 hrs</span>
        </div>
        <div class="progress-bar-bg">
          <div class="progress-bar-fill" id="horasBar"></div>
        </div>
        <div class="grid-2" style="margin-top: 12px;">
          <button class="btn" onclick="addHoras(1)">+ 1 Hora</button>
          <button class="btn" style="background:#475569;" onclick="addHoras(-1)">- 1 Hora</button>
        </div>
      </div>

      <div class="card">
        <div class="card-title">📝 Revisitas & Interesados</div>
        <input type="text" id="newRevisita" placeholder="Nombre y tema de interés...">
        <button class="btn" onclick="addRevisita()">Agregar Revisita</button>
        <ul id="revisitaList" style="margin-top: 12px; list-style: none;"></ul>
      </div>
    </section>

    <!-- 4. PESTAÑA SALUD & GIMNASIO -->
    <section id="tab-salud" class="view">
      <div class="card">
        <div class="card-title">🏋️ Gym (Meta: 3 Días/Semana)</div>
        <div class="checklist-item">
          <input type="checkbox" id="gym1" onchange="saveData()">
          <label for="gym1">Sesión 1 Completa</label>
        </div>
        <div class="checklist-item">
          <input type="checkbox" id="gym2" onchange="saveData()">
          <label for="gym2">Sesión 2 Completa</label>
        </div>
        <div class="checklist-item">
          <input type="checkbox" id="gym3" onchange="saveData()">
          <label for="gym3">Sesión 3 Completa</label>
        </div>
      </div>

      <div class="card">
        <div class="card-title">💧 Control de Agua Diario</div>
        <div style="text-align: center; font-size: 1.5rem; font-weight: bold; margin: 10px 0;" id="aguaCount">0 / 8 Vasos</div>
        <div class="grid-2">
          <button class="btn" onclick="addAgua(1)">+ Vaso de Agua</button>
          <button class="btn" style="background:#475569;" onclick="addAgua(-1)">Reiniciar</button>
        </div>
      </div>
    </section>

    <!-- 5. PESTAÑA PAREJA & HOGAR -->
    <section id="tab-pareja" class="view">
      <div class="card">
        <div class="card-title">❤️ Estudio en Pareja (Martes)</div>
        <input type="text" id="estudioMartesTema" placeholder="Tema / Publicación a considerar..." onchange="saveData()">
        <textarea id="estudioMartesNotas" rows="3" placeholder="Puntos principales y aplicaciones..." onchange="saveData()"></textarea>
      </div>

      <div class="card">
        <div class="card-title">💡 Ideas de Citas & Salidas</div>
        <div class="checklist-item">
          <input type="checkbox" id="cita1" onchange="saveData()">
          <label for="cita1">Mate frente al mar (Playa Unión)</label>
        </div>
        <div class="checklist-item">
          <input type="checkbox" id="cita2" onchange="saveData()">
          <label for="cita2">Salida de Té en Gaiman</label>
        </div>
        <div class="checklist-item">
          <input type="checkbox" id="cita3" onchange="saveData()">
          <label for="cita3">Paseo / Cena en Puerto Madryn</label>
        </div>
        <div class="checklist-item">
          <input type="checkbox" id="cita4" onchange="saveData()">
          <label for="cita4">Cafecito en Trelew</label>
        </div>
      </div>
    </section>

  </main>

  <!-- Navegación Inferior Mobile -->
  <nav>
    <button class="nav-btn active" onclick="switchTab('tab-semanal', this)">
      <span>🗓️</span>Semanal
    </button>
    <button class="nav-btn" onclick="switchTab('tab-comercial', this)">
      <span>💼</span>Ventas
    </button>
    <button class="nav-btn" onclick="switchTab('tab-ministerio', this)">
      <span>📖</span>Ministerio
    </button>
    <button class="nav-btn" onclick="switchTab('tab-salud', this)">
      <span>🏋️</span>Salud
    </button>
    <button class="nav-btn" onclick="switchTab('tab-pareja', this)">
      <span>❤️</span>Pareja
    </button>
  </nav>

  <script>
    const hours = ['08:00', '09:00', '10:00', '11:00', '12:00', '13:00', '14:00', '15:00', '16:00', '17:00', '18:00', '19:00', '20:00', '21:00', '22:00', '23:00', '00:00'];
    let currentScheduleDay = 'lun';

    // Navegación por pestañas principales
    function switchTab(tabId, btn) {
      document.querySelectorAll('.view').forEach(v => v.classList.remove('active'));
      document.querySelectorAll('.nav-btn').forEach(b => b.classList.remove('active'));
      document.getElementById(tabId).classList.add('active');
      btn.classList.add('active');
    }

    // Estado global de datos
    let state = JSON.parse(localStorage.getItem('planner2026_data')) || {
      prioridades: ['', '', ''],
      habits: {},
      horasPredicacion: 0,
      revisitas: [],
      agua: 0,
      inputs: {},
      horarios: { lun:{}, mar:{}, mie:{}, jue:{}, vie:{}, sab:{}, dom:{} }
    };

    if(!state.horarios) {
      state.horarios = { lun:{}, mar:{}, mie:{}, jue:{}, vie:{}, sab:{}, dom:{} };
    }

    // Inicializar datos al cargar
    window.onload = function() {
      // Cargar checkboxes e inputs guardados
      document.querySelectorAll('input[type="checkbox"]').forEach(cb => {
        cb.checked = state.habits[cb.id] || false;
      });

      document.querySelectorAll('input[type="text"], input[type="number"], textarea, select').forEach(inp => {
        if(inp.id && state.inputs[inp.id]) inp.value = state.inputs[inp.id];
      });

      renderScheduleGrid();
      updateHorasUI();
      updateAguaUI();
      renderRevisitas();
    };

    // Cambiar día del Horario
    function selectScheduleDay(day, btn) {
      currentScheduleDay = day;
      document.querySelectorAll('.day-btn').forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
      renderScheduleGrid();
    }

    // Renderizar grilla de horarios
    function renderScheduleGrid() {
      const container = document.getElementById('scheduleGrid');
      container.innerHTML = '';

      hours.forEach(hr => {
        const val = (state.horarios[currentScheduleDay] && state.horarios[currentScheduleDay][hr]) || '';
        container.innerHTML += `
          <div class="schedule-row">
            <span class="schedule-time">${hr}</span>
            <input type="text" value="${val}" placeholder="Actividad..." onchange="updateScheduleHour('${hr}', this.value)">
          </div>
        `;
      });
    }

    // Guardar hora específica
    function updateScheduleHour(hr, value) {
      if(!state.horarios[currentScheduleDay]) state.horarios[currentScheduleDay] = {};
      state.horarios[currentScheduleDay][hr] = value;
      saveData();
    }

    // Guardado automático en localStorage
    function saveData() {
      document.querySelectorAll('input[type="checkbox"]').forEach(cb => {
        state.habits[cb.id] = cb.checked;
      });

      document.querySelectorAll('input[type="text"], input[type="number"], textarea, select').forEach(inp => {
        if(inp.id) state.inputs[inp.id] = inp.value;
      });

      localStorage.setItem('planner2026_data', JSON.stringify(state));
      
      const badge = document.getElementById('saveStatus');
      badge.textContent = "¡Guardado!";
      setTimeout(() => badge.textContent = "Guardado local", 1500);
    }

    // Ministerio (Horas)
    function addHoras(val) {
      state.horasPredicacion = Math.max(0, state.horasPredicacion + val);
      updateHorasUI();
      saveData();
    }

    function updateHorasUI() {
      document.getElementById('horasText').textContent = `${state.horasPredicacion} / 50 hrs`;
      const pct = Math.min(100, (state.horasPredicacion / 50) * 100);
      document.getElementById('horasBar').style.width = pct + '%';
    }

    // Revisitas
    function addRevisita() {
      const inp = document.getElementById('newRevisita');
      if(inp.value.trim() !== '') {
        state.revisitas.push(inp.value.trim());
        inp.value = '';
        renderRevisitas();
        saveData();
      }
    }

    function renderRevisitas() {
      const list = document.getElementById('revisitaList');
      list.innerHTML = '';
      state.revisitas.forEach((rev, idx) => {
        list.innerHTML += `<li style="padding: 6px 0; border-bottom: 1px solid var(--border); display: flex; justify-content: space-between;">
          <span>${rev}</span>
          <span style="color: #ef4444; cursor: pointer;" onclick="deleteRevisita(${idx})">✕</span>
        </li>`;
      });
    }

    function deleteRevisita(idx) {
      state.revisitas.splice(idx, 1);
      renderRevisitas();
      saveData();
    }

    // Control de Agua
    function addAgua(val) {
      if(val < 0) state.agua = 0;
      else state.agua = Math.min(8, state.agua + val);
      updateAguaUI();
      saveData();
    }

    function updateAguaUI() {
      document.getElementById('aguaCount').textContent = `${state.agua} / 8 Vasos`;
    }
  </script>
</body>
</html>
