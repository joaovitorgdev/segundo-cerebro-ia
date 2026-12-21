<div align="center">

<img src=".github/readme/cabecalho.svg" width="880" alt="Segundo Cérebro: memória de longo prazo para o Claude Code e o Codex num cofre do Obsidian, via três hooks." />

</div>

> Memória de longo prazo para o **Claude Code** (e o Codex), guardada num cofre do **Obsidian**.
> Python puro: um arquivo e zero dependências.

![testes](https://github.com/joaovitorgdev/segundo-cerebro-ia/actions/workflows/ci.yml/badge.svg)

## O problema

Agentes de IA esquecem tudo a cada sessão. Por isso eles:
- repetem erros que você já resolveu **em outro projeto**;
- pedem de novo as mesmas preferências;
- perdem decisões de arquitetura tomadas semanas atrás.

## A solução

Três hooks do Claude Code ligam o agente a um cofre de notas Markdown:

```
 ┌──────────────┐  SessionStart      ┌──────────────────────────────┐
 │              │ ─────────────────▶ │ perfil + resumo do projeto   │
 │  Claude Code │  UserPromptSubmit  │ busca as 5 notas mais        │
 │   (agente)   │ ─────────────────▶ │ relevantes de TODOS projetos │
 │              │  Stop              │ obriga a registrar decisões, │
 │              │ ─────────────────▶ │ padrões e erros da entrega   │
 └──────────────┘                    └──────────────┬───────────────┘
                                                    ▼
                                   Cofre Obsidian (notas + grafo)
```

- **Recuperação (antes de cada pedido):** busca TF-IDF com stemming em português sobre todas as notas. Título, tags, resumo e corpo têm pesos diferentes, e há um bônus para notas do projeto atual. Não usa banco vetorial nem API paga.
- **Registro (ao fim de cada entrega):** o hook `Stop` detecta se houve edição de código e pede ao agente um JSON com o que é **reutilizável**. O script transforma o JSON em notas atômicas ligadas por `[[wikilinks]]`.
- **Organização:** projetos, decisões (com motivo), padrões, preferências, stack, aprendizados e sessões, cada tipo com uma cor no grafo do Obsidian.

### Também cobre

- **Sessões longas (hook `PreCompact`):** antes do Claude Code compactar o contexto, o script guarda um checkpoint com os últimos pedidos, os arquivos editados e a última resposta. Depois do compact, o `SessionStart` (com `source=compact`) o injeta de volta, e o agente continua de onde parou.
- **Correções viram regras:** quando o pedido soa como correção ("não, …", "eu já disse", "não use…", "a partir de agora…"), ela vai para `04-Preferencias/Correcoes do Usuario.md`. O agente é instruído a travar as duradouras como preferência com `regra: sim`. As regras travadas entram no início de **toda** sessão, mesmo quando a busca não as traria.
- **Mapa do código:** se o projeto tiver `graphify-out/GRAPH_REPORT.md` (gerado pelo graphify), o resumo e os nós centrais do grafo entram no início da sessão. Assim o agente consulta o mapa antes de varrer o código.

## Em uso real

<div align="center">

<img src=".github/readme/notas.svg" width="880" alt="Notas no cofre em 05/12/2026: 775 aprendizados, 581 padrões, 438 decisões e 374 sessões, em 27 projetos." />

</div>

Contagem de 05/12/2026, depois de ~6 semanas de uso diário em 27 projetos (Python, FastAPI, automação de vídeo, jogos). Os números crescem a cada entrega: no fim de novembro eram cerca de 1.400 notas atômicas, número citado no post do LinkedIn.

| Tipo | Notas |
|---|---|
| Aprendizados (armadilha → causa → solução) | 775 |
| Padrões reutilizáveis | 581 |
| Decisões com motivo | 438 |
| Sessões registradas | 374 |

**De onde vêm esses números:** ninguém escreve essas notas à mão. Cada entrega concluída pelo agente (uma tarefa, não um commit) gera 1 nota de sessão e, em média, ~5 notas atômicas (decisões, padrões e aprendizados). Em média, ~8 entregas por dia, somando Claude Code e Codex em vários projetos ao mesmo tempo. Só 4 sessões vieram de importação inicial (backfill) de projetos anteriores. O cofre em si fica fora deste repositório: aqui está só o código.

**Exemplo:** num projeto, o agente descobriu que o TikTok bloqueia o IP depois de ~10 páginas seguidas. Semanas depois, em outro projeto, o aviso chegou **antes** da primeira requisição.

## Como usar

```bash
git clone https://github.com/joaovitorgdev/segundo-cerebro-ia.git MeuCerebro
# abra a pasta MeuCerebro como cofre no Obsidian (opcional; são só arquivos .md)
```

Adicione os hooks no `~/.claude/settings.json`, trocando o caminho pelo seu:

```json
{
  "hooks": {
    "SessionStart":     [{ "hooks": [{ "type": "command", "command": "python \"/caminho/MeuCerebro/_Sistema/cerebro.py\" hook-session" }] }],
    "UserPromptSubmit": [{ "hooks": [{ "type": "command", "command": "python \"/caminho/MeuCerebro/_Sistema/cerebro.py\" hook-prompt" }] }],
    "Stop":             [{ "hooks": [{ "type": "command", "command": "python \"/caminho/MeuCerebro/_Sistema/cerebro.py\" hook-stop" }] }],
    "PreCompact":       [{ "hooks": [{ "type": "command", "command": "python \"/caminho/MeuCerebro/_Sistema/cerebro.py\" hook-compact" }] }]
  }
}
```

Para o Codex, use `--agente codex`. Comandos manuais:

```bash
python _Sistema/cerebro.py recall "deploy fastapi ubuntu"   # o que eu já sei sobre isso?
python _Sistema/cerebro.py registrar --arquivo entrega.json # grava uma entrega
python _Sistema/cerebro.py semear ~/projetos/*              # cria notas de projetos existentes
python _Sistema/cerebro.py reindex                          # regenera o Painel.md
```

## Decisões de projeto

- **Por que TF-IDF e não embeddings?** Com ~2 mil notas curtas, a busca léxica com pesos por campo acerta o que importa: nomes de ferramentas, erros e projetos. Ela roda em milissegundos e funciona offline. Embeddings entram quando o volume ou a busca por sinônimos pedirem.
- **Por que hooks e não uma ferramenta MCP?** O agente não precisa *lembrar de lembrar*. A memória é injetada sempre, e o registro é cobrado no fim de cada entrega.
- **Por que só a biblioteca padrão do Python?** Um único arquivo que roda em qualquer máquina com Python 3.10+, sem `pip install`.
- **Hooks nunca quebram o agente:** qualquer erro vai para o `_Sistema/log.txt` e o hook sai em silêncio.

## Lições que se contradizem

Nada é apagado. Se o agente registra uma lição que contradiz outra, ele informa `"substitui": "<título da antiga>"`:

- a nota antiga ganha `substituida_por: [[nova]]` e uma seção "Substituída", mas o texto fica como histórico;
- a nova ganha `substitui: [[antiga]]`, e o grafo do Obsidian mostra a ligação;
- na busca, a antiga vale 30% do peso e aparece marcada "⚠️ SUBSTITUÍDA por …", e notas recentes ganham até +15%.

Por que não reescrever: o agente pode errar ao julgar uma contradição, e muitas são de contexto (SQLite num projeto, Postgres em outro). Apagando, o erro some sem ninguém ver; marcando, dá para conferir e desfazer.

## Limitações conhecidas

- **Contradição não é detectada sozinha:** quem marca a substituição é o agente, quando percebe o conflito com uma nota que o cérebro trouxe. Duas lições conflitantes que ele não ligou continuam lado a lado (a mais recente pesa um pouco mais).

- **Stemmer simples:** tira o plural e corta a palavra em 6 letras. É rápido e junta variações ("deploy", "deployment"), mas pode juntar palavras diferentes ("importar" e "importante"). O limite mínimo de relevância (2 termos em comum ou um termo no título/tags) segura a maior parte dos falsos positivos.
- **Sem sinônimos:** "OOM" e "estouro de memória" não se encontram. É o caso em que embeddings ganhariam.
- **Detector de correções por regex:** ele pega as formas comuns em português, mas deixa passar correções indiretas ("hmm, prefiro do outro jeito"). Também pode disparar à toa; nesse caso o agente só não registra nada.
- **Checkpoint só no Claude Code:** o Codex recebe as regras e o mapa do código, mas não tem o hook `PreCompact`.
- **Próximo passo:** um conjunto de ~30 pares (pedido → nota esperada) nos testes para medir Recall@5 a cada mudança de pesos ou de stemmer.

## Testes

```bash
pip install pytest && pytest -q
```

O teste principal faz o ciclo completo: registra uma entrega no *projeto A* e confere que a lição aparece ao pedir algo parecido no *projeto B*.

## Licença

MIT
