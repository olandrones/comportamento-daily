# SOP — Gestão de Dados do Board Comportamento

## 🎯 Objetivo

Garantir padrão na gestão de dados do board Comportamento.

---

## 📋 Regras de Ouro

1. **`index.html` É a fonte de dados do live** — O array `const questions = [...]` em `index.html` controla o que aparece na página. Editar HTML é NECESSÁRIO quando você quer adicionar/reordenar provocações.
2. **Markdown é referência humana, não fonte** — `perguntas_coaching.md` é mantido em sync para o Renato ler/auditar, mas a página NÃO lê dele. Respostas auto-salvam no JSONBin (`6a290304`) via textarea.
3. **Cron Coach Pessoal (21h, ce5681504aca)** — Deve:
   - Ler o JSONBin (últimas respostas)
   - Gerar 2-5 novas provocações baseadas nas respostas
   - Editar `index.html` (append no array) + commitar
   - Atualizar `perguntas_coaching.md` em sync
   - Atualizar `perguntas_anteriores.md` se mover perguntas respondidas pra lá

---

## 🏗️ Arquitetura do Board (ATUALIZADA 10/06/2026)

```
comportamento-daily/
├── index.html              ← Template + FONTE DE DADOS (const questions inline)
├── perguntas_coaching.md   ← Referência humana (sync manual com HTML)
├── perguntas_anteriores.md ← Histórico de perguntas movidas/swap
├── DATA_MANAGEMENT_SOP.md  ← Este arquivo
└── .git/                   ← Workdir real (olandrones/comportamento-daily)
```

**Fluxo de dados:**
1. Usuário digita na textarea → debounce 1.2s → PUT no JSONBin (`6a290304`)
2. No load, página busca `JSONBin/latest` → popula `questions[i].response` e marca `status='answered'`
3. Manchete e contadores são re-renderizados dinamicamente via JS
4. Cron 21h processa novas respostas → gera provocações → edita HTML → commit + push

---

## 📝 Estrutura de Dados (HTML inline)

```js
{ id: 'A1', cat: 'acao', catLabel: '🎯 Ação', status: 'answered', date: 'YYYY-MM-DD', attempts: 1,
  text: '...', response: '...', diagnosis: '...' }
```

| Campo | Tipo | Notas |
|---|---|---|
| `id` | string | único, kebab ou 'A1'/'V3'/'M2' |
| `cat` | enum | `acao` / `visao` / `momentum` |
| `catLabel` | string | emoji + nome pra badge |
| `status` | enum | `open` / `answered` / `contextualized` |
| `date` | string | YYYY-MM-DD (data de criação) |
| `attempts` | number | quantas vezes a pergunta foi reformulada |
| `text` | string | a provocação em si |
| `response` | string | resposta do Renato (vazia = null) |
| `diagnosis` | string | diagnóstico da Lyriane (opcional) |

---

## 🔄 Fluxo de Trabalho

### Agente Coach Pessoal (cron 21h Manaus, ce5681504aca)

1. Carregar `index.html` e fazer parse do array `questions`
2. Chamar `loadRespostasBin()` (mesma função no JS) e identificar respostas NOVAS desde último run
3. Para cada resposta nova:
   - Atualizar `questions[i].response` e `status='answered'`
   - Gerar 1-2 novas provocações (`A#` / `V#` / `M#` por categoria)
4. Append novas provocações no array (sem remover antigas)
5. Atualizar manchete (se padrão geral mudou)
6. Atualizar `perguntas_coaching.md` em sync
7. Commit + push
8. **NÃO deletar** perguntas antigas — cresce, não poda (mesmo padrão do `aprofundar.html`)

### Agente de Manutenção (cron 9h, b17ebb354749)

1. Verificar se `index.html` tem o array válido (parse JSON OK)
2. Verificar se `perguntas_coaching.md` está em sync com HTML
3. Verificar se GitHub Pages está no ar (200 OK)
4. Verificar se JSONBin está respondendo

---

## 🚫 O Que Não Fazer

- ❌ **Editar `index.html` para mudar VISUAL** sem justificativa (template é sagrado)
- ❌ **Editar `index.html` para mudar DADOS** sem atualizar `perguntas_coaching.md` em sync
- ❌ **Deletar perguntas antigas** — cresce, não poda
- ❌ **Confundir as 3 fontes:** HTML (live), JSONBin (respostas), MD (referência)
- ❌ **Usar repo daridaclaw** (renato é olandrones)
- ❌ **Hardcodar contadores no HTML** — usar `document.getElementById('count-X')` dinâmico

---

## 🎯 3-Copy Trap (CUIDADO)

| # | Path / URL | Role | Trust |
|---|-----------|------|-------|
| 1 | `E:\00 - Hermes System\repos\comportamento-daily\` | **SOURCE OF TRUTH** — workdir, .git aqui, push vai daqui | ✅ |
| 2 | `C:\Users\Darida\clone-comportamento\` | Clone local RENATO (stale, último commit 29/05) | ❌ não usar |
| 3 | `https://olandrones.github.io/comportamento-daily/` | Live GitHub Pages | 📖 |
| 4 | `E:\01 - Team Claw\hermes  - Lyriane\comportamento\` | Pasta legada em `team-claw-memory` (NÃO é o repo) | ❌ deprecated |

**Sempre:** editar em #1, push vai pra #3, esperar 30-90s pro CDN atualizar, verificar com `curl -sI ?v=timestamp` antes de declarar sucesso.

---

*Atualizado: 10/06/2026 (após Lyriane ver que 3 respostas de hoje no JSONBin não foram processadas pelo cron 21h)*
