# Team-chispitas
ENERGIA EOLICA

<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <img src="C:\Users\Sebas\Desktop\APRENDIZAJE.jpg" alt="energia eolica" width="300">
  <title>Calculadora de Energía Eólica – Colombia</title>

     <h1 class="text-center mb-4">Energía Eólica</h1>

    <section class="bg-white p-4 rounded shadow mb-5">
      <h2>¿Qué es la energía eólica?</h2>
      <p>
        La energía eólica es una fuente de energía renovable que utiliza la fuerza del viento para generar electricidad mediante aerogeneradores, permitiendo una energía limpia
        renovable sin perjudicar el ecosistema.
      </p>
      <p>
        unas de sus caracteristicas son:
      </p>
      <ul>
        <li>Reduce la dependencia de combustibles fósiles.</li>
        <li>Alta eficiencia en zonas con vientos constantes,(Peninsula de la guajira,San andres,Magdalena,Atlantico, entre otras)</li>
        <li>Compatible con usos agrícolas del suelo.</li>
      </ul>

       <h1>Energía Eólica</h1>
        <p>Una energia constante</p>
    </header>

    <section>
        <h2 class="funcion">Función</h2>
        <p>La energía eólica aprovecha la fuerza del viento para mover aerogeneradores que producen electricidad. Es una fuente renovable, limpia y con bajo impacto ambiental durante su operación.</p>

        <h2 class="caracteristicas">Características</h2>
        <ul>
            <li>Fuente inagotable mientras exista viento.</li>
            <li>No emite gases contaminantes.</li>
            <li>Requiere ubicaciones con vientos constantes.</li>
            <li>Instalación modular: parques eólicos grandes o turbinas individuales.</li>
        </ul>

        <h2 class="diferencias">¿Que la diferencia de otras energias?</h2>
        <p>A diferencia de la energía solar, que depende de la radiación del sol esta energia eolica funciona constantemente no necesariamente durante una parte del dia ya que la energia eólica depende de corrientes de aire. Comparada con la energía hidráulica, no requiere embalses ni grandes infraestructuras acuáticas.</p>
    </section>

      <img src="../Recursos/Imagenes_calculadora/Plantas_tropicales.jpg" alt="" class="bordes">

        
        <form action="" id="formulario">

          <h1>Calculadora</h1>
          <p>
            Conocer nuestra participacion en el consumo, nos ayudara a concientizarnos acerca del impacto que
            tenemos sobre nuestro medio al estar conectados a una fuente de energia 
          </p>
    </section>
  <!-- Bootstrap -->
  <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet" />
  <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>

  <!-- SweetAlert -->
  <script src="https://cdn.jsdelivr.net/npm/sweetalert2@11"></script>

  <!-- Estilos personalizados -->
  <style>
    :root {
      --bg: #1b45a9;
      --card: #111827;
      --muted: #517ab2;
      --text: #049dd4;
      --accent: #22d3ee;
      --accent-2: #a78bfa;
      --ring: rgba(34,211,238,.35);
      --ok: #34d399;
      --warn: #f59e0b;
      --err: #fb7185;
    }

    * { box-sizing: border-box; }
    body {
      margin: 0;
      background: radial-gradient(1200px 600px at 70% -150px, rgba(167,139,250,.15), transparent 60%),
                  radial-gradient(1200px 600px at -10% -200px, rgba(34,211,238,.12), transparent 60%), var(--bg);
      color: var(--text);
      font-family: system-ui, sans-serif;
    }

    header {
      background-color: #004d40;
      color: rgb(255, 56, 56);
      text-align: center;
      padding: 1rem;
    }

    .wrap {
      max-width: 1000px;
      margin: auto;
      padding: 2rem;
    }

    h1, h2 { color: var(--text); }

    .lead {
      color: var(--muted);
      margin-bottom: 1.5rem;
    }

    .card {
      background: var(--card);
      border: 1px solid rgba(255,255,255,.08);
      border-radius: 20px;
      padding: 18px;
      box-shadow: 0 10px 30px rgba(0,0,0,.25);
      margin-bottom: 2rem;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: .95rem;
      margin-bottom: 1rem;
    }

    th, td {
      padding: 10px;
      border-bottom: 1px dashed rgba(255,255,255,.08);
    }

    .pill {
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: #0b1220;
      padding: 10px 12px;
      border-radius: 14px;
      border: 1px solid rgba(255,255,255,.08);
      margin-top: 0.5rem;
    }

    .btn {
      border-radius: 12px;
      padding: 10px 14px;
      font-weight: bold;
      cursor: pointer;
    }

    .footer {
      text-align: center;
      padding: 1rem;
      font-size: .85rem;
      color: var(--muted);
    }

    .result {
      font-size: 1.2rem;
      font-weight: bold;
    }
  </style>
</head>
<body>

  <!-- Encabezado -->
  <header>
    <h1>Calculadora de Energía Eólica</h1>
    <p class="lead">Estima tu consumo y generación potencial en Colombia</p>
  </header>

  <div class="wrap">

    <!-- Sección de Consumo -->
    <section class="card">
      <h2>1) Consumo eléctrico (kWh)</h2>
      <p>Calcula tu consumo mensual</p>
      <table id="tabla-equipos">
        <thead>
          <tr>
            <th></th>
            <th>Potencia (W)</th>
            <th>Mensual</th>
            <th></th>
            <th>potencia kWh</th>
            <th></th>
          </tr>
        </thead>
        <tbody></tbody>
      </table>
      <button class="btn btn-outline-light" id="add-equipo">digite su consumo mensual en KWH</button>
      <button class="btn btn-danger" id="clear-equipos">Vaciar lista</button>

      <div class="pill"><span>gasto mensual</span><b id="consumo-total">0.00 kWh</b></div>
      <div class="pill"><span>Promedio diario</span><b id="consumo-diario">0.00 kWh/día</b></div>
    </section>

    <!-- Sección de Generación (Método simple) -->
    <section class="card">
      <h2>2) Generación eólica (simple)</h2>
      <div class="row row-cols-1 row-cols-md-2 g-2">
        <div><label>Potencia nominal (kW)</label><input id="potencia-nom" class="form-control" type="number" value="3.5" /></div>
        <div><label></label><input id="factor-cap" class="form-control" type="number" value="45" /></div>
        <div><label></label><input id="num-turb" class="form-control" type="number" value="1" /></div>
        <div><label></label><input id="dias-simples" class="form-control" type="number" value="30" /></div>
      </div>
      <div class="pill"><span>Energía estimada</span><b id="eolica-simple">0.00 kWh</b></div>
      <div class="pill"><span>Promedio diario</span><b id="eolica-simple-dia">0.00 kWh/día</b></div>
    </section>

    <!-- Comparador -->
    <section class="card">
      <h2>3) COMPARADOR NACIONAL</h2>
      <p>Compara tu consumo mensual respecto al consumo nacional</p>
      <label>Año 2015</label>
      <select id="selector-fuente" class="form-select">
        <option value="simple">Método simple</option>
      </select>
      <div class="pill">
        <span>Cobertura estimada</span>
        <b id="cobertura" class="result">0%</b>
      </div>
    </section>

    <section class="footer">
      <p>© 2025 - TEAM CHISPITAS</p>
    </section>
  </div>

  <!-- JavaScript -->
  <script>
    const tbody = document.querySelector('#tabla-equipos tbody');
    const consumoTotal = document.getElementById('consumo-total');
    const consumoDiario = document.getElementById('consumo-diario');

    function filaEquipo(data = { nombre: 'Equipo', potencia: 100, horas: 4, dias: 30 }) {
      const tr = document.createElement('tr');
      tr.innerHTML = \`

