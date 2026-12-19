[relatorio.html](https://github.com/user-attachments/files/36577675/relatorio.html)
<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>X Under The Hood — Painel & Checklist</title>
  <style>
    :root {
      --bg: #0b0f17;
      --card: #121826;
      --line: #232d42;
      --text: #e6edf7;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --crit: #f43f5e;
      --high: #f59e0b;
      --med: #22c55e;
    }
    * { box-sizing: border-box; }
    body { margin: 0; font-family: system-ui, -apple-system, sans-serif; background: var(--bg); color: var(--text); padding: 24px; }
    .wrap { max-width: 1180px; margin: 0 auto; display: grid; gap: 16px; }
    .top { display: flex; flex-wrap: wrap; gap: 12px; justify-content: space-between; align-items: center; }
    .controls { display: flex; flex-wrap: wrap; gap: 8px; align-items: center; }
    input, select, button {
      background: #0d1320; color: var(--text); border: 1px solid var(--line);
      border-radius: 8px; padding: 8px 12px; font-size: 0.9rem;
    }
    button { cursor: pointer; }
    button:hover { border-color: var(--accent); }
    button.primary { border-color: var(--accent); color: var(--accent); }
    .card { background: var(--card); border: 1px solid var(--line); border-radius: 12px; padding: 16px; }
    .kpis { display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 12px; }
    .kpi strong { display: block; font-size: 1.5rem; margin-top: 4px; color: var(--accent); }
    .tabs { display: flex; gap: 8px; }
    .tab { padding: 8px 14px; border-radius: 8px; border: 1px solid var(--line); background: #0d1320; color: var(--muted); }
    .tab.active { color: var(--text); border-color: var(--accent); background: #142238; }
    table { width: 100%; border-collapse: collapse; font-size: 0.9rem; }
    th, td { text-align: left; padding: 10px 8px; border-bottom: 1px solid var(--line); vertical-align: top; }
    .bar { height: 7px; background: #1e293b; border-radius: 999px; overflow: hidden; margin-top: 6px; }
    .bar > i { display: block; height: 100%; background: var(--accent); }
    .ids { display: flex; flex-wrap: wrap; gap: 6px; max-height: 92px; overflow: auto; }
    .ids a, .link { color: #7dd3fc; text-decoration: none; font-size: 0.82rem; background: #0d1320; padding: 2px 6px; border-radius: 6px; border: 1px solid var(--line); }
    .badge { display: inline-block; padding: 2px 8px; border-radius: 999px; font-size: 0.78rem; font-weight: 600; }
    .b-crit { background: rgba(244,63,94,.16); color: #fda4af; border: 1px solid rgba(244,63,94,.4); }
    .b-high { background: rgba(245,158,11,.16); color: #fcd34d; border: 1px solid rgba(245,158,11,.4); }
    .b-med  { background: rgba(34,197,94,.16); color: #86efac; border: 1px solid rgba(34,197,94,.4); }
    .muted { color: var(--muted); font-size: 0.84rem; }
    .hide { display: none; }
    .table-wrap { overflow-x: auto; }
    .donate { border-color: rgba(56,189,248,.4); background: linear-gradient(135deg, #121826, #0f2238); }
    .donate-row { display: flex; flex-wrap: wrap; gap: 12px; justify-content: space-between; align-items: center; }
    @media (max-width: 640px) { body { padding: 12px; } }
  </style>
</head>
<body>
  <div class="wrap">
    <div class="top">
      <div>
        <h1 id="tTitle" style="margin:0;font-size:1.35rem;"></h1>
        <div id="meta" class="muted"></div>
      </div>
      <div class="controls">
        <select id="langSelect" aria-label="Language">
          <option value="pt">Português (PT-BR)</option>
          <option value="en">English (EN)</option>
          <option value="es">Español (ES)</option>
          <option value="fr">Français (FR)</option>
          <option value="de">Deutsch (DE)</option>
          <option value="ja">日本語 (JA)</option>
          <option value="zh">中文 (ZH)</option>
        </select>
        <input id="fileInput" type="file" accept=".json,application/json" />
        <button id="loadSample" class="primary" type="button"></button>
        <input id="searchInput" type="search" />
        <button id="exportCsv" type="button"></button>
      </div>
    </div>

    <div class="kpis" id="kpis"></div>

    <div class="tabs">
      <button id="tabLabels" class="tab active" type="button"></button>
      <button id="tabChecklist" class="tab" type="button"></button>
    </div>

    <div id="panelLabels" class="card table-wrap">
      <table>
        <thead>
          <tr>
            <th id="thLabel"></th>
            <th id="thPosts"></th>
            <th id="thPct"></th>
            <th id="thEffect"></th>
            <th id="thIds"></th>
          </tr>
        </thead>
        <tbody id="rowsLabels"></tbody>
      </table>
    </div>

    <div id="panelChecklist" class="card table-wrap hide">
      <div id="checklistNote" class="muted" style="margin-bottom:10px;"></div>
      <table>
        <thead>
          <tr>
            <th id="thPostId"></th>
            <th id="thPriority"></th>
            <th id="thApplied"></th>
            <th id="thImpacts"></th>
            <th id="thAction"></th>
          </tr>
        </thead>
        <tbody id="rowsChecklist"></tbody>
      </table>
    </div>

    <div class="card donate">
      <div class="donate-row">
        <div>
          <h2 id="tDonateTitle" style="margin:0 0 4px;font-size:1.05rem;"></h2>
          <div id="tDonateDesc" class="muted"></div>
        </div>
        <div class="controls">
          <button id="btnCopyPix" class="primary" type="button"></button>
          <span id="pixStatus" class="muted"></span>
        </div>
      </div>
    </div>
  </div>

  <script>
    const PIX_KEY = '81996227934';
    const PIX_HOLDER = 'Carlos Eduardo Gomes da Silva';

    const SAMPLE_DATA = {"notes":"You can learn more about instances when a post’s reach may be limited by reading our open-source code (https://github.com/xai-org/x-algorithm) and guide (https://help.x.com/rules-and-policies/x-reach-limited).","period":{"startDate":"2026-11-01","endDate":"2026-11-30","timezone":"UTC"},"generatedAt":"2026-12-07T23:59:59Z","postCount":"2388","postLabels":[{"label":"BOUNCE","about":"Post detected by automated systems or in response to a user report to contain content in violation of X's Terms of Service policy.","effect":"Post is not shown on X while pending deletion by the author.","posts":"1","totalPostsInMonth":"2388","percentageOfPosts":"0.04%","howToAppeal":"Instructions provided in email notification at the time of enforcement.","postIds":["2124220859694944706"]},{"label":"GORE_AND_VIOLENCE_HIGH_PRECISION","about":"Post detected by automated systems or in response to a user report as likely to contain content subject to X's Violent Content policy.","effect":"Post shown behind content warning, hidden from recommendations to non-followers and hidden from underage users, users without a stated age, and logged out users.","posts":"7","totalPostsInMonth":"2388","percentageOfPosts":"0.29%","postIds":["2123423591752499365","2123217925112737814","2122541013491220687","2120620275301589091","2119982152481726871","2117946387409039792","2117771829108502895"]},{"label":"NSFW_HIGH_PRECISION","about":"Post detected by automated systems or in response to a user report as likely to contain content subject to X's Adult Content policy.","effect":"Post shown behind content warning, hidden from recommendations to non-followers and hidden from underage users, users without a stated age, and logged out users. In India, this content is shown as restricted due to local law(s).","posts":"7","totalPostsInMonth":"2388","percentageOfPosts":"0.29%","postIds":["2123638862836613602","2123217925112737814","2122541013491220687","2120878649461404036","2120861469847801984","2117946387409039792","2117771829108502895"]},{"label":"NSFW_HIGH_RECALL","about":"Post detected by automated systems as one that may contain content subject to X's Adult Content policy.","effect":"Post hidden from recommendations to non-followers and from underage users, users without a stated age, and logged out users.","posts":"18","totalPostsInMonth":"2388","percentageOfPosts":"0.75%","postIds":["2125037321145737479","2124691216956608838","2124578387985326229","2124311706583105812","2123992174328938948","2123638862836613602","2123217925112737814","2123069231566876913","2122456163472277949","2121087989669372341","2121059784627814820","2120918434074751213","2120878649461404036","2120861469847801984","2120194738301313256","2118843755016949970","2118474787408187635","2117946387409039792"]},{"label":"PROMOTES_CLICKS","about":"Post detected by automated systems as one that may be intended to artificially drive clicks.","effect":"Predicted clicks into the post and time spent viewing it after clicking are not counted when ranking this post in the Home timeline.","posts":"3","totalPostsInMonth":"2388","percentageOfPosts":"0.12%","postIds":["2125784631144325422","2123140093674152048","2122804130167021859"]},{"label":"PROMOTES_REPLIES","about":"Post detected by automated systems as one that may be intended to artificially drive replies.","effect":"Predicted replies are not counted when ranking this post in the Home timeline.","posts":"1","totalPostsInMonth":"2388","percentageOfPosts":"0.04%","postIds":["2120276982394982474"]},{"label":"SOFT_NSFW","about":"Post detected by automated systems as one that may contain sexually suggestive content.","effect":"Post hidden from recommendations to non-followers for new accounts with limited activity.","posts":"7","totalPostsInMonth":"2388","percentageOfPosts":"0.29%","postIds":["2123271536010236136","2123217925112737814","2121087989669372341","2120878649461404036","2120876151270678883","2120861469847801984","2119650941158756461"]},{"label":"SPAM_HIGH_RECALL","about":"Post detected by automated systems as one that may contain spam.","effect":"Post hidden from recommendations to non-followers.","posts":"10","totalPostsInMonth":"2388","percentageOfPosts":"0.41%","postIds":["2120575479887364114","2120336594150551658","2120240423260311707","2120228007562391708","2120184785196789854","2120121346239701298","2118804462261117193","2118800865163379113","2118133309196677522","2116868557036282328"]}],"accountLabels":[{"label":"NsfwHighRecall","about":"Account detected by automated systems as one that may post content subject to X's Adult Content policy.","effect":"The account's posts are hidden from recommendations to non-followers.","days":"4","daysInPeriod":30,"percentageOfDays":"13.33%"}]};

    const I18N = {
      pt: {
        title: 'X Under The Hood — Painel & Checklist',
        waiting: 'Carregue um JSON ou use os dados de Nov/2026.',
        loadSample: 'Carregar Nov/2026',
        period: 'Período',
        search: 'Filtrar label ou postId...',
        exportCsv: 'Exportar CSV',
        totalPosts: 'Total de posts',
        activeLabels: 'Labels ativas',
        flaggedUnique: 'Posts únicos sinalizados',
        account: 'Conta',
        none: 'Nenhum',
        tabLabels: 'Visão por Label',
        tabChecklist: 'Checklist de Ação',
        thLabel: 'Label', thPosts: 'Posts', thPct: '%', thEffect: 'Efeito', thIds: 'Post IDs',
        thPostId: 'Post ID', thPriority: 'Prioridade', thApplied: 'Labels acumuladas', thImpacts: 'Impacto (regras 2026)', thAction: 'Ação sugerida',
        checklistNote: 'Ordenado por gravidade e quantidade de rótulos acumulados no mesmo post.',
        pCrit: 'Crítica', pHigh: 'Alta', pMed: 'Média',
        donateTitle: 'Grátis — apoie se quiser',
        donateDesc: 'Ferramenta gratuita. "faça uma doação para podemos manter essa ferramenta para todos vocês".',
        copyPix: 'Copiar chave Pix',
        copiedPix: 'Chave Pix copiada!',
        labels: {
          BOUNCE: { about: 'Violação dos Termos de Serviço detectada.', effect: 'Oculto no X aguardando exclusão pelo autor.' },
          GORE_AND_VIOLENCE_HIGH_PRECISION: { about: 'Provável violação de Conteúdo Violento.', effect: 'Aviso de conteúdo; oculto para não seguidores, menores, sem idade e deslogados.' },
          NSFW_HIGH_PRECISION: { about: 'Provável violação de Conteúdo Adulto.', effect: 'Aviso de conteúdo; oculto para não seguidores e públicos restritos (e restrito na Índia).' },
          NSFW_HIGH_RECALL: { about: 'Possível conteúdo adulto.', effect: 'Oculto de recomendações para não seguidores, menores, sem idade e deslogados.' },
          PROMOTES_CLICKS: { about: 'Possível tentativa de forçar cliques.', effect: 'Cliques previstos e tempo pós-clique não contam no ranking.' },
          PROMOTES_REPLIES: { about: 'Possível tentativa de forçar respostas.', effect: 'Respostas previstas não contam no ranking.' },
          SOFT_NSFW: { about: 'Conteúdo possivelmente sugestivo.', effect: 'Oculto para não seguidores em contas novas/com pouca atividade.' },
          SPAM_HIGH_RECALL: { about: 'Possível spam.', effect: 'Oculto de recomendações para não seguidores.' },
          NsfwHighRecall: { about: 'Conta sinalizada por possível conteúdo adulto.', effect: 'Posts da conta ocultos de recomendações para não seguidores.' }
        },
        actions: {
          bounce: 'Revisar imediatamente: apagar ou apelar conforme o e-mail de notificação.',
          highPrec: 'Revisar mídia/contexto e considerar apelação se for falso positivo.',
          spam: 'Se for resposta, pode não notificar quem não te segue (regra de 06/11/2026).',
          clicks: 'Evitar CTA/isca de clique; foco em leitura até o fim (dwell time).',
          replies: 'Evitar CTA artificial de resposta; respostas mútuas valem mais no ranking.',
          soft: 'Monitorar se houver queda de alcance fora dos seguidores.'
        }
      },
      en: {
        title: 'X Under The Hood — Dashboard & Checklist',
        waiting: 'Load a JSON file or use the Nov/2026 sample.',
        loadSample: 'Load Nov/2026',
        period: 'Period',
        search: 'Filter label or postId...',
        exportCsv: 'Export CSV',
        totalPosts: 'Total posts',
        activeLabels: 'Active labels',
        flaggedUnique: 'Unique flagged posts',
        account: 'Account',
        none: 'None',
        tabLabels: 'By Label',
        tabChecklist: 'Action Checklist',
        thLabel: 'Label', thPosts: 'Posts', thPct: '%', thEffect: 'Effect', thIds: 'Post IDs',
        thPostId: 'Post ID', thPriority: 'Priority', thApplied: 'Stacked labels', thImpacts: 'Impact (2026 rules)', thAction: 'Suggested action',
        checklistNote: 'Sorted by severity and number of stacked labels on the same post.',
        pCrit: 'Critical', pHigh: 'High', pMed: 'Medium',
        donateTitle: 'Free — donate if you like',
        donateDesc: 'Free tool. Recipient name appears in your banking app when pasting Pix.',
        copyPix: 'Copy Pix key',
        copiedPix: 'Pix key copied!',
        labels: {},
        actions: {
          bounce: 'Review immediately: delete or appeal per notification email.',
          highPrec: 'Review media/context and consider appealing false positives.',
          spam: 'If it is a reply, it may not notify non-followers (Nov 6, 2026 rule).',
          clicks: 'Avoid clickbait CTAs; focus on dwell time.',
          replies: 'Avoid artificial reply prompts; mutual replies rank higher.',
          soft: 'Monitor for reduced non-follower reach.'
        }
      },
      es: {
        title: 'X Under The Hood — Panel y Checklist',
        waiting: 'Carga un JSON o usa los datos de Nov/2026.',
        loadSample: 'Cargar Nov/2026',
        period: 'Período', search: 'Filtrar label o postId...', exportCsv: 'Exportar CSV',
        totalPosts: 'Total de posts', activeLabels: 'Labels activos', flaggedUnique: 'Posts únicos marcados', account: 'Cuenta', none: 'Ninguno',
        tabLabels: 'Por Label', tabChecklist: 'Checklist',
        thLabel: 'Label', thPosts: 'Posts', thPct: '%', thEffect: 'Efecto', thIds: 'Post IDs',
        thPostId: 'Post ID', thPriority: 'Prioridad', thApplied: 'Labels acumuladas', thImpacts: 'Impacto (2026)', thAction: 'Acción sugerida',
        checklistNote: 'Ordenado por gravedad y cantidad de etiquetas en el mismo post.',
        pCrit: 'Crítica', pHigh: 'Alta', pMed: 'Media',
        donateTitle: 'Gratis — dona si quieres', donateDesc: 'Herramienta gratuita. El nombre aparece en tu banco al pegar el Pix.',
        copyPix: 'Copiar Pix', copiedPix: '¡Pix copiado!', labels: {},
        actions: { bounce: 'Revisar de inmediato: borrar o apelar.', highPrec: 'Revisar contenido y apelar si es falso positivo.', spam: 'Puede no notificar a no seguidores.', clicks: 'Evitar cebos de clic.', replies: 'Evitar prompts artificiales de respuesta.', soft: 'Monitorear alcance.' }
      },
      fr: {
        title: 'X Under The Hood — Tableau & Checklist',
        waiting: 'Chargez un JSON ou utilisez Nov/2026.', loadSample: 'Charger Nov/2026',
        period: 'Période', search: 'Filtrer label ou postId...', exportCsv: 'Exporter CSV',
        totalPosts: 'Total posts', activeLabels: 'Labels actifs', flaggedUnique: 'Posts uniques signalés', account: 'Compte', none: 'Aucun',
        tabLabels: 'Par Label', tabChecklist: 'Checklist',
        thLabel: 'Label', thPosts: 'Posts', thPct: '%', thEffect: 'Effet', thIds: 'Post IDs',
        thPostId: 'Post ID', thPriority: 'Priorité', thApplied: 'Labels cumulés', thImpacts: 'Impact (2026)', thAction: 'Action suggérée',
        checklistNote: 'Trié par gravité et nombre de labels cumulés.',
        pCrit: 'Critique', pHigh: 'Haute', pMed: 'Moyenne',
        donateTitle: 'Gratuit — don optionnel', donateDesc: 'Outil gratuit. Le nom apparaît dans votre banque au collage du Pix.',
        copyPix: 'Copier Pix', copiedPix: 'Copié !', labels: {},
        actions: { bounce: 'Vérifier immédiatement : supprimer ou faire appel.', highPrec: 'Vérifier le média / faire appel.', spam: 'Peut ne pas notifier les non-abonnés.', clicks: 'Éviter le clickbait.', replies: 'Éviter les incitations artificielles aux réponses.', soft: 'Surveiller la portée.' }
      },
      de: {
        title: 'X Under The Hood — Dashboard & Checklist',
        waiting: 'JSON laden oder Nov/2026 nutzen.', loadSample: 'Nov/2026 laden',
        period: 'Zeitraum', search: 'Label oder postId filtern...', exportCsv: 'CSV exportieren',
        totalPosts: 'Posts gesamt', activeLabels: 'Aktive Labels', flaggedUnique: 'Markierte Posts', account: 'Konto', none: 'Keine',
        tabLabels: 'Nach Label', tabChecklist: 'Checkliste',
        thLabel: 'Label', thPosts: 'Posts', thPct: '%', thEffect: 'Auswirkung', thIds: 'Post IDs',
        thPostId: 'Post ID', thPriority: 'Priorität', thApplied: 'Labels', thImpacts: 'Wirkung (2026)', thAction: 'Empfohlene Aktion',
        checklistNote: 'Sortiert nach Schweregrad und Anzahl der Labels.',
        pCrit: 'Kritisch', pHigh: 'Hoch', pMed: 'Mittel',
        donateTitle: 'Kostenlos — Spende optional', donateDesc: 'Kostenloses Tool. Der Empfängername erscheint beim Einfügen in der Bank-App.',
        copyPix: 'Pix kopieren', copiedPix: 'Kopiert!', labels: {},
        actions: { bounce: 'Sofort prüfen: löschen oder Einspruch einlegen.', highPrec: 'Inhalt prüfen und ggf. Einspruch einlegen.', spam: 'Benachrichtigt ggf. keine Nicht-Follower.', clicks: 'Clickbait vermeiden.', replies: 'Künstliche Antwort-CTAs vermeiden.', soft: 'Reichweite beobachten.' }
      },
      ja: {
        title: 'X Under The Hood — ダッシュボード',
        waiting: 'JSONを読み込むかNov/2026を表示してください。', loadSample: 'Nov/2026読込',
        period: '期間', search: 'ラベルまたはIDで検索...', exportCsv: 'CSV出力',
        totalPosts: '投稿数合計', activeLabels: '有効ラベル', flaggedUnique: '重複なし対象投稿', account: 'アカウント', none: 'なし',
        tabLabels: 'ラベル別', tabChecklist: 'アクション',
        thLabel: 'ラベル', thPosts: '投稿数', thPct: '%', thEffect: '影響', thIds: 'Post IDs',
        thPostId: 'Post ID', thPriority: '優先度', thApplied: '付与ラベル', thImpacts: '影響 (2026)', thAction: '推奨対応',
        checklistNote: '重要度と重複ラベル数で並び替え。',
        pCrit: '緊急', pHigh: '高', pMed: '中',
        donateTitle: '無料・任意で支援', donateDesc: '無料ツールです。受取人名は銀行アプリに貼り付けた際に表示されます。',
        copyPix: 'Pixをコピー', copiedPix: 'コピー完了', labels: {},
        actions: { bounce: '即時確認：削除または異議申し立て。', highPrec: 'メディア確認・誤検知なら異議申し立て。', spam: '非フォロワーに通知されない可能性あり。', clicks: 'クリック誘導を避ける。', replies: '不自然な返信誘導を避ける。', soft: 'リーチ低下を監視。' }
      },
      zh: {
        title: 'X Under The Hood — 看板与清单',
        waiting: '请上传 JSON 或加载 Nov/2026 数据。', loadSample: '加载 Nov/2026',
        period: '周期', search: '筛选 label 或 postId...', exportCsv: '导出 CSV',
        totalPosts: '帖子总数', activeLabels: '生效标签', flaggedUnique: '去重受限帖子', account: '账号', none: '无',
        tabLabels: '按标签查看', tabChecklist: '行动清单',
        thLabel: '标签', thPosts: '帖子数', thPct: '%', thEffect: '影响', thIds: 'Post IDs',
        thPostId: 'Post ID', thPriority: '优先级', thApplied: '叠加标签', thImpacts: '影响 (2026)', thAction: '建议操作',
        checklistNote: '按严重程度和叠加标签数量排序。',
        pCrit: '紧急', pHigh: '高', pMed: '中',
        donateTitle: '免费 · 可选打赏', donateDesc: '免费工具，粘贴 Pix 时银行应用会显示收款人姓名。',
        copyPix: '复制 Pix', copiedPix: '已复制', labels: {},
        actions: { bounce: '立即处理：删除或按邮件申诉。', highPrec: '复核内容，误判可申诉。', spam: '可能不会通知非关注者。', clicks: '避免诱导点击。', replies: '避免诱导回复。', soft: '持续关注推荐流量。' }
      }
    };

    let currentData = SAMPLE_DATA;
    let activeTab = 'labels';
    const el = (id) => document.getElementById(id);

    function trLabel(label, fallbackAbout, fallbackEffect) {
      const lang = el('langSelect').value;
      const hit = I18N[lang]?.labels?.[label];
      return { about: hit?.about || fallbackAbout || '', effect: hit?.effect || fallbackEffect || '' };
    }

    function buildChecklist(data, t) {
      const map = new Map();
      for (const item of (data.postLabels || [])) {
        for (const id of (item.postIds || [])) {
          if (!map.has(id)) map.set(id, []);
          map.get(id).push(item.label);
        }
      }
      const rows = [...map.entries()].map(([id, labels]) => {
        const hasBounce = labels.includes('BOUNCE');
        const hasHighPrec = labels.includes('GORE_AND_VIOLENCE_HIGH_PRECISION') || labels.includes('NSFW_HIGH_PRECISION');
        const hasSpam = labels.includes('SPAM_HIGH_RECALL');
        const hasClicks = labels.includes('PROMOTES_CLICKS');
        const hasReplies = labels.includes('PROMOTES_REPLIES');
        const score = (hasBounce ? 100 : 0) + (hasHighPrec ? 40 : 0) + (labels.length * 10) + (hasSpam ? 5 : 0);
        const priority = hasBounce ? { txt: t.pCrit, cls: 'b-crit' }
          : (hasHighPrec || labels.length >= 3) ? { txt: t.pHigh, cls: 'b-high' }
          : { txt: t.pMed, cls: 'b-med' };
        const impacts = [];
        if (hasBounce) impacts.push('Oculto / pendente exclusão');
        if (hasHighPrec) impacts.push('Aviso de conteúdo + sem recomendação');
        if (hasSpam) impacts.push('Possível bloqueio de notificação em reply');
        if (hasClicks) impacts.push('Perda de peso de clique / dwell time');
        if (hasReplies) impacts.push('Perda de peso de reply');
        if (!impacts.length) impacts.push('Alcance reduzido p/ não seguidores');
        const action = hasBounce ? t.actions.bounce
          : hasHighPrec ? t.actions.highPrec
          : hasSpam ? t.actions.spam
          : hasClicks ? t.actions.clicks
          : hasReplies ? t.actions.replies
          : t.actions.soft;
        return { id, labels, score, priority, impacts: impacts.join(' · '), action };
      });
      return rows.sort((a, b) => b.score - a.score);
    }

    function render() {
      const lang = el('langSelect').value;
      const t = I18N[lang] || I18N.en;
      document.documentElement.lang = lang;
      el('tTitle').textContent = t.title;
      el('loadSample').textContent = t.loadSample;
      el('searchInput').placeholder = t.search;
      el('exportCsv').textContent = t.exportCsv;
      el('tabLabels').textContent = t.tabLabels;
      el('tabChecklist').textContent = t.tabChecklist;
      el('thLabel').textContent = t.thLabel;
      el('thPosts').textContent = t.thPosts;
      el('thPct').textContent = t.thPct;
      el('thEffect').textContent = t.thEffect;
      el('thIds').textContent = t.thIds;
      el('thPostId').textContent = t.thPostId;
      el('thPriority').textContent = t.thPriority;
      el('thApplied').textContent = t.thApplied;
      el('thImpacts').textContent = t.thImpacts;
      el('thAction').textContent = t.thAction;
      el('checklistNote').textContent = t.checklistNote;
      el('tDonateTitle').textContent = t.donateTitle;
      el('tDonateDesc').textContent = t.donateDesc;
      el('btnCopyPix').textContent = t.copyPix;

      el('tabLabels').classList.toggle('active', activeTab === 'labels');
      el('tabChecklist').classList.toggle('active', activeTab === 'checklist');
      el('panelLabels').classList.toggle('hide', activeTab !== 'labels');
      el('panelChecklist').classList.toggle('hide', activeTab !== 'checklist');

      if (!currentData) {
        el('meta').textContent = t.waiting;
        return;
      }

      const data = currentData;
      const total = Number(data.postCount || 0);
      const labels = Array.isArray(data.postLabels) ? data.postLabels : [];
      const acc = Array.isArray(data.accountLabels) ? data.accountLabels : [];
      const q = el('searchInput').value.trim().toLowerCase();
      const checklist = buildChecklist(data, t);

      el('meta').textContent = `${t.period}: ${data.period?.startDate || '-'} → ${data.period?.endDate || '-'} (${data.period?.timezone || 'UTC'})`;
      const accText = acc.map(a => `${a.label}: ${a.days}/${a.daysInPeriod}d (${a.percentageOfDays})`).join(' · ') || t.none;
      el('kpis').innerHTML = `
        <div class="card kpi"><span class="muted">${t.totalPosts}</span><strong>${total.toLocaleString()}</strong></div>
        <div class="card kpi"><span class="muted">${t.activeLabels}</span><strong>${labels.length}</strong></div>
        <div class="card kpi"><span class="muted">${t.flaggedUnique}</span><strong>${checklist.length}</strong></div>
        <div class="card kpi"><span class="muted">${t.account}</span><strong style="font-size:1rem;">${accText}</strong></div>
      `;

      const filteredLabels = labels.filter(item => !q
        || (item.label || '').toLowerCase().includes(q)
        || (item.postIds || []).some(id => String(id).toLowerCase().includes(q)));

      el('rowsLabels').innerHTML = filteredLabels.map(item => {
        const pct = parseFloat(String(item.percentageOfPosts || '0').replace('%', '')) || 0;
        const copy = trLabel(item.label, item.about, item.effect);
        const links = (item.postIds || []).map(id =>
          `<a href="https://x.com/i/web/status/${id}" target="_blank" rel="noreferrer">${id}</a>`
        ).join('');
        return `
          <tr>
            <td><strong>${item.label}</strong><div class="muted">${copy.about}</div></td>
            <td>${item.posts}</td>
            <td>${item.percentageOfPosts || '0%'}<div class="bar"><i style="width:${Math.min(pct * 25, 100)}%"></i></div></td>
            <td class="muted">${copy.effect}</td>
            <td><div class="ids">${links}</div></td>
          </tr>
        `;
      }).join('');

      const filteredCheck = checklist.filter(r => !q
        || r.id.toLowerCase().includes(q)
        || r.labels.some(l => l.toLowerCase().includes(q)));

      el('rowsChecklist').innerHTML = filteredCheck.map(r => `
        <tr>
          <td><a class="link" href="https://x.com/i/web/status/${r.id}" target="_blank" rel="noreferrer">${r.id}</a></td>
          <td><span class="badge ${r.priority.cls}">${r.priority.txt}</span></td>
          <td class="muted">${r.labels.join(', ')}</td>
          <td class="muted">${r.impacts}</td>
          <td>${r.action}</td>
        </tr>
      `).join('');
    }

    el('langSelect').addEventListener('change', render);
    el('searchInput').addEventListener('input', render);
    el('tabLabels').addEventListener('click', () => { activeTab = 'labels'; render(); });
    el('tabChecklist').addEventListener('click', () => { activeTab = 'checklist'; render(); });
    el('loadSample').addEventListener('click', () => { currentData = SAMPLE_DATA; render(); });
    el('fileInput').addEventListener('change', async (e) => {
      const file = e.target.files?.[0];
      if (!file) return;
      currentData = JSON.parse(await file.text());
      render();
    });

    el('btnCopyPix').addEventListener('click', async () => {
      const t = I18N[el('langSelect').value] || I18N.en;
      const copyFallback = () => {
        const ta = document.createElement('textarea');
        ta.value = PIX_KEY;
        ta.style.position = 'fixed';
        ta.style.opacity = '0';
        document.body.appendChild(ta);
        ta.select();
        document.execCommand('copy');
        document.body.removeChild(ta);
      };
      try {
        await navigator.clipboard.writeText(PIX_KEY);
      } catch {
        copyFallback();
      }
      el('pixStatus').textContent = t.copiedPix;
      setTimeout(() => { el('pixStatus').textContent = ''; }, 2500);
    });

    el('exportCsv').addEventListener('click', () => {
      if (!currentData) return;
      const t = I18N[el('langSelect').value] || I18N.en;
      const lines = activeTab === 'checklist'
        ? ['postId,priority,labels,impacts,action', ...buildChecklist(currentData, t).map(r =>
            [r.id, r.priority.txt, r.labels.join('|'), r.impacts, r.action].map(v => JSON.stringify(v)).join(','))]
        : ['label,posts,totalPostsInMonth,percentageOfPosts,postIds', ...(currentData.postLabels || []).map(r =>
            [r.label || '', r.posts || '', r.totalPostsInMonth || '', r.percentageOfPosts || '', (r.postIds || []).join('|')]
              .map(v => JSON.stringify(v)).join(','))];
      const blob = new Blob([lines.join('\n')], { type: 'text/csv;charset=utf-8;' });
      const a = document.createElement('a');
      a.href = URL.createObjectURL(blob);
      a.download = activeTab === 'checklist' ? 'x-under-the-hood-checklist.csv' : 'x-under-the-hood-labels.csv';
      a.click();
    });

    render();
  </script>
</body>
</html>
