# FinançasPro3.html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>FinançaPro — Controle de Gastos & Bancos</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap" rel="stylesheet" />
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: { extend: { fontFamily: { sans: ['Inter', 'sans-serif'] } } }
    };
  </script>
  <style>
    ::-webkit-scrollbar { width: 6px; height: 6px; }
    ::-webkit-scrollbar-track { background: transparent; }
    ::-webkit-scrollbar-thumb { background: #cbd5e1; border-radius: 9999px; }
    .dark ::-webkit-scrollbar-thumb { background: #475569; }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(8px) scale(0.98); } to { opacity: 1; transform: translateY(0) scale(1); } }
    .animate-fade-in { animation: fadeIn 0.2s ease-out forwards; }
    @keyframes slideInRight { from { opacity: 0; transform: translateX(100%); } to { opacity: 1; transform: translateX(0); } }
    .animate-toast { animation: slideInRight 0.3s ease-out forwards; }
  </style>
</head>
<body class="bg-slate-50 text-slate-800 dark:bg-slate-950 dark:text-slate-100 min-h-screen transition-colors duration-200 font-sans antialiased">
  <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6 pb-24">
    <header class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 mb-8">
      <div class="flex items-center gap-3">
        <div class="w-11 h-11 rounded-2xl bg-gradient-to-br from-emerald-500 to-teal-700 flex items-center justify-center shadow-lg shadow-emerald-500/20 text-white">
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M2.25 18.75a60.07 60.07 0 0115.797 2.101c.727.198 1.453-.342 1.453-1.096V18.75M3.75 4.5v.75A.75.75 0 013 6h-.75m0 0v-.375c0-.621.504-1.125 1.125-1.125H20.25M2.25 6v9m18-10.5v.75c0 .414.336.75.75.75h.75m-1.5-1.5h.375c.621 0 1.125.504 1.125 1.125v9.75c0 .621-.504 1.125-1.125 1.125h-.375m1.5-1.5H21a.75.75 0 00-.75.75v.75m0 0H3.75m0 0h-.375a1.125 1.125 0 01-1.125-1.125V15m1.5 1.5v-.75A.75.75 0 003 15h-.75M15 10.5a3 3 0 11-6 0 3 3 0 016 0zm3 0h.008v.008H18V10.5zm-12 0h.008v.008H6V10.5z" /></svg>
        </div>
        <div>
          <h1 class="text-2xl font-bold tracking-tight text-slate-900 dark:text-white">FinançaPro</h1>
          <p class="text-xs sm:text-sm text-slate-500 dark:text-slate-400">Controle de gastos, bancos, cartões e histórico</p>
        </div>
      </div>
      <div class="flex flex-wrap items-center gap-2 sm:gap-3">
        <button type="button" id="btnNewTx" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-700 text-white font-semibold text-sm shadow-sm transition-all active:scale-95">Nova Movimentação</button>
        <button type="button" id="btnNewBank" class="inline-flex items-center gap-2 px-4 py-2.5 rounded-xl bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:bg-slate-50 dark:hover:bg-slate-700 text-slate-700 dark:text-slate-200 font-semibold text-sm shadow-sm transition-all active:scale-95">Adicionar Banco / Cartão</button>
        <button type="button" onclick="exportCSV()" class="px-3 py-2.5 rounded-xl bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:bg-slate-50 dark:hover:bg-slate-700 text-slate-600 dark:text-slate-300 text-sm font-medium">Exportar CSV</button>
        <button type="button" onclick="document.getElementById('importCsvInput').click()" class="px-3 py-2.5 rounded-xl bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:bg-slate-50 dark:hover:bg-slate-700 text-emerald-600 dark:text-emerald-400 text-sm font-medium">Importar CSV</button>
        <input type="file" id="importCsvInput" accept=".csv" class="hidden" onchange="importCSV(event)" />
        <button type="button" onclick="toggleTheme()" id="themeToggleBtn" title="Alternar Modo Claro/Escuro" class="p-2.5 rounded-xl bg-white dark:bg-slate-800 border border-slate-200 dark:border-slate-700 hover:bg-slate-50 dark:hover:bg-slate-700 text-slate-600 dark:text-slate-300"><span id="sunIcon" class="hidden">☀️</span><span id="moonIcon">🌙</span></button>
      </div>
    </header>

    <section class="grid grid-cols-1 md:grid-cols-3 gap-4 sm:gap-5 mb-8">
      <div class="rounded-2xl bg-gradient-to-br from-slate-900 to-slate-800 text-white p-6 shadow-md border border-slate-800">
        <span class="text-sm font-medium text-slate-300">Saldo Total em Contas</span>
        <div id="totalBalanceDisplay" class="text-3xl font-bold tracking-tight mt-2">R$ 0,00</div>
        <p id="totalBanksCount" class="text-xs text-slate-400 mt-2">Soma das contas cadastradas</p>
      </div>
      <div class="rounded-2xl bg-white dark:bg-slate-900 p-6 shadow-sm border border-slate-200 dark:border-slate-800">
        <span class="text-sm font-medium text-slate-500 dark:text-slate-400">Receitas (Filtro Atual)</span>
        <div id="totalIncomeDisplay" class="text-3xl font-bold text-emerald-600 dark:text-emerald-400 tracking-tight mt-2">R$ 0,00</div>
        <p class="text-xs text-slate-400 mt-2">Entradas correspondentes à busca</p>
      </div>
      <div class="rounded-2xl bg-white dark:bg-slate-900 p-6 shadow-sm border border-slate-200 dark:border-slate-800">
        <span class="text-sm font-medium text-slate-500 dark:text-slate-400">Despesas (Filtro Atual)</span>
        <div id="totalExpenseDisplay" class="text-3xl font-bold text-rose-600 dark:text-rose-400 tracking-tight mt-2">R$ 0,00</div>
        <p class="text-xs text-slate-400 mt-2">Saídas correspondentes à busca</p>
      </div>
    </section>

    <section class="mb-8">
      <div class="flex items-center justify-between mb-4">
        <h2 class="text-lg font-bold text-slate-900 dark:text-white">Meus Bancos e Cartões</h2>
        <button type="button" onclick="openBankModal()" class="text-sm font-semibold text-emerald-600 dark:text-emerald-400 hover:underline">+ Novo banco / cartão</button>
      </div>
      <div id="banksGrid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4"></div>
    </section>

    <section class="grid grid-cols-1 lg:grid-cols-2 gap-6 mb-8">
      <div class="rounded-2xl bg-white dark:bg-slate-900 p-5 sm:p-6 shadow-sm border border-slate-200 dark:border-slate-800">
        <h3 class="text-base font-bold text-slate-900 dark:text-white mb-4">Despesas por Categoria (Filtro Atual)</h3>
        <div class="relative h-64 w-full flex items-center justify-center"><canvas id="categoryChart"></canvas><p id="categoryChartEmpty" class="hidden text-sm text-slate-400">Nenhuma despesa para exibir neste filtro.</p></div>
      </div>
      <div class="rounded-2xl bg-white dark:bg-slate-900 p-5 sm:p-6 shadow-sm border border-slate-200 dark:border-slate-800">
        <h3 class="text-base font-bold text-slate-900 dark:text-white mb-4">Saldo / Fatura por Banco ou Cartão</h3>
        <div class="relative h-64 w-full flex items-center justify-center"><canvas id="bankChart"></canvas><p id="bankChartEmpty" class="hidden text-sm text-slate-400">Adicione bancos ou cartões para visualizar o gráfico.</p></div>
      </div>
    </section>

    <section class="rounded-2xl bg-white dark:bg-slate-900 shadow-sm border border-slate-200 dark:border-slate-800 overflow-hidden">
      <div class="p-5 sm:p-6 border-b border-slate-200 dark:border-slate-800">
        <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2 mb-5">
          <div>
            <h2 class="text-lg font-bold text-slate-900 dark:text-white">Movimentações e Parcelas</h2>
            <p class="text-xs sm:text-sm text-slate-500 dark:text-slate-400 mt-0.5">Busque, edite ou exclua lançamentos antigos e futuros.</p>
          </div>
          <button type="button" onclick="clearFilters()" class="text-xs font-semibold text-slate-500 hover:text-emerald-600">Limpar filtros</button>
        </div>
        <div class="relative mb-4">
          <input type="text" id="searchInput" oninput="applyFilters()" placeholder="Pesquisar movimentação (ex: aluguel, mercado, nubank, 150)..." class="w-full px-4 pr-10 py-3.5 rounded-xl bg-slate-50 dark:bg-slate-800 border-2 border-slate-200 dark:border-slate-700 focus:border-emerald-500 outline-none text-sm" />
          <button type="button" onclick="document.getElementById('searchInput').value=''; applyFilters();" id="clearSearchBtn" class="hidden absolute inset-y-0 right-0 pr-3 flex items-center text-slate-400">✕</button>
        </div>
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-3">
          <select id="filterBank" onchange="applyFilters()" class="w-full px-3 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"><option value="all">Todos os bancos/cartões</option></select>
          <select id="filterType" onchange="applyFilters()" class="w-full px-3 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"><option value="all">Todas (Receitas e Despesas)</option><option value="income">Apenas Receitas</option><option value="expense">Apenas Despesas</option></select>
          <select id="filterCategory" onchange="applyFilters()" class="w-full px-3 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"><option value="all">Todas as categorias</option><option value="Alimentação">Alimentação</option><option value="Transporte">Transporte</option><option value="Moradia">Moradia</option><option value="Saúde">Saúde</option><option value="Lazer">Lazer</option><option value="Salário">Salário</option><option value="Investimentos">Investimentos</option><option value="Outros">Outros</option></select>
          <input type="month" id="filterMonth" onchange="applyFilters()" class="w-full px-3 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm" />
        </div>
        <div class="mt-4 pt-4 border-t border-slate-100 dark:border-slate-800 flex flex-wrap items-center justify-between gap-3 text-xs sm:text-sm">
          <span id="filterResultCount" class="font-medium">0 movimentações encontradas</span>
          <div class="flex flex-wrap items-center gap-4">
            <span class="text-emerald-600 font-semibold">Entradas: <span id="filterIncomeSum">R$ 0,00</span></span>
            <span class="text-rose-600 font-semibold">Saídas: <span id="filterExpenseSum">R$ 0,00</span></span>
            <span class="font-bold">Saldo do filtro: <span id="filterBalanceSum">R$ 0,00</span></span>
          </div>
        </div>
      </div>
      <div class="overflow-x-auto">
        <table class="w-full text-left border-collapse">
          <thead>
            <tr class="bg-slate-50 dark:bg-slate-800/60 text-slate-500 text-xs uppercase">
              <th class="py-3.5 px-5 font-semibold">Data</th>
              <th class="py-3.5 px-5 font-semibold">Descrição</th>
              <th class="py-3.5 px-5 font-semibold">Categoria</th>
              <th class="py-3.5 px-5 font-semibold">Banco / Cartão</th>
              <th class="py-3.5 px-5 font-semibold text-right">Valor</th>
              <th class="py-3.5 px-5 font-semibold text-center">Ações</th>
            </tr>
          </thead>
          <tbody id="transactionsBody" class="divide-y divide-slate-100 dark:divide-slate-800 text-sm"></tbody>
        </table>
      </div>
      <div id="emptyTransactionsState" class="hidden py-14 px-4 text-center text-slate-500">Nenhuma movimentação encontrada.</div>
    </section>

    <footer class="mt-10 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs text-slate-400 border-t border-slate-200 dark:border-slate-800 pt-6">
      <p>Dados salvos no navegador (localStorage).</p>
      <div class="flex items-center gap-4">
        <button type="button" onclick="resetToSampleData()" class="hover:text-emerald-600">Restaurar dados de exemplo</button>
        <button type="button" onclick="confirmClearAllData()" class="hover:text-rose-600">Limpar tudo</button>
      </div>
    </footer>
  </div>

  <!-- Modal Banco / Cartão -->
  <div id="bankModal" class="hidden fixed inset-0 z-50 flex items-center justify-center bg-slate-900/60 p-4" onclick="if(event.target===this)closeBankModal()">
    <div class="w-full max-w-md rounded-2xl bg-white dark:bg-slate-900 p-6 shadow-2xl border border-slate-200 dark:border-slate-800 animate-fade-in">
      <div class="flex items-center justify-between mb-4">
        <h3 id="bankModalTitle" class="text-lg font-bold">Adicionar Banco / Cartão</h3>
        <button type="button" onclick="closeBankModal()">✕</button>
      </div>
      <form id="bankForm" onsubmit="saveBank(event)" class="space-y-4">
        <input type="hidden" id="bankId" />
        <div>
          <label class="block text-xs font-medium text-slate-500 mb-1">Tipo</label>
          <select id="bankKind" onchange="toggleCreditFields()" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm">
            <option value="account">Conta Bancária</option>
            <option value="credit">Cartão de Crédito</option>
          </select>
        </div>
        <div>
          <label class="block text-xs font-medium text-slate-500 mb-1">Nome</label>
          <input type="text" id="bankName" required placeholder="Ex: Nubank, Itaú, Visa..." class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm" />
        </div>
        <div id="accountBalanceWrap">
          <label class="block text-xs font-medium text-slate-500 mb-1">Saldo Inicial (R$)</label>
          <input type="number" step="0.01" id="bankInitialBalance" value="0.00" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm" />
        </div>
        <div id="creditFieldsWrap" class="hidden grid grid-cols-2 gap-3">
          <div>
            <label class="block text-xs font-medium text-slate-500 mb-1">Limite (R$)</label>
            <input type="number" step="0.01" min="0" id="bankCreditLimit" value="0.00" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm" />
          </div>
          <div>
            <label class="block text-xs font-medium text-slate-500 mb-1">Dia de Vencimento</label>
            <input type="number" min="1" max="31" id="bankDueDay" value="10" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm" />
          </div>
        </div>
        <div class="flex flex-wrap gap-2" id="bankColorPicker">
          <button type="button" onclick="selectBankColor('#8A05BE')" data-color="#8A05BE" class="color-dot w-8 h-8 rounded-full bg-[#8A05BE] ring-2 ring-offset-2 ring-transparent" title="Roxo"></button>
          <button type="button" onclick="selectBankColor('#EC7000')" data-color="#EC7000" class="color-dot w-8 h-8 rounded-full bg-[#EC7000] ring-2 ring-offset-2 ring-transparent" title="Laranja"></button>
          <button type="button" onclick="selectBankColor('#005CA9')" data-color="#005CA9" class="color-dot w-8 h-8 rounded-full bg-[#005CA9] ring-2 ring-offset-2 ring-transparent" title="Azul"></button>
          <button type="button" onclick="selectBankColor('#10B981')" data-color="#10B981" class="color-dot w-8 h-8 rounded-full bg-[#10B981] ring-2 ring-offset-2 ring-transparent" title="Verde"></button>
          <button type="button" onclick="selectBankColor('#EF4444')" data-color="#EF4444" class="color-dot w-8 h-8 rounded-full bg-[#EF4444] ring-2 ring-offset-2 ring-transparent" title="Vermelho"></button>
          <button type="button" onclick="selectBankColor('#F59E0B')" data-color="#F59E0B" class="color-dot w-8 h-8 rounded-full bg-[#F59E0B] ring-2 ring-offset-2 ring-transparent" title="Amarelo"></button>
        </div>
        <input type="hidden" id="bankColor" value="#10B981" />
        <div class="flex justify-end gap-2 pt-3">
          <button type="button" onclick="closeBankModal()" class="px-4 py-2 rounded-xl text-sm bg-slate-100 dark:bg-slate-800">Cancelar</button>
          <button type="submit" class="px-5 py-2 rounded-xl text-sm bg-emerald-600 text-white font-semibold">Salvar</button>
        </div>
      </form>
    </div>
  </div>

  <!-- Modal Movimentação -->
  <div id="transactionModal" class="hidden fixed inset-0 z-50 flex items-center justify-center bg-slate-900/60 p-4" onclick="if(event.target===this)closeTransactionModal()">
    <div class="w-full max-w-md rounded-2xl bg-white dark:bg-slate-900 p-6 shadow-2xl border border-slate-200 dark:border-slate-800 animate-fade-in">
      <div class="flex items-center justify-between mb-4">
        <h3 id="transactionModalTitle" class="text-lg font-bold">Nova Movimentação</h3>
        <button type="button" onclick="closeTransactionModal()">✕</button>
      </div>
      <form id="transactionForm" onsubmit="saveTransaction(event)" class="space-y-4">
        <input type="hidden" id="txId" />
        <div class="grid grid-cols-2 gap-2 p-1 rounded-xl bg-slate-100 dark:bg-slate-800">
          <button type="button" id="btnTypeExpense" onclick="setTxType('expense')" class="py-2 rounded-lg text-sm font-semibold bg-white dark:bg-slate-900 text-rose-600">Despesa</button>
          <button type="button" id="btnTypeIncome" onclick="setTxType('income')" class="py-2 rounded-lg text-sm font-semibold text-slate-500">Receita</button>
        </div>
        <input type="hidden" id="txType" value="expense" />
        <input type="text" id="txDescription" required placeholder="Descrição" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm" />
        <div class="grid grid-cols-2 gap-3">
          <input type="number" step="0.01" min="0.01" id="txAmount" required placeholder="Valor total ou da parcela" class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm" />
          <input type="date" id="txDate" required class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm" />
        </div>
        <div class="grid grid-cols-2 gap-3">
          <select id="txCategory" required class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm">
            <option value="Alimentação">Alimentação</option>
            <option value="Transporte">Transporte</option>
            <option value="Moradia">Moradia</option>
            <option value="Saúde">Saúde</option>
            <option value="Lazer">Lazer</option>
            <option value="Salário">Salário</option>
            <option value="Investimentos">Investimentos</option>
            <option value="Outros">Outros</option>
          </select>
          <select id="txBankId" required class="w-full px-3.5 py-2.5 rounded-xl bg-slate-50 dark:bg-slate-800 border border-slate-200 dark:border-slate-700 text-sm"></select>
        </div>
        <div id="installmentsWrap" class="grid grid-cols-2 gap-3 items-center bg-slate-50 dark:bg-slate-800/70 p-3 rounded-xl border border-slate-200 dark:border-slate-700">
          <div>
            <label class="block text-xs font-medium text-slate-500 mb-1">Parcelas (despesa)</label>
            <input type="number" min="1" max="48" id="txInstallments" value="1" class="w-full px-3 py-2 rounded-lg bg-white dark:bg-slate-900 border border-slate-200 dark:border-slate-700 text-sm" />
          </div>
          <label class="flex items-center gap-2 text-xs text-slate-600 dark:text-slate-300 mt-4 cursor-pointer">
            <input type="checkbox" id="txShowFuture" checked class="rounded border-slate-300" />
            <span>Mostrar parcelas futuras</span>
          </label>
        </div>
        <div class="flex justify-end gap-2 pt-3">
          <button type="button" onclick="closeTransactionModal()" class="px-4 py-2 rounded-xl text-sm bg-slate-100 dark:bg-slate-800">Cancelar</button>
          <button type="submit" class="px-5 py-2 rounded-xl text-sm bg-emerald-600 text-white font-semibold">Salvar</button>
        </div>
      </form>
    </div>
  </div>

  <!-- Modal Confirmação -->
  <div id="confirmModal" class="hidden fixed inset-0 z-50 flex items-center justify-center bg-slate-900/60 p-4" onclick="if(event.target===this)closeConfirmModal()">
    <div class="w-full max-w-sm rounded-2xl bg-white dark:bg-slate-900 p-6 text-center shadow-2xl border border-slate-200 dark:border-slate-800 animate-fade-in">
      <h3 id="confirmModalTitle" class="text-base font-bold mb-1">Confirmar ação</h3>
      <p id="confirmModalMsg" class="text-sm text-slate-500 mb-5">Deseja prosseguir?</p>
      <div class="flex justify-center gap-3">
        <button type="button" onclick="closeConfirmModal()" class="px-4 py-2 rounded-xl text-sm bg-slate-100 dark:bg-slate-800">Cancelar</button>
        <button type="button" id="confirmModalActionBtn" class="px-4 py-2 rounded-xl text-sm bg-rose-600 text-white font-semibold">Confirmar</button>
      </div>
    </div>
  </div>
  <div id="toastContainer" class="fixed bottom-5 right-5 z-50 flex flex-col gap-2"></div>

  <script>
    const STORAGE_KEY_BANKS = 'financapro_banks_v2';
    const STORAGE_KEY_TXS = 'financapro_txs_v2';
    const STORAGE_KEY_THEME = 'financapro_theme_v1';
    const CATEGORY_COLORS = ['#10B981', '#0EA5E9', '#F59E0B', '#EF4444', '#8B5CF6', '#EC4899', '#14B8A6', '#64748B'];

    let banks = [], transactions = [], categoryChartInstance = null, bankChartInstance = null, pendingConfirmCallback = null;

    const escapeHTML = (str = '') => String(str)
      .replace(/&/g, '&amp;')
      .replace(/</g, '&lt;')
      .replace(/>/g, '&gt;')
      .replace(/"/g, '&quot;')
      .replace(/'/g, '&#39;');

    const uid = (prefix) => (crypto?.randomUUID ? `${prefix}_${crypto.randomUUID()}` : `${prefix}_${Date.now()}_${Math.random().toString(36).slice(2, 7)}`);
    const formatCurrency = v => Number(v || 0).toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });
    const formatDateBR = s => s ? s.split('-').reverse().join('/') : '-';

    const getDefaultBanks = () => ([
      { id: 'b_nubank', name: 'Nubank', kind: 'account', color: '#8A05BE', initialBalance: 1850, creditLimit: 0, dueDay: 10 },
      { id: 'b_itau', name: 'Itaú', kind: 'account', color: '#EC7000', initialBalance: 3200, creditLimit: 0, dueDay: 15 },
      { id: 'c_visa', name: 'Cartão Visa', kind: 'credit', color: '#005CA9', initialBalance: 0, creditLimit: 5000, dueDay: 20 }
    ]);

    const getDefaultTransactions = () => {
      const today = new Date().toISOString().split('T')[0];
      return [{ id: 't1', description: 'Salário', amount: 5800, type: 'income', category: 'Salário', date: today, bankId: 'b_itau', status: 'paid' }];
    };

    const showToast = (msg, type = 'success') => {
      const el = document.createElement('div');
      el.className = `animate-toast px-4 py-3 rounded-xl text-sm font-medium text-white shadow-lg ${type === 'error' ? 'bg-rose-600' : 'bg-emerald-600'}`;
      el.textContent = msg;
      document.getElementById('toastContainer').appendChild(el);
      setTimeout(() => el.remove(), 3000);
    };

    const initTheme = () => {
      const dark = localStorage.getItem(STORAGE_KEY_THEME) === 'dark';
      document.documentElement.classList.toggle('dark', dark);
      document.getElementById('sunIcon').classList.toggle('hidden', !dark);
      document.getElementById('moonIcon').classList.toggle('hidden', dark);
    };

    const toggleTheme = () => {
      const dark = document.documentElement.classList.toggle('dark');
      localStorage.setItem(STORAGE_KEY_THEME, dark ? 'dark' : 'light');
      initTheme();
      renderCharts(getFilteredTransactions());
    };

    const safeParseStorage = (key, fallback) => {
      try { const raw = localStorage.getItem(key); return raw ? JSON.parse(raw) : fallback; }
      catch { return fallback; }
    };

    const saveData = () => {
      localStorage.setItem(STORAGE_KEY_BANKS, JSON.stringify(banks));
      localStorage.setItem(STORAGE_KEY_TXS, JSON.stringify(transactions));
    };

    const loadData = () => {
      banks = safeParseStorage(STORAGE_KEY_BANKS, null) || getDefaultBanks();
      transactions = safeParseStorage(STORAGE_KEY_TXS, null) || getDefaultTransactions();
      saveData();
    };

    const calculateCreditUsed = id => transactions
      .filter(t => t.bankId === id && t.type === 'expense')
      .reduce((acc, t) => acc + (Number(t.amount) || 0), 0);

    const calculateBankBalance = id => {
      const b = banks.find(x => x.id === id);
      if (!b) return 0;
      if (b.kind === 'credit') {
        return (Number(b.creditLimit) || 0) - calculateCreditUsed(id);
      }
      return transactions
        .filter(t => t.bankId === id && t.status !== 'pending')
        .reduce((acc, t) => acc + (t.type === 'income' ? Number(t.amount) : -Number(t.amount)), Number(b.initialBalance) || 0);
    };

    function renderBanks() {
      const grid = document.getElementById('banksGrid');
      const filterSelect = document.getElementById('filterBank');
      const txSelect = document.getElementById('txBankId');
      const cur = filterSelect.value || 'all';

      filterSelect.innerHTML = '<option value="all">Todos os bancos/cartões</option>';
      txSelect.innerHTML = '';
      grid.innerHTML = '';

      let totalAccounts = 0;
      let accountCount = 0;

      banks.forEach(b => {
        const isCredit = b.kind === 'credit';
        const bal = calculateBankBalance(b.id);
        if (!isCredit) { totalAccounts += bal; accountCount++; }
        filterSelect.add(new Option(`${b.name}${isCredit ? ' (Cartão)' : ''}`, b.id));
        txSelect.add(new Option(`${b.name}${isCredit ? ' (Cartão)' : ''}`, b.id));
        const safeColor = /^#[0-9A-Fa-f]{6}$/.test(b.color) ? b.color : '#10B981';

        const meta = isCredit
          ? `<div class="text-xs text-slate-500 mt-1">Limite: ${formatCurrency(b.creditLimit)} · Fatura: ${formatCurrency(calculateCreditUsed(b.id))}</div>
             <div class="text-xs text-slate-400">Vencimento: dia ${Number(b.dueDay) || 10}</div>`
          : `<div class="text-xs text-slate-400 mt-1">Conta bancária</div>`;

        grid.innerHTML += `
          <div class="rounded-2xl bg-white dark:bg-slate-900 p-5 border border-slate-200 dark:border-slate-800">
            <div class="h-1.5 rounded-full mb-3" style="background:${safeColor}"></div>
            <div class="flex items-center justify-between gap-2">
              <div class="font-bold truncate">${escapeHTML(b.name)}</div>
              <div class="text-xs space-x-2">
                <button type="button" onclick="editBank('${escapeHTML(b.id)}')" class="text-emerald-600 hover:underline">Editar</button>
                <button type="button" onclick="confirmDeleteBank('${escapeHTML(b.id)}')" class="text-rose-600 hover:underline">Excluir</button>
              </div>
            </div>
            <div class="text-xl font-bold mt-1">${isCredit ? 'Disp. ' : ''}${formatCurrency(bal)}</div>
            ${meta}
          </div>`;
      });

      filterSelect.value = banks.some(b => b.id === cur) ? cur : 'all';
      document.getElementById('totalBalanceDisplay').textContent = formatCurrency(totalAccounts);
      document.getElementById('totalBanksCount').textContent = `Soma de ${accountCount} conta(s) · ${banks.length} item(ns)`;
    }

    const getFilteredTransactions = () => {
      const q = document.getElementById('searchInput').value.trim().toLowerCase();
      const bankId = document.getElementById('filterBank').value;
      const type = document.getElementById('filterType').value;
      const cat = document.getElementById('filterCategory').value;
      const month = document.getElementById('filterMonth').value;
      document.getElementById('clearSearchBtn').classList.toggle('hidden', !q);

      return transactions
        .filter(t =>
          (bankId === 'all' || t.bankId === bankId) &&
          (type === 'all' || t.type === type) &&
          (cat === 'all' || t.category === cat) &&
          (!month || (t.date || '').startsWith(month)) &&
          (!q || `${t.description} ${t.category} ${t.amount}`.toLowerCase().includes(q))
        )
        .sort((a, b) => (b.date || '').localeCompare(a.date || ''));
    };

    function renderTransactions(list) {
      const tbody = document.getElementById('transactionsBody');
      tbody.innerHTML = '';
      let inc = 0, exp = 0;

      list.forEach(t => {
        const amt = Number(t.amount) || 0;
        if (t.type === 'income') inc += amt; else exp += amt;
        const bank = banks.find(b => b.id === t.bankId);
        const isIncome = t.type === 'income';
        const badge = t.status === 'pending' ? '<span class="ml-2 text-[11px] px-2 py-0.5 rounded-full bg-amber-100 text-amber-800 dark:bg-amber-900/40 dark:text-amber-300">Pendente</span>' : '';
        tbody.innerHTML += `
          <tr>
            <td class="py-3 px-5 whitespace-nowrap">${escapeHTML(formatDateBR(t.date))}</td>
            <td class="py-3 px-5 font-semibold">${escapeHTML(t.description)}${badge}</td>
            <td class="py-3 px-5">${escapeHTML(t.category)}</td>
            <td class="py-3 px-5">${escapeHTML(bank ? bank.name : '-')}</td>
            <td class="py-3 px-5 text-right font-bold whitespace-nowrap ${isIncome ? 'text-emerald-600' : 'text-rose-600'}">${isIncome ? '+' : '-'} ${formatCurrency(amt)}</td>
            <td class="py-3 px-5 text-center whitespace-nowrap space-x-2">
              <button type="button" onclick="editTransaction('${escapeHTML(t.id)}')" class="text-emerald-600 hover:underline">Editar</button>
              <button type="button" onclick="confirmDeleteTransaction('${escapeHTML(t.id)}')" class="text-rose-600 hover:underline">Excluir</button>
            </td>
          </tr>`;
      });

      document.getElementById('emptyTransactionsState').classList.toggle('hidden', list.length > 0);
      document.getElementById('totalIncomeDisplay').textContent = formatCurrency(inc);
      document.getElementById('totalExpenseDisplay').textContent = formatCurrency(exp);
      document.getElementById('filterResultCount').textContent = `${list.length} movimentação(ões)`;
      document.getElementById('filterIncomeSum').textContent = formatCurrency(inc);
      document.getElementById('filterExpenseSum').textContent = formatCurrency(exp);
      document.getElementById('filterBalanceSum').textContent = formatCurrency(inc - exp);
    }

    function renderCharts(list) {
      if (categoryChartInstance) categoryChartInstance.destroy();
      if (bankChartInstance) bankChartInstance.destroy();

      const isDark = document.documentElement.classList.contains('dark');
      const textColor = isDark ? '#cbd5e1' : '#334155';
      const gridColor = isDark ? 'rgba(148,163,184,0.15)' : 'rgba(148,163,184,0.25)';

      const exp = list.filter(t => t.type === 'expense');
      const catCanvas = document.getElementById('categoryChart');
      document.getElementById('categoryChartEmpty').classList.toggle('hidden', exp.length > 0);
      if (exp.length) {
        const map = {};
        exp.forEach(t => map[t.category] = (map[t.category] || 0) + (Number(t.amount) || 0));
        const labels = Object.keys(map);
        categoryChartInstance = new Chart(catCanvas, {
          type: 'doughnut',
          data: { labels, datasets: [{ data: Object.values(map), backgroundColor: labels.map((_, i) => CATEGORY_COLORS[i % CATEGORY_COLORS.length]) }] },
          options: { responsive: true, maintainAspectRatio: false, plugins: { legend: { labels: { color: textColor } } } }
        });
      }

      const bankCanvas = document.getElementById('bankChart');
      document.getElementById('bankChartEmpty').classList.toggle('hidden', banks.length > 0);
      if (banks.length) {
        bankChartInstance = new Chart(bankCanvas, {
          type: 'bar',
          data: {
            labels: banks.map(b => b.name),
            datasets: [{
              label: 'Saldo / Disponível',
              data: banks.map(b => calculateBankBalance(b.id)),
              backgroundColor: banks.map(b => b.color)
            }]
          },
          options: {
            responsive: true,
            maintainAspectRatio: false,
            plugins: { legend: { labels: { color: textColor } } },
            scales: {
              x: { ticks: { color: textColor }, grid: { color: gridColor } },
              y: { ticks: { color: textColor }, grid: { color: gridColor } }
            }
          }
        });
      }
    }

    const applyFilters = () => { const f = getFilteredTransactions(); renderTransactions(f); renderCharts(f); };
    const clearFilters = () => {
      ['searchInput', 'filterMonth'].forEach(id => document.getElementById(id).value = '');
      ['filterBank', 'filterType', 'filterCategory'].forEach(id => document.getElementById(id).value = 'all');
      applyFilters();
    };

    const toggleCreditFields = () => {
      const isCredit = document.getElementById('bankKind').value === 'credit';
      document.getElementById('accountBalanceWrap').classList.toggle('hidden', isCredit);
      document.getElementById('creditFieldsWrap').classList.toggle('hidden', !isCredit);
    };

    const selectBankColor = c => {
      document.getElementById('bankColor').value = c;
      document.querySelectorAll('#bankColorPicker .color-dot').forEach(btn => {
        const active = btn.dataset.color === c;
        btn.classList.toggle('ring-slate-900', active);
        btn.classList.toggle('dark:ring-white', active);
        btn.classList.toggle('ring-transparent', !active);
      });
    };

    const closeBankModal = () => document.getElementById('bankModal').classList.add('hidden');

    window.openBankModal = function(isEdit = false) {
      const modal = document.getElementById('bankModal');
      if (!modal) return;
      document.getElementById('bankModalTitle').textContent = isEdit ? 'Editar Banco / Cartão' : 'Adicionar Banco / Cartão';
      if (!isEdit) {
        document.getElementById('bankForm')?.reset();
        document.getElementById('bankId').value = '';
        selectBankColor('#10B981');
      }
      toggleCreditFields();
      modal.classList.remove('hidden');
    };

    function editBank(id) {
      const b = banks.find(x => x.id === id);
      if (!b) return;
      document.getElementById('bankId').value = b.id;
      document.getElementById('bankKind').value = b.kind || 'account';
      document.getElementById('bankName').value = b.name;
      document.getElementById('bankInitialBalance').value = b.initialBalance || 0;
      document.getElementById('bankCreditLimit').value = b.creditLimit || 0;
      document.getElementById('bankDueDay').value = b.dueDay || 10;
      selectBankColor(b.color || '#10B981');
      window.openBankModal(true);
    }

    function saveBank(e) {
      e.preventDefault();
      const id = document.getElementById('bankId').value;
      const data = {
        name: document.getElementById('bankName').value.trim(),
        kind: document.getElementById('bankKind').value,
        initialBalance: parseFloat(document.getElementById('bankInitialBalance').value) || 0,
        creditLimit: parseFloat(document.getElementById('bankCreditLimit').value) || 0,
        dueDay: Math.min(31, Math.max(1, parseInt(document.getElementById('bankDueDay').value, 10) || 10)),
        color: document.getElementById('bankColor').value
      };
      if (id) {
        const idx = banks.findIndex(b => b.id === id);
        if (idx !== -1) banks[idx] = { ...banks[idx], ...data };
      } else {
        banks.push({ id: uid('b'), ...data });
      }
      saveData(); closeBankModal(); renderBanks(); applyFilters(); showToast('Banco/cartão salvo!');
    }

    const confirmDeleteBank = id => openConfirmModal('Excluir banco/cartão?', 'As movimentações vinculadas permanecerão no histórico.', () => {
      banks = banks.filter(b => b.id !== id);
      saveData(); renderBanks(); applyFilters(); showToast('Banco/cartão excluído.');
    });

    const setTxType = t => {
      document.getElementById('txType').value = t;
      const expBtn = document.getElementById('btnTypeExpense');
      const incBtn = document.getElementById('btnTypeIncome');
      expBtn.className = t === 'expense' ? 'py-2 rounded-lg text-sm font-semibold bg-white dark:bg-slate-900 text-rose-600 shadow-sm' : 'py-2 rounded-lg text-sm font-semibold text-slate-500';
      incBtn.className = t === 'income' ? 'py-2 rounded-lg text-sm font-semibold bg-white dark:bg-slate-900 text-emerald-600 shadow-sm' : 'py-2 rounded-lg text-sm font-semibold text-slate-500';
      document.getElementById('installmentsWrap').classList.toggle('hidden', t !== 'expense' || Boolean(document.getElementById('txId').value));
    };

    const closeTransactionModal = () => document.getElementById('transactionModal').classList.add('hidden');

    window.openTransactionModal = function(isEdit = false) {
      const modal = document.getElementById('transactionModal');
      if (!modal) return;
      if (!Array.isArray(banks) || banks.length === 0) {
        showToast('Cadastre um banco ou cartão primeiro.', 'error');
        window.openBankModal(false);
        return;
      }
      document.getElementById('transactionModalTitle').textContent = isEdit ? 'Editar Movimentação' : 'Nova Movimentação';
      if (!isEdit) {
        document.getElementById('transactionForm')?.reset();
        document.getElementById('txId').value = '';
        document.getElementById('txDate').value = new Date().toISOString().split('T')[0];
        document.getElementById('txInstallments').value = 1;
        document.getElementById('txShowFuture').checked = true;
        setTxType('expense');
      }
      modal.classList.remove('hidden');
    };

    function editTransaction(id) {
      const tx = transactions.find(t => t.id === id);
      if (!tx) return;
      document.getElementById('txId').value = tx.id;
      document.getElementById('txDescription').value = tx.description;
      document.getElementById('txAmount').value = tx.amount;
      document.getElementById('txDate').value = tx.date;
      document.getElementById('txCategory').value = tx.category;
      document.getElementById('txBankId').value = tx.bankId;
      setTxType(tx.type);
      window.openTransactionModal(true);
    }

    function addMonthsISO(isoDate, monthsToAdd) {
      const [y, m, d] = isoDate.split('-').map(Number);
      const dt = new Date(Date.UTC(y, (m - 1) + monthsToAdd, 1));
      const lastDay = new Date(Date.UTC(dt.getUTCFullYear(), dt.getUTCMonth() + 1, 0)).getUTCDate();
      const day = Math.min(d, lastDay);
      return `${dt.getUTCFullYear()}-${String(dt.getUTCMonth() + 1).padStart(2, '0')}-${String(day).padStart(2, '0')}`;
    }

    function saveTransaction(e) {
      e.preventDefault();
      const id = document.getElementById('txId').value;
      const type = document.getElementById('txType').value;
      const baseAmount = parseFloat(document.getElementById('txAmount').value);
      const baseDate = document.getElementById('txDate').value;
      const description = document.getElementById('txDescription').value.trim();
      const category = document.getElementById('txCategory').value;
      const bankId = document.getElementById('txBankId').value || banks[0]?.id;
      if (!bankId || Number.isNaN(baseAmount) || baseAmount <= 0) return showToast('Dados inválidos.', 'error');

      if (id) {
        const idx = transactions.findIndex(t => t.id === id);
        if (idx !== -1) transactions[idx] = { ...transactions[idx], description, amount: baseAmount, date: baseDate, category, bankId, type };
      } else {
        const installments = type === 'expense' ? Math.min(48, Math.max(1, parseInt(document.getElementById('txInstallments').value, 10) || 1)) : 1;
        const showFuture = document.getElementById('txShowFuture').checked;
        const perInstallment = Number((baseAmount / installments).toFixed(2));
        const remainder = Number((baseAmount - perInstallment * installments).toFixed(2));
        const countToCreate = showFuture ? installments : 1;

        for (let i = 0; i < countToCreate; i++) {
          const suffix = installments > 1 ? ` (${i + 1}/${installments})` : '';
          const amount = i === installments - 1 ? Number((perInstallment + remainder).toFixed(2)) : perInstallment;
          transactions.push({
            id: uid('t'),
            description: `${description}${suffix}`,
            amount,
            date: addMonthsISO(baseDate, i),
            category,
            bankId,
            type,
            status: i === 0 ? 'paid' : 'pending'
          });
        }
      }

      saveData(); closeTransactionModal(); renderBanks(); applyFilters(); showToast('Movimentação salva!');
    }

    const openConfirmModal = (title, msg, cb) => {
      document.getElementById('confirmModalTitle').textContent = title;
      document.getElementById('confirmModalMsg').textContent = msg;
      pendingConfirmCallback = cb;
      document.getElementById('confirmModal').classList.remove('hidden');
    };
    const closeConfirmModal = () => { document.getElementById('confirmModal').classList.add('hidden'); pendingConfirmCallback = null; };
    document.getElementById('confirmModalActionBtn').addEventListener('click', () => { if (pendingConfirmCallback) pendingConfirmCallback(); closeConfirmModal(); });

    const confirmDeleteTransaction = id => openConfirmModal('Excluir movimentação?', 'Essa ação não pode ser desfeita.', () => { transactions = transactions.filter(t => t.id !== id); saveData(); renderBanks(); applyFilters(); showToast('Movimentação excluída.'); });
    const resetToSampleData = () => openConfirmModal('Restaurar exemplos?', 'Substituir dados atuais.', () => { banks = getDefaultBanks(); transactions = getDefaultTransactions(); saveData(); renderBanks(); clearFilters(); showToast('Dados de exemplo restaurados.'); });
    const confirmClearAllData = () => openConfirmModal('Limpar tudo?', 'Apagar bancos, cartões e movimentações.', () => { banks = []; transactions = []; saveData(); renderBanks(); applyFilters(); showToast('Dados apagados.'); });

    function parseCSVLine(line, sep = ';') {
      const out = []; let cur = '', inQuotes = false;
      for (let i = 0; i < line.length; i++) {
        const ch = line[i];
        if (ch === '"') { if (inQuotes && line[i + 1] === '"') { cur += '"'; i++; } else inQuotes = !inQuotes; }
        else if (ch === sep && !inQuotes) { out.push(cur.trim()); cur = ''; }
        else cur += ch;
      }
      out.push(cur.trim());
      return out;
    }

    function parseBRNumber(raw) {
      const s = String(raw || '').replace(/R\$/g, '').replace(/\s+/g, '');
      return s.includes(',') ? parseFloat(s.replace(/\./g, '').replace(',', '.')) : parseFloat(s);
    }

    function exportCSV() {
      const list = getFilteredTransactions();
      if (!list.length) return showToast('Nada para exportar.', 'error');
      const header = 'Data;Descricao;Categoria;Tipo;Valor;Banco';
      const rows = list.map(t => {
        const bank = banks.find(b => b.id === t.bankId);
        const bankName = (bank ? bank.name : '').replace(/"/g, '""');
        const desc = (t.description || '').replace(/"/g, '""');
        return `${formatDateBR(t.date)};"${desc}";${t.category};${t.type};${Number(t.amount).toFixed(2).replace('.', ',')};"${bankName}"`;
      });
      const url = URL.createObjectURL(new Blob(['\uFEFF' + [header, ...rows].join('\n')], { type: 'text/csv;charset=utf-8;' }));
      const a = document.createElement('a'); a.href = url; a.download = 'financapro.csv'; a.click();
      setTimeout(() => URL.revokeObjectURL(url), 1000);
    }

    function importCSV(event) {
      const file = event.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = function (e) {
        const text = String(e.target.result || '').replace(/^\uFEFF/, '');
        const lines = text.split(/\r?\n/).filter(l => l.trim().length > 0);
        if (lines.length < 2) { showToast('Arquivo CSV vazio ou inválido.', 'error'); event.target.value = ''; return; }
        const sep = lines[0].includes(';') ? ';' : ',';
        let importedCount = 0;

        for (let i = 1; i < lines.length; i++) {
          const cols = parseCSVLine(lines[i], sep);
          if (cols.length < 5) continue;
          const [dateBR, description, categoryRaw, typeRaw, amountRaw, bankNameRaw] = cols;
          const category = categoryRaw || 'Outros';
          const normalizedType = String(typeRaw || '').toLowerCase();
          const type = (normalizedType === 'income' || normalizedType === 'receita') ? 'income' : 'expense';
          const amount = parseBRNumber(amountRaw);
          if (!dateBR || !description || Number.isNaN(amount)) continue;

          const parts = dateBR.split('/');
          const dateISO = parts.length === 3 ? `${parts[2]}-${parts[1].padStart(2, '0')}-${parts[0].padStart(2, '0')}` : dateBR;

          let targetBank = null;
          if (bankNameRaw) {
            targetBank = banks.find(b => b.name.toLowerCase() === bankNameRaw.toLowerCase());
            if (!targetBank) {
              targetBank = { id: uid('b'), name: bankNameRaw, kind: 'account', initialBalance: 0, creditLimit: 0, dueDay: 10, color: CATEGORY_COLORS[banks.length % CATEGORY_COLORS.length] };
              banks.push(targetBank);
            }
          } else {
            targetBank = banks[0] || (banks.push({ id: 'b_padrao', name: 'Conta Principal', kind: 'account', initialBalance: 0, creditLimit: 0, dueDay: 10, color: '#10B981' }), banks[0]);
          }

          transactions.push({ id: uid('t'), description, amount, date: dateISO, category, bankId: targetBank.id, type, status: 'paid' });
          importedCount++;
        }

        if (importedCount > 0) { saveData(); renderBanks(); applyFilters(); showToast(`${importedCount} movimentação(ões) importada(s)!`); }
        else showToast('Nenhuma linha válida encontrada no CSV.', 'error');
        event.target.value = '';
      };
      reader.readAsText(file, 'UTF-8');
    }

    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') {
        closeBankModal();
        closeTransactionModal();
        closeConfirmModal();
      }
    });

    document.addEventListener('DOMContentLoaded', () => {
      document.getElementById('btnNewBank')?.addEventListener('click', () => window.openBankModal(false));
      document.getElementById('btnNewTx')?.addEventListener('click', () => window.openTransactionModal(false));
      try {
        initTheme();
        loadData();
        renderBanks();
        applyFilters();
      } catch (err) {
        console.error('Erro ao inicializar FinançaPro:', err);
      }
    });
  </script>
</body>
</html>
