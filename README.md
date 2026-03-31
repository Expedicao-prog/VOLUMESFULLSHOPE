# VOLUMESFULLSHOPE
SISTEMA CONFERENCIA VOLUMES
<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8" />
  <meta
    name="viewport"
    content="width=device-width, initial-scale=1, viewport-fit=cover"
  />
  <title>Verificador de Etiquetas Shopee</title>

  <!-- PDF.js -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.min.js"></script>

  <style>
    :root {
      --bg: #0b1220;
      --card: #121b2f;
      --card-2: #18243d;
      --text: #eaf2ff;
      --muted: #9fb0d0;
      --line: rgba(255,255,255,0.08);
      --primary: #ff8a00;
      --primary-2: #ff6a00;
      --ok: #22c55e;
      --warn: #f59e0b;
      --err: #ef4444;
      --chip: rgba(255,255,255,0.06);
      --shadow: 0 10px 30px rgba(0,0,0,0.35);
      --radius: 18px;
    }

    * { box-sizing: border-box; }
    html, body {
      margin: 0;
      padding: 0;
      background:
        radial-gradient(1200px 600px at 20% -10%, rgba(255,138,0,0.08), transparent 45%),
        radial-gradient(1000px 500px at 100% 0%, rgba(66,153,225,0.08), transparent 40%),
        var(--bg);
      color: var(--text);
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, Segoe UI, Roboto, Arial, sans-serif;
      min-height: 100%;
    }

    .wrap {
      max-width: 980px;
      margin: 0 auto;
      padding: 18px 14px 28px;
    }

    .header {
      display: flex;
      align-items: center;
      gap: 14px;
      margin-bottom: 18px;
    }

    .logo {
      width: 52px;
      height: 52px;
      border-radius: 16px;
      background: linear-gradient(135deg, var(--primary), var(--primary-2));
      display: grid;
      place-items: center;
      font-size: 26px;
      box-shadow: var(--shadow);
      flex: 0 0 auto;
    }

    .title h1 {
      margin: 0;
      font-size: 1.35rem;
      line-height: 1.1;
      font-weight: 800;
      letter-spacing: -0.02em;
    }

    .title p {
      margin: 4px 0 0;
      color: var(--muted);
      font-size: 0.95rem;
    }

    .grid {
      display: grid;
      grid-template-columns: 1fr;
      gap: 16px;
    }

    @media (min-width: 880px) {
      .grid {
        grid-template-columns: 1.1fr 0.9fr;
      }
    }

    .card {
      background: linear-gradient(180deg, rgba(255,255,255,0.02), transparent 30%), var(--card);
      border: 1px solid var(--line);
      border-radius: var(--radius);
      padding: 16px;
      box-shadow: var(--shadow);
    }

    .card h2 {
      margin: 0 0 14px;
      font-size: 1.05rem;
      display: flex;
      align-items: center;
      gap: 10px;
      letter-spacing: -0.01em;
    }

    .muted {
      color: var(--muted);
      font-size: 0.95rem;
    }

    .row {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
      align-items: center;
    }

    .btn {
      border: 0;
      border-radius: 14px;
      padding: 14px 18px;
      font-size: 1rem;
      font-weight: 700;
      cursor: pointer;
      color: white;
      background: linear-gradient(135deg, var(--primary), var(--primary-2));
      box-shadow: var(--shadow);
      transition: transform .08s ease, filter .2s ease;
    }

    .btn:hover { filter: brightness(1.05); }
    .btn:active { transform: translateY(1px) scale(.99); }

    .btn.secondary {
      background: var(--chip);
      color: var(--text);
      border: 1px solid var(--line);
      box-shadow: none;
    }

    .btn.ghost {
      background: transparent;
      border: 1px solid var(--line);
      box-shadow: none;
      color: var(--muted);
    }

    .file-wrap {
      width: 100%;
      background: var(--card-2);
      border: 1px dashed rgba(255,255,255,0.14);
      border-radius: 16px;
      padding: 14px;
    }

    input[type="file"] {
      width: 100%;
      color: var(--muted);
      background: transparent;
      border: 0;
      font-size: 0.95rem;
    }

    .chip-row {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 12px;
    }

    .chip {
      background: var(--chip);
      border: 1px solid var(--line);
      color: var(--text);
      border-radius: 999px;
      padding: 8px 12px;
      font-size: 0.9rem;
    }

    .stat-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0,1fr));
      gap: 12px;
      margin-top: 12px;
    }

    @media (min-width: 520px) {
      .stat-grid {
        grid-template-columns: repeat(4, minmax(0,1fr));
      }
    }

    .stat {
      background: var(--card-2);
      border: 1px solid var(--line);
      border-radius: 16px;
      padding: 14px;
    }

    .stat .label {
      color: var(--muted);
      font-size: 0.85rem;
      margin-bottom: 8px;
    }

    .stat .value {
      font-size: 1.55rem;
      font-weight: 800;
      letter-spacing: -0.02em;
    }

    .progress-wrap {
      margin-top: 10px;
      background: rgba(255,255,255,0.06);
      border-radius: 999px;
      overflow: hidden;
      height: 12px;
      border: 1px solid var(--line);
    }

    .progress-bar {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, var(--ok), #4ade80);
      transition: width .25s ease;
    }

    .scan-box {
      display: grid;
      grid-template-columns: 1fr auto;
      gap: 10px;
      align-items: stretch;
    }

    @media (max-width: 540px) {
      .scan-box {
        grid-template-columns: 1fr;
      }
    }

    .scan-input {
      width: 100%;
      min-height: 56px;
      border-radius: 16px;
      border: 1px solid var(--line);
      background: #0e1627;
      color: white;
      font-size: 1.08rem;
      padding: 14px 16px;
      outline: none;
      box-shadow: inset 0 0 0 1px rgba(255,255,255,0.01);
    }

    .scan-input:focus {
      border-color: rgba(255,138,0,0.6);
      box-shadow: 0 0 0 3px rgba(255,138,0,0.12);
    }

    .status {
      margin-top: 14px;
      padding: 14px;
      border-radius: 16px;
      border: 1px solid var(--line);
      background: var(--card-2);
      min-height: 74px;
      display: flex;
      align-items: center;
      gap: 12px;
      font-size: 1rem;
      line-height: 1.35;
    }

    .status.ok { border-color: rgba(34,197,94,0.35); background: rgba(34,197,94,0.10); }
    .status.warn { border-color: rgba(245,158,11,0.35); background: rgba(245,158,11,0.10); }
    .status.err { border-color: rgba(239,68,68,0.35); background: rgba(239,68,68,0.10); }

    .badge {
      min-width: 44px;
      height: 44px;
      border-radius: 14px;
      display: grid;
      place-items: center;
      font-size: 1.25rem;
      font-weight: 800;
      flex: 0 0 auto;
      background: rgba(255,255,255,0.08);
    }

    .history {
      margin-top: 14px;
      display: grid;
      gap: 10px;
      max-height: 360px;
      overflow: auto;
      padding-right: 2px;
    }

    .history-item {
      border-radius: 16px;
      padding: 12px 14px;
      border: 1px solid var(--line);
      background: var(--card-2);
      display: flex;
      justify-content: space-between;
      gap: 10px;
      align-items: center;
    }

    .history-item.ok { border-color: rgba(34,197,94,0.35); background: rgba(34,197,94,0.08); }
    .history-item.warn { border-color: rgba(245,158,11,0.35); background: rgba(245,158,11,0.08); }
    .history-item.err { border-color: rgba(239,68,68,0.35); background: rgba(239,68,68,0.08); }

    .history-main {
      min-width: 0;
    }

    .history-title {
      font-size: 0.95rem;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.02em;
      margin-bottom: 4px;
    }

    .history-code {
      font-size: 1rem;
      font-weight: 700;
      word-break: break-all;
    }

    .history-right {
      text-align: right;
      flex: 0 0 auto;
      font-size: 0.88rem;
      color: var(--muted);
    }

    .list-box {
      margin-top: 14px;
      background: var(--card-2);
      border: 1px solid var(--line);
      border-radius: 16px;
      padding: 12px;
      max-height: 280px;
      overflow: auto;
    }

    .list-item {
      padding: 10px 12px;
      border-radius: 12px;
      background: rgba(255,255,255,0.03);
      border: 1px solid rgba(255,255,255,0.04);
      margin-bottom: 8px;
      font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
      font-size: 0.95rem;
    }

    .footer-note {
      margin-top: 18px;
      color: var(--muted);
      font-size: 0.9rem;
      text-align: center;
      opacity: 0.95;
    }

    .small {
      font-size: 0.88rem;
      color: var(--muted);
    }

    .danger {
      color: #fecaca;
    }

    .sr-only {
      position: absolute !important;
      width: 1px; height: 1px;
      padding: 0; margin: -1px;
      overflow: hidden; clip: rect(0,0,0,0);
      white-space: nowrap; border: 0;
    }
  </style>
</head>
<body>
  <div class="wrap">
    <div class="header">
      <div class="logo">📦</div>
      <div class="title">
        <h1>Verificador de Etiquetas Shopee</h1>
        <p>Importe até 10 PDFs e confira os volumes por leitura do código da caixa</p>
      </div>
    </div>

    <div class="grid">
      <!-- Coluna esquerda -->
      <div class="card">
        <h2>📄 Importar PDFs</h2>

        <div class="file-wrap">
          <input id="pdfInput" type="file" multiple accept="application/pdf" />
          <div class="small" style="margin-top: 8px;">
            Dica: selecione todos os PDFs de uma vez (máximo de 10 arquivos).
          </div>
        </div>

        <div class="row" style="margin-top: 14px;">
          <button class="btn" id="btnProcessar" onclick="processarPDFs()">Processar PDFs</button>
          <button class="btn secondary" onclick="limparTudo()">Limpar tudo</button>
        </div>

        <div class="chip-row" id="arquivosSelecionados"></div>

        <div class="stat-grid">
          <div class="stat">
            <div class="label">PDFs</div>
            <div class="value" id="statPdfs">0</div>
          </div>
          <div class="stat">
            <div class="label">Volumes esperados</div>
            <div class="value" id="statEsperados">0</div>
          </div>
          <div class="stat">
            <div class="label">Conferidos</div>
            <div class="value" id="statConferidos">0</div>
          </div>
          <div class="stat">
            <div class="label">Faltando</div>
            <div class="value" id="statFaltando">0</div>
          </div>
        </div>

        <div style="margin-top: 16px;">
          <div class="row" style="justify-content: space-between; align-items: center;">
            <div class="muted"><strong>Progresso da verificação</strong></div>
            <div class="muted" id="progressText">0 / 0</div>
          </div>
          <div class="progress-wrap">
            <div class="progress-bar" id="progressBar"></div>
          </div>
          <div class="small" style="margin-top: 8px;" id="progressPercent">0% concluído</div>
        </div>

        <div style="margin-top: 18px;">
          <div class="muted"><strong>Resumo da importação</strong></div>
          <div class="list-box" id="importResumo">
            <div class="small">Nenhum PDF processado ainda.</div>
          </div>
        </div>
      </div>

      <!-- Coluna direita -->
      <div class="card">
        <h2>📡 Ler código de barras</h2>

        <div class="scan-box">
          <label class="sr-only" for="scanner">Escaneie ou digite o código</label>
          <input
            id="scanner"
            class="scan-input"
            type="text"
            placeholder="Escaneie ou digite o código da caixa"
            autocomplete="off"
            autocapitalize="off"
            autocorrect="off"
            spellcheck="false"
            inputmode="text"
          />
          <button class="btn" onclick="verificarManual()">Verificar</button>
        </div>

        <div class="small" style="margin-top: 10px;">
          O sistema aceita: <strong>Carton203...</strong>, <strong>203...</strong> ou <strong>CAIXA 203...</strong>
        </div>

        <div id="status" class="status" style="margin-top: 16px;">
          <div class="badge">ℹ️</div>
          <div>
            <div style="font-weight: 800;">Aguardando leitura</div>
            <div class="small">Importe os PDFs e comece a bipagem.</div>
          </div>
        </div>

        <div style="margin-top: 18px;">
          <div class="row" style="justify-content: space-between;">
            <h2 style="margin:0;">🧾 Histórico de digitalização</h2>
            <button class="btn ghost" onclick="limparHistorico()">Limpar histórico</button>
          </div>
          <div id="history" class="history"></div>
        </div>

        <div style="margin-top: 18px;">
          <div class="row" style="justify-content: space-between;">
            <h2 style="margin:0;">📦 Códigos de caixa (esperados)</h2>
            <button class="btn ghost" onclick="alternarLista()">Mostrar / ocultar</button>
          </div>
          <div id="listaCaixas" class="list-box" style="display:none;"></div>
        </div>
      </div>
    </div>

    <div class="footer-note">
      Feito para conferência operacional de volumes Shopee • PDFs em blocos de 100 etiquetas
    </div>
  </div>

  <script>
    // Configuração do PDF.js
    pdfjsLib.GlobalWorkerOptions.workerSrc =
      "https://cdnjs.cloudflare.com/ajax/libs/pdf.js/3.11.174/pdf.worker.min.js";

    // Estruturas principais
    let listaEsperada = new Set();   // guarda SOMENTE o número puro da caixa: 2037545908...
    let lidos = new Set();           // guarda SOMENTE o número puro já lido
    let importados = [];             // detalhes dos arquivos processados
    let historico = [];              // histórico de leituras

    // Regex principal para o PDF da Shopee:
    // Ex.: "Carton2037545908459839488" ou "Carton 2037545908459839488"
    const REGEX_CARTON = /Carton\s*(\d{10,})/gi;

    // Elementos
    const elPdfInput = document.getElementById("pdfInput");
    const elArquivos = document.getElementById("arquivosSelecionados");
    const elBtnProcessar = document.getElementById("btnProcessar");
    const elScanner = document.getElementById("scanner");
    const elStatus = document.getElementById("status");
    const elHistory = document.getElementById("history");
    const elListaCaixas = document.getElementById("listaCaixas");
    const elImportResumo = document.getElementById("importResumo");

    // Stats
    const statPdfs = document.getElementById("statPdfs");
    const statEsperados = document.getElementById("statEsperados");
    const statConferidos = document.getElementById("statConferidos");
    const statFaltando = document.getElementById("statFaltando");
    const progressBar = document.getElementById("progressBar");
    const progressText = document.getElementById("progressText");
    const progressPercent = document.getElementById("progressPercent");

    // Mostrar arquivos selecionados
    elPdfInput.addEventListener("change", () => {
      renderArquivosSelecionados();
    });

    function renderArquivosSelecionados() {
      const files = Array.from(elPdfInput.files || []);
      elArquivos.innerHTML = "";
      if (!files.length) return;

      files.slice(0, 10).forEach((f) => {
        const chip = document.createElement("div");
        chip.className = "chip";
        chip.textContent = f.name;
        elArquivos.appendChild(chip);
      });

      if (files.length > 10) {
        const chip = document.createElement("div");
        chip.className = "chip danger";
        chip.textContent = `Atenção: ${files.length} arquivos selecionados (máximo 10)`;
        elArquivos.appendChild(chip);
      }
    }

    // Normaliza o código lido pelo leitor
    // Aceita:
    // - "Carton2037545908459839488"
    // - "2037545908459839488"
    // - "CAIXA 2037545908459839488"
    function normalizarCodigoLeitura(raw) {
      if (!raw) return "";

      let texto = String(raw).trim();

      // remove quebras e espaços duplicados
      texto = texto.replace(/\s+/g, " ").trim();

      // remove palavra CAIXA (ou variações)
      texto = texto.replace(/CAIXA/gi, "").trim();

      // tenta encontrar um número grande (código da caixa)
      const num = texto.match(/\d{10,}/);
      if (num) return num[0];

      // fallback: se vier "Carton203..."
      const carton = texto.match(/Carton\s*(\d{10,})/i);
      if (carton) return carton[1];

      return "";
    }

    // Processa até 10 PDFs e extrai SOMENTE os números após "Carton"
    async function processarPDFs() {
      const files = Array.from(elPdfInput.files || []);

      if (!files.length) {
        alert("Selecione pelo menos um PDF.");
        return;
      }

      if (files.length > 10) {
        alert("Máximo de 10 PDFs.");
        return;
      }

      // Limpa importação e conferência
      listaEsperada.clear();
      lidos.clear();
      importados = [];
      historico = [];
      renderHistorico();
      renderListaCaixas();
      atualizarStatus("ℹ️", "Aguardando leitura", "Importação iniciada. Aguarde o processamento...", "info");
      atualizarStats();

      elBtnProcessar.disabled = true;
      elBtnProcessar.textContent = "Processando...";

      try {
        for (const file of files) {
          const arrayBuffer = await file.arrayBuffer();
          const pdf = await pdfjsLib.getDocument({ data: arrayBuffer }).promise;

          let encontradosNoArquivo = 0;

          for (let pageNum = 1; pageNum <= pdf.numPages; pageNum++) {
            const page = await pdf.getPage(pageNum);
            const textContent = await page.getTextContent();

            // Junta todo o texto da página
            const texto = textContent.items.map(item => item.str).join(" ");

            // Extrai SOMENTE códigos depois de "Carton"
            let match;
            while ((match = REGEX_CARTON.exec(texto)) !== null) {
              const numero = (match[1] || "").trim();
              if (numero) {
                const antes = listaEsperada.size;
                listaEsperada.add(numero);
                if (listaEsperada.size > antes) encontradosNoArquivo++;
              }
            }

            // reseta regex por página
            REGEX_CARTON.lastIndex = 0;
          }

          importados.push({
            nome: file.name,
            paginas: pdf.numPages,
            encontrados: encontradosNoArquivo
          });

          renderResumoImportacao();
          atualizarStats();
        }

        renderListaCaixas();

        if (listaEsperada.size === 0) {
          atualizarStatus(
            "⚠️",
            "Nenhum código de caixa encontrado",
            "Verifique se os PDFs são as etiquetas da Shopee e tente novamente.",
            "warn"
          );
        } else {
          atualizarStatus(
            "✅",
            "PDFs processados com sucesso",
            `Foram encontrados ${listaEsperada.size} volumes para conferência.`,
            "ok"
          );
        }

        elScanner.focus();
      } catch (err) {
        console.error(err);
        atualizarStatus(
          "❌",
          "Erro ao processar os PDFs",
          "Tente novamente com os arquivos corretos.",
          "err"
        );
      } finally {
        elBtnProcessar.disabled = false;
        elBtnProcessar.textContent = "Processar PDFs";
        atualizarStats();
      }
    }

    function renderResumoImportacao() {
      if (!importados.length) {
        elImportResumo.innerHTML = `<div class="small">Nenhum PDF processado ainda.</div>`;
        return;
      }

      elImportResumo.innerHTML = importados.map(item => `
        <div class="list-item">
          <strong>${escapeHtml(item.nome)}</strong><br>
          <span class="small">${item.paginas} páginas • ${item.encontrados} volumes encontrados</span>
        </div>
      `).join("");
    }

    function renderListaCaixas() {
      const arr = Array.from(listaEsperada).sort((a, b) => {
        // tenta ordenar numericamente sem perder string
        if (a.length === b.length) return a.localeCompare(b);
        return a.length - b.length;
      });

      if (!arr.length) {
        elListaCaixas.innerHTML = `<div class="small">Nenhum código carregado.</div>`;
        return;
      }

      elListaCaixas.innerHTML = arr
        .map(c => `<div class="list-item">${escapeHtml(c)}</div>`)
        .join("");
    }

    function alternarLista() {
      elListaCaixas.style.display = elListaCaixas.style.display === "none" ? "block" : "none";
    }

    // Verificação manual (botão)
    function verificarManual() {
      const valor = elScanner.value.trim();
      if (!valor) return;
      validarCodigo(valor);
      elScanner.value = "";
      elScanner.focus();
    }

    // Leitor normalmente envia ENTER ao final
    elScanner.addEventListener("keydown", (e) => {
      if (e.key === "Enter") {
        e.preventDefault();
        verificarManual();
      }
    });

    function validarCodigo(codigoBruto) {
      const codigo = normalizarCodigoLeitura(codigoBruto);

      if (!listaEsperada.size) {
        atualizarStatus(
          "⚠️",
          "Importe os PDFs primeiro",
          "Você precisa carregar as etiquetas antes de iniciar a bipagem.",
          "warn"
        );
        adicionarHistorico("AVISO", codigoBruto || "(vazio)", "Importe os PDFs primeiro", "warn");
        return;
      }

      if (!codigo) {
        atualizarStatus(
          "❌",
          "Código inválido",
          "Não foi possível identificar um código de caixa válido nessa leitura.",
          "err"
        );
        adicionarHistorico("ERRO", codigoBruto || "(vazio)", "Código inválido", "err");
        return;
      }

      if (!listaEsperada.has(codigo)) {
        atualizarStatus(
          "❌",
          "NÃO ENCONTRADO",
          `O código ${codigo} não está na lista esperada.`,
          "err"
        );
        adicionarHistorico("ERRO", codigo, "Não encontrado", "err");
        return;
      }

      if (lidos.has(codigo)) {
        atualizarStatus(
          "⚠️",
          "DUPLICADO",
          `O código ${codigo} já foi conferido anteriormente.`,
          "warn"
        );
        adicionarHistorico("CAIXA", codigo, "Duplicado", "warn");
        return;
      }

      lidos.add(codigo);

      atualizarStatus(
        "✅",
        "OK",
        `Caixa ${codigo} conferida com sucesso.`,
        "ok"
      );
      adicionarHistorico("CAIXA", codigo, "OK", "ok");

      atualizarStats();
    }

    function atualizarStatus(icon, titulo, detalhe, tipo = "info") {
      elStatus.className = `status ${tipo === "info" ? "" : tipo}`.trim();
      elStatus.innerHTML = `
        <div class="badge">${icon}</div>
        <div>
          <div style="font-weight: 800;">${escapeHtml(titulo)}</div>
          <div class="small">${escapeHtml(detalhe)}</div>
        </div>
      `;
    }

    function adicionarHistorico(tipo, codigo, status, classe) {
      historico.unshift({
        tipo,
        codigo,
        status,
        classe,
        hora: new Date().toLocaleTimeString("pt-BR", {
          hour: "2-digit",
          minute: "2-digit",
          second: "2-digit"
        })
      });

      // mantém histórico leve
      if (historico.length > 200) historico.pop();

      renderHistorico();
      atualizarStats();
    }

    function renderHistorico() {
      if (!historico.length) {
        elHistory.innerHTML = `<div class="small">Nenhuma leitura ainda.</div>`;
        return;
      }

      elHistory.innerHTML = historico.map(item => `
        <div class="history-item ${item.classe}">
          <div class="history-main">
            <div class="history-title">${escapeHtml(item.tipo)}</div>
            <div class="history-code">${escapeHtml(item.codigo)}</div>
          </div>
          <div class="history-right">
            <div><strong>${escapeHtml(item.status)}</strong></div>
            <div>${escapeHtml(item.hora)}</div>
          </div>
        </div>
      `).join("");
    }

    function atualizarStats() {
      const total = listaEsperada.size;
      const conferidos = lidos.size;
      const faltando = Math.max(0, total - conferidos);
      const perc = total ? Math.round((conferidos / total) * 100) : 0;

      statPdfs.textContent = importados.length;
      statEsperados.textContent = total;
      statConferidos.textContent = conferidos;
      statFaltando.textContent = faltando;

      progressText.textContent = `${conferidos} / ${total}`;
      progressBar.style.width = `${perc}%`;
      progressPercent.textContent = `${perc}% concluído`;
    }

    function limparHistorico() {
      historico = [];
      renderHistorico();
      atualizarStatus("ℹ️", "Histórico limpo", "As leituras anteriores foram removidas da tela.", "info");
    }

    function limparTudo() {
      if (!confirm("Deseja realmente limpar a importação, a lista de caixas e a conferência atual?")) {
        return;
      }

      listaEsperada.clear();
      lidos.clear();
      importados = [];
      historico = [];

      elPdfInput.value = "";
      elArquivos.innerHTML = "";
      elImportResumo.innerHTML = `<div class="small">Nenhum PDF processado ainda.</div>`;
      elListaCaixas.innerHTML = `<div class="small">Nenhum código carregado.</div>`;
      renderHistorico();
      atualizarStats();

      atualizarStatus("ℹ️", "Tudo limpo", "Você pode importar novos PDFs e iniciar uma nova conferência.", "info");
      elScanner.value = "";
      elScanner.focus();
    }

    function escapeHtml(str) {
      return String(str)
        .replaceAll("&", "&amp;")
        .replaceAll("<", "&lt;")
        .replaceAll(">", "&gt;")
        .replaceAll('"', "&quot;")
        .replaceAll("'", "&#039;");
    }

    // foco automático ao abrir
    window.addEventListener("load", () => {
      atualizarStats();
      renderHistorico();
      renderArquivosSelecionados();
      elScanner.focus();
    });
  </script>
</body>
</html>
