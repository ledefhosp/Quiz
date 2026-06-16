<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Quiz JCI – Validação na Ponta</title>
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: 'Segoe UI', system-ui, sans-serif;
      min-height: 100vh;
      background: linear-gradient(135deg, #1e3a5f 0%, #0f2340 60%, #1a3a5c 100%);
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 24px 16px;
    }

    .card {
      background: #fff;
      border-radius: 20px;
      padding: 32px 28px;
      max-width: 640px;
      width: 100%;
      box-shadow: 0 24px 64px rgba(0,0,0,0.35);
    }

    /* HEADER */
    .header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 12px;
    }
    .counter { font-size: 20px; font-weight: 800; color: #1e3a5f; }
    .counter span { color: #94a3b8; font-weight: 400; }
    .score-label {
      font-size: 13px; font-weight: 600; color: #16a34a;
      background: #dcfce7; border-radius: 20px; padding: 4px 12px;
    }

    /* PROGRESS */
    .progress-bg {
      height: 6px; background: #e2e8f0; border-radius: 99px;
      margin-bottom: 20px; overflow: hidden;
    }
    .progress-fill {
      height: 100%;
      background: linear-gradient(90deg, #2563eb, #1d4ed8);
      border-radius: 99px;
      transition: width 0.4s ease;
    }

    /* BADGE */
    .tema-badge {
      display: inline-block;
      background: #eff6ff; color: #1d4ed8;
      font-size: 11px; font-weight: 700;
      border-radius: 20px; padding: 5px 14px;
      margin-bottom: 16px;
      letter-spacing: 0.04em; text-transform: uppercase;
    }
    .tema-badge.revisao { background: #fef3c7; color: #92400e; }

    /* PERGUNTA */
    .question-text {
      font-size: 17px; font-weight: 700; color: #1e293b;
      line-height: 1.5; margin-bottom: 20px;
    }

    /* OPÇÕES */
    .options { display: flex; flex-direction: column; gap: 10px; margin-bottom: 16px; }

    .option {
      display: flex; align-items: center; gap: 12px;
      padding: 13px 16px; border-radius: 12px;
      font-size: 14px; font-weight: 500; line-height: 1.4;
      cursor: pointer; border: 2px solid #e2e8f0;
      background: #f8fafc; color: #1e293b;
      transition: background 0.15s, border-color 0.15s, color 0.15s;
      user-select: none;
    }
    .option:hover:not(.locked) { background: #eff6ff; border-color: #93c5fd; }
    .option.selected { background: #eff6ff; border-color: #2563eb; color: #1d4ed8; }
    .option.correta  { background: #dcfce7; border-color: #16a34a; color: #15803d; cursor: default; }
    .option.errada   { background: #fee2e2; border-color: #dc2626; color: #991b1b; cursor: default; }
    .option.locked   { cursor: default; }

    .opt-letter {
      min-width: 28px; height: 28px; border-radius: 50%;
      background: rgba(0,0,0,0.06);
      display: flex; align-items: center; justify-content: center;
      font-weight: 800; font-size: 13px; flex-shrink: 0;
    }
    .opt-text { flex: 1; }
    .opt-mark { font-size: 18px; flex-shrink: 0; }

    /* EXPLICAÇÃO */
    .explicacao {
      background: #f0f9ff; border: 1px solid #bae6fd;
      border-radius: 12px; padding: 14px 16px;
      font-size: 13px; color: #0c4a6e; line-height: 1.6;
      margin-bottom: 20px; display: none;
    }
    .explicacao.visible { display: block; }

    /* BOTÕES */
    .btn-row { display: flex; gap: 10px; justify-content: flex-end; }

    .btn {
      border: none; border-radius: 12px;
      padding: 12px 22px; font-size: 15px; font-weight: 700;
      cursor: pointer; transition: opacity 0.15s;
    }
    .btn-primary {
      background: linear-gradient(135deg, #2563eb, #1d4ed8); color: #fff;
    }
    .btn-primary:disabled { opacity: 0.4; cursor: not-allowed; }
    .btn-sec {
      background: #f1f5f9; color: #475569;
    }

    /* TELA DE RESULTADO */
    #screen-result { display: none; text-align: center; }
    .result-emoji { font-size: 64px; margin-bottom: 8px; }
    .result-title { font-size: 26px; font-weight: 800; color: #1e3a5f; margin-bottom: 4px; }
    .result-sub { color: #64748b; margin-bottom: 24px; font-size: 14px; }

    .score-circle {
      display: flex; flex-direction: column; align-items: center; justify-content: center;
      width: 140px; height: 140px; border-radius: 50%;
      background: #f8fafc; border: 6px solid #e2e8f0;
      margin: 0 auto 24px; gap: 2px;
    }
    .score-pct { font-size: 40px; font-weight: 900; }
    .score-frac { font-size: 13px; color: #64748b; }

    .tema-grid {
      display: flex; flex-wrap: wrap; gap: 6px;
      justify-content: center; margin-bottom: 8px;
    }
    .tema-chip {
      width: 36px; height: 36px; border-radius: 8px;
      display: flex; align-items: center; justify-content: center;
      font-size: 18px;
    }
    .chip-ok  { background: #dcfce7; }
    .chip-err { background: #fee2e2; }
    .legend { font-size: 12px; color: #94a3b8; margin-bottom: 24px; }

    /* TELA DE REVISÃO */
    #screen-review { display: none; }
    .review-header {
      font-size: 13px; color: #64748b; margin-bottom: 16px; text-align: center;
    }

    /* QUIZ screen */
    #screen-quiz { display: block; }

    @media (max-width: 480px) {
      .card { padding: 24px 16px; }
      .question-text { font-size: 15px; }
      .option { font-size: 13px; }
      .btn { padding: 11px 16px; font-size: 14px; }
    }
  </style>
</head>
<body>
<div class="card">

  <!-- QUIZ -->
  <div id="screen-quiz">
    <div class="header">
      <span class="counter" id="counter">1<span>/18</span></span>
      <span class="score-label" id="score-label">✓ 0 corretas</span>
    </div>
    <div class="progress-bg"><div class="progress-fill" id="progress-fill" style="width:0%"></div></div>
    <div class="tema-badge" id="tema-badge"></div>
    <p class="question-text" id="question-text"></p>
    <div class="options" id="options"></div>
    <div class="explicacao" id="explicacao"></div>
    <div class="btn-row">
      <button class="btn btn-primary" id="btn-confirm" disabled onclick="confirmar()">Confirmar resposta</button>
      <button class="btn btn-primary" id="btn-next" style="display:none" onclick="proxima()">Próxima →</button>
    </div>
  </div>

  <!-- RESULTADO -->
  <div id="screen-result">
    <div class="result-emoji" id="result-emoji"></div>
    <div class="result-title" id="result-title"></div>
    <div class="result-sub">Resultado final</div>
    <div class="score-circle">
      <span class="score-pct" id="result-pct"></span>
      <span class="score-frac" id="result-frac"></span>
    </div>
    <div class="tema-grid" id="tema-grid"></div>
    <p class="legend">Verde = acerto · Vermelho = erro</p>
    <div class="btn-row" style="justify-content:center; flex-wrap:wrap;">
      <button class="btn btn-sec" onclick="reiniciar()">Recomeçar</button>
      <button class="btn btn-primary" id="btn-revisar" onclick="iniciarRevisao()" style="display:none">Revisar erros</button>
    </div>
  </div>

  <!-- REVISÃO -->
  <div id="screen-review">
    <div class="review-header" id="review-header"></div>
    <div class="tema-badge revisao" id="rev-badge"></div>
    <p class="question-text" id="rev-question"></p>
    <div class="options" id="rev-options"></div>
    <div class="explicacao visible" id="rev-explicacao"></div>
    <div class="btn-row">
      <button class="btn btn-sec" id="btn-rev-prev" onclick="revAnterior()">← Anterior</button>
      <button class="btn btn-primary" id="btn-rev-next" onclick="revProxima()">Próxima →</button>
    </div>
  </div>

</div>

<script>
const questions = [
  {
    tema: "Prevenção da Violência no Trabalho", numero: 1, icone: "🛡️",
    pergunta: "O que é considerado violência no ambiente de trabalho?",
    opcoes: [
      "Apenas agressões físicas documentadas",
      "Violência física, verbal, psicológica, assédio e ameaças",
      "Somente conflitos entre colaboradores e pacientes",
      "Qualquer desentendimento entre colegas de equipe"
    ],
    correta: 1,
    explicacao: "A violência no trabalho abrange todas as formas: física, verbal, psicológica, assédio moral ou sexual, e ameaças — independente de quem a pratica ou sofre."
  },
  {
    tema: "Prevenção da Violência no Trabalho", numero: 1, icone: "🛡️",
    pergunta: "Diante de uma agressão verbal, qual é a ação correta?",
    opcoes: [
      "Resolver o conflito sozinho sem comunicar a liderança",
      "Aguardar o fim do plantão para relatar o ocorrido",
      "Acionar a liderança imediata e a segurança institucional",
      "Registrar internamente sem comunicar canais formais"
    ],
    correta: 2,
    explicacao: "Toda situação de violência deve ser comunicada imediatamente à liderança imediata e à segurança institucional, ativando o fluxo formal de proteção."
  },
  {
    tema: "Bioética", numero: 2, icone: "⚖️",
    pergunta: "O paciente pode recusar um tratamento indicado pela equipe médica?",
    opcoes: [
      "Não, o médico tem autoridade total sobre o tratamento",
      "Sim, desde que tenha capacidade de decisão — o princípio da autonomia garante esse direito",
      "Somente se a família concordar com a recusa",
      "Apenas em situações não urgentes e com autorização judicial"
    ],
    correta: 1,
    explicacao: "O princípio da autonomia assegura ao paciente competente o direito de recusar tratamentos, mesmo que essa recusa possa resultar em dano. A equipe deve documentar e acionar o fluxo bioético institucional."
  },
  {
    tema: "Bioética", numero: 2, icone: "⚖️",
    pergunta: "Como acionar o canal de bioética da instituição?",
    opcoes: [
      "Ligar diretamente para o médico responsável do plantão",
      "Acessar o canal formal/comissão de bioética pelos links da qualidade",
      "Registrar no prontuário e aguardar resolução espontânea",
      "Contactar o jurídico hospitalar sem passar pela qualidade"
    ],
    correta: 1,
    explicacao: "O fluxo institucional prevê o acionamento da comissão de bioética pelos canais da qualidade. Exemplos de situações: limitação terapêutica, conflito familiar, terminalidade, sigilo."
  },
  {
    tema: "Metas de Segurança do Paciente (IPSG)", numero: 3, icone: "🎯",
    pergunta: "Quais são os identificadores padronizados para identificação segura do paciente (IPSG 1)? E o que fazer em caso de homônimos?",
    opcoes: [
      "Nome completo e número do leito; em caso de homônimos, usar o número do prontuário",
      "Nome completo e número do atendimento; em caso de homônimos, acionar a chefia imediata",
      "Nome completo e data de nascimento; em caso de homônimos, utilizar o nome da filiação como terceiro identificador",
      "Nome completo e CPF; em caso de homônimos, solicitar documento com foto"
    ],
    correta: 2,
    explicacao: "Os dois identificadores padronizados são nome completo do paciente e data de nascimento. Em situações de homônimos, o nome da filiação (nome da mãe) é utilizado como terceiro identificador para garantir a distinção segura entre pacientes."
  },
  {
    tema: "Metas de Segurança do Paciente (IPSG)", numero: 3, icone: "🎯",
    pergunta: "Como sua unidade deve acompanhar os indicadores das IPSGs?",
    opcoes: [
      "Por relatório mensal enviado apenas à diretoria",
      "Por gestão à vista com indicadores atualizados e planos de ação vigentes",
      "Por reuniões anuais de avaliação de resultado",
      "Cada profissional acompanha individualmente sem registro coletivo"
    ],
    correta: 1,
    explicacao: "A gestão à vista com indicadores atualizados e planos de ação demonstra que a equipe monitora ativamente seu desempenho — requisito fundamental para a validação JCI na ponta."
  },
  {
    tema: "Protocolos Gerenciados", numero: 4, icone: "📋",
    pergunta: "O que evidencia acompanhamento ativo dos protocolos gerenciados na unidade?",
    opcoes: [
      "Protocolos impressos e arquivados na pasta da chefia",
      "Indicadores atualizados, reuniões periódicas ou rounds e PDSA/plano de ação documentado",
      "Treinamentos realizados uma vez ao ano",
      "Conhecimento verbal dos protocolos pela equipe sem registro formal"
    ],
    correta: 1,
    explicacao: "A JCI espera evidência de monitoramento ativo: indicadores, discussão periódica (reuniões, rounds, dashboards) e registro de melhorias implementadas com base nos dados."
  },
  {
    tema: "Lava-olhos", numero: 5, icone: "👁️",
    pergunta: "Quando o lava-olhos deve ser utilizado?",
    opcoes: [
      "Apenas em casos de contato com produtos químicos industriais",
      "Imediatamente após contato dos olhos com substâncias químicas, secreções biológicas ou outros agentes lesivos",
      "Somente após avaliação médica prévia",
      "Em qualquer desconforto ocular, incluindo olho seco"
    ],
    correta: 1,
    explicacao: "O lava-olhos deve ser acionado imediatamente — sem esperar avaliação — após contato ocular com substâncias químicas, secreções biológicas ou qualquer agente potencialmente lesivo."
  },
  {
    tema: "Lava-olhos", numero: 5, icone: "👁️",
    pergunta: "Com que frequência o lava-olhos deve ser inspecionado?",
    opcoes: [
      "Mensalmente pela enfermagem do setor",
      "Semanalmente pelo SESMT",
      "A cada seis meses pelo SESMT",
      "Anualmente durante auditoria interna"
    ],
    correta: 1,
    explicacao: "A inspeção é responsabilidade do SESMT com frequência semanal. O equipamento deve estar acessível, funcional e com etiqueta de verificação visível."
  },
  {
    tema: "Código Azul", numero: 6, icone: "🔵",
    pergunta: "O que significa Código Azul e como ele deve ser acionado?",
    opcoes: [
      "Evento com múltiplas vítimas externas; acionado via SAMU",
      "Parada cardiorrespiratória; acionado via ramal 4500",
      "Incêndio ou risco de evacuação; acionado via alarme sonoro",
      "Sequestro de paciente; acionado via segurança patrimonial"
    ],
    correta: 1,
    explicacao: "O Código Azul corresponde ao atendimento de parada cardiorrespiratória (PCR). O acionamento deve ser feito imediatamente pelo ramal 4500, informando a localização exata. A resposta rápida é determinante para o desfecho do paciente."
  },
  {
    tema: "Acionamento de Códigos", numero: 7, icone: "📞",
    pergunta: "Ao acionar um código institucional, quais informações são essenciais?",
    opcoes: [
      "Nome do paciente e número do prontuário",
      "Localização exata e tipo de ocorrência",
      "Nome do profissional acionando e cargo",
      "Número do leito e diagnóstico do paciente"
    ],
    correta: 1,
    explicacao: "No acionamento de qualquer código, é essencial informar: localização exata (andar, ala, quarto) e tipo de ocorrência. Isso garante resposta rápida e direcionada."
  },
  {
    tema: "Direitos e Responsabilidades do Acompanhante", numero: 8, icone: "🌐",
    pergunta: "Ao receber um acompanhante estrangeiro, como garantir a comunicação efetiva sobre seus direitos?",
    opcoes: [
      "Entregar o folder em português e pedir que ele traduza",
      "Consultar a lista de colaboradores bilíngues e acionar conforme o idioma",
      "Solicitar que o paciente traduza para o acompanhante",
      "Aguardar até encontrar um tradutor externo"
    ],
    correta: 1,
    explicacao: "A instituição mantém lista de colaboradores bilíngues para garantir comunicação efetiva. O profissional deve consultá-la e acionar o colaborador adequado ao idioma do acompanhante — sem delegar ao paciente."
  },
  {
    tema: "Notificação por Pacientes", numero: 9, icone: "📢",
    pergunta: "Como o paciente pode registrar uma reclamação sobre evento de segurança?",
    opcoes: [
      "Apenas verbalmente ao médico responsável",
      "Pelo canal 'notifica' ou canal da JCI presentes no QR Code no folder de direitos e deveres",
      "Escrevendo uma carta para a diretoria do hospital",
      "Somente após alta hospitalar pelo SAC"
    ],
    correta: 1,
    explicacao: "O canal oficial para pacientes é o 'notifica' ou canal JCI, acessado pelo QR Code no folder de direitos e deveres. O profissional deve conhecer e divulgar esse recurso."
  },
  {
    tema: "Avaliação e Gerenciamento da Dor", numero: 10, icone: "💊",
    pergunta: "Quando a dor deve ser reavaliada?",
    opcoes: [
      "Apenas se o paciente solicitar novamente",
      "No início de cada turno, independente de intervenção",
      "Após qualquer intervenção terapêutica para dor",
      "Somente em pacientes com diagnóstico oncológico"
    ],
    correta: 2,
    explicacao: "A reavaliação da dor é mandatória após toda intervenção terapêutica (medicação, mudança de decúbito, técnica não farmacológica). O registro sistemático no prontuário é evidência obrigatória."
  },
  {
    tema: "Emergências e Desastres", numero: 11, icone: "🚨",
    pergunta: "O que deve existir após a realização de um simulado de emergência?",
    opcoes: [
      "Apenas lista de presença dos participantes",
      "Relatório do simulado, oportunidades de melhoria identificadas e plano de ação",
      "Certificado de conclusão para os envolvidos",
      "Comunicado interno de conclusão do exercício"
    ],
    correta: 1,
    explicacao: "Todo simulado deve gerar: relatório formal, registro de aprendizados/oportunidades identificadas e plano de ação com responsáveis e prazos. Esses são os documentos exigidos pela JCI."
  },
  {
    tema: "Queda de Sistema", numero: 12, icone: "💻",
    pergunta: "Como manter a assistência segura durante indisponibilidade do sistema?",
    opcoes: [
      "Interromper registros até o sistema voltar",
      "Utilizar formulários de contingência (downtime) e seguir o plano institucional",
      "Registrar mentalmente e lançar depois",
      "Continuar normalmente sem registros formais"
    ],
    correta: 1,
    explicacao: "O plano de contingência prevê o uso de formulários de downtime para garantir continuidade segura dos registros assistenciais. Os simulados documentados evidenciam a preparação da equipe."
  },
  {
    tema: "Treinamento de Cyberattack", numero: 13, icone: "🔒",
    pergunta: "Ao perceber que a tela do computador foi bloqueada por um possível sequestro de dados (ransomware), qual é a ação imediata correta?",
    opcoes: [
      "Reiniciar o computador para tentar desbloqueá-lo",
      "Pagar o resgate indicado na tela para recuperar o acesso",
      "Desconectar a máquina da rede e informar a TI imediatamente",
      "Aguardar a TI tomar conhecimento pelo próprio sistema"
    ],
    correta: 2,
    explicacao: "A ação imediata é: desconectar da rede (cabo ou Wi-Fi) para impedir propagação e acionar a TI/Segurança da Informação imediatamente. Nunca pagar resgate ou reiniciar sem orientação técnica."
  },
  {
    tema: "PDSA", numero: 14, icone: "🔄",
    pergunta: "O que torna um PDSA válido segundo a ciência da melhoria?",
    opcoes: [
      "Ter objetivo bem-intencionado e relato qualitativo de melhoria",
      "Objetivo claro e específico, meta quantitativa, prazo definido e evidência de resultado",
      "Aprovação da liderança e publicação no mural da qualidade",
      "Envolver toda a equipe multiprofissional no planejamento"
    ],
    correta: 1,
    explicacao: "Um PDSA rigoroso exige: objetivo específico, meta mensurável, prazo definido e evidência de resultado (assistencial, financeiro, operacional). Indicadores comparativos antes/depois são a evidência esperada pela JCI."
  }
];

const TOTAL = questions.length;
let current = 0;
let selected = null;
let confirmed = false;
let score = 0;
let wrongAnswers = [];
let reviewIndex = 0;

function render() {
  const q = questions[current];
  const pct = (current / TOTAL) * 100;

  document.getElementById('counter').innerHTML = `${current + 1}<span>/${TOTAL}</span>`;
  document.getElementById('score-label').textContent = `✓ ${score} corretas`;
  document.getElementById('progress-fill').style.width = pct + '%';
  document.getElementById('tema-badge').textContent = `${q.icone} Tema ${q.numero}: ${q.tema}`;
  document.getElementById('question-text').textContent = q.pergunta;

  const optContainer = document.getElementById('options');
  optContainer.innerHTML = '';
  q.opcoes.forEach((op, i) => {
    const div = document.createElement('div');
    div.className = 'option' + (confirmed ? ' locked' : '');
    if (!confirmed && selected === i) div.classList.add('selected');
    if (confirmed && i === q.correta) div.classList.add('correta');
    if (confirmed && i === selected && selected !== q.correta) div.classList.add('errada');

    const letter = String.fromCharCode(65 + i);
    let mark = '';
    if (confirmed && i === q.correta) mark = '<span class="opt-mark">✓</span>';
    if (confirmed && i === selected && selected !== q.correta) mark = '<span class="opt-mark">✗</span>';

    div.innerHTML = `<span class="opt-letter">${letter}</span><span class="opt-text">${op}</span>${mark}`;
    if (!confirmed) div.onclick = () => selectOption(i);
    optContainer.appendChild(div);
  });

  const expl = document.getElementById('explicacao');
  expl.textContent = '💡 ' + q.explicacao;
  expl.className = 'explicacao' + (confirmed ? ' visible' : '');

  const btnConfirm = document.getElementById('btn-confirm');
  const btnNext = document.getElementById('btn-next');
  btnConfirm.style.display = confirmed ? 'none' : 'inline-block';
  btnConfirm.disabled = selected === null;
  btnNext.style.display = confirmed ? 'inline-block' : 'none';
  btnNext.textContent = (current + 1 >= TOTAL) ? 'Ver resultado' : 'Próxima →';
}

function selectOption(i) {
  if (confirmed) return;
  selected = i;
  render();
}

function confirmar() {
  if (selected === null) return;
  confirmed = true;
  if (selected === questions[current].correta) {
    score++;
  } else {
    wrongAnswers.push(current);
  }
  render();
}

function proxima() {
  if (current + 1 >= TOTAL) {
    showResult();
  } else {
    current++;
    selected = null;
    confirmed = false;
    render();
  }
}

function showResult() {
  document.getElementById('screen-quiz').style.display = 'none';
  document.getElementById('screen-result').style.display = 'block';

  const pct = Math.round((score / TOTAL) * 100);
  const medal = pct >= 90 ? '🥇' : pct >= 70 ? '🥈' : pct >= 50 ? '🥉' : '📚';
  const label = pct >= 90 ? 'Excelente!' : pct >= 70 ? 'Bom resultado!' : pct >= 50 ? 'Em desenvolvimento' : 'Reforço necessário';
  const color = pct >= 90 ? '#16a34a' : pct >= 70 ? '#2563eb' : pct >= 50 ? '#d97706' : '#dc2626';

  document.getElementById('result-emoji').textContent = medal;
  document.getElementById('result-title').textContent = label;
  document.getElementById('result-pct').textContent = pct + '%';
  document.getElementById('result-pct').style.color = color;
  document.getElementById('result-frac').textContent = `${score}/${TOTAL} corretas`;

  const grid = document.getElementById('tema-grid');
  grid.innerHTML = '';
  questions.forEach((q, i) => {
    const chip = document.createElement('div');
    chip.className = 'tema-chip ' + (wrongAnswers.includes(i) ? 'chip-err' : 'chip-ok');
    chip.title = q.pergunta;
    chip.textContent = q.icone;
    grid.appendChild(chip);
  });

  const btnRev = document.getElementById('btn-revisar');
  if (wrongAnswers.length > 0) {
    btnRev.style.display = 'inline-block';
    btnRev.textContent = `Revisar erros (${wrongAnswers.length})`;
  }
}

function reiniciar() {
  current = 0; selected = null; confirmed = false;
  score = 0; wrongAnswers = []; reviewIndex = 0;
  document.getElementById('screen-result').style.display = 'none';
  document.getElementById('screen-review').style.display = 'none';
  document.getElementById('screen-quiz').style.display = 'block';
  document.getElementById('btn-revisar').style.display = 'none';
  render();
}

function iniciarRevisao() {
  reviewIndex = 0;
  document.getElementById('screen-result').style.display = 'none';
  document.getElementById('screen-review').style.display = 'block';
  renderReview();
}

function renderReview() {
  const qi = wrongAnswers[reviewIndex];
  const q = questions[qi];

  document.getElementById('review-header').textContent =
    `📖 Revisão de erros — ${reviewIndex + 1} de ${wrongAnswers.length}`;
  document.getElementById('rev-badge').textContent = `${q.icone} Tema ${q.numero}: ${q.tema}`;
  document.getElementById('rev-question').textContent = q.pergunta;
  document.getElementById('rev-explicacao').textContent = '💡 ' + q.explicacao;

  const container = document.getElementById('rev-options');
  container.innerHTML = '';
  q.opcoes.forEach((op, i) => {
    const div = document.createElement('div');
    div.className = 'option locked ' + (i === q.correta ? 'correta' : 'errada');
    const letter = String.fromCharCode(65 + i);
    const mark = i === q.correta
      ? '<span class="opt-mark">✓</span>'
      : '<span class="opt-mark">✗</span>';
    div.innerHTML = `<span class="opt-letter">${letter}</span><span class="opt-text">${op}</span>${mark}`;
    container.appendChild(div);
  });

  document.getElementById('btn-rev-prev').style.display = reviewIndex > 0 ? 'inline-block' : 'none';
  const btnNext = document.getElementById('btn-rev-next');
  if (reviewIndex < wrongAnswers.length - 1) {
    btnNext.textContent = 'Próxima →';
    btnNext.onclick = revProxima;
  } else {
    btnNext.textContent = 'Reiniciar quiz';
    btnNext.onclick = reiniciar;
  }
}

function revProxima() {
  reviewIndex++;
  renderReview();
}

function revAnterior() {
  reviewIndex--;
  renderReview();
}

// Init
render();
</script>
</body>
</html>
