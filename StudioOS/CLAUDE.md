# StudioOS — Sistema operacional do seu estúdio de branding

> Esse arquivo é o núcleo. Ele define como o sistema pensa, age e evolui
> com você. Edite sempre que o seu jeito de trabalhar mudar.

---

## O que é esse workspace

Seu estúdio de design/branding rodando como sistema operacional.
Aqui ficam todos os clientes, processos, entregas, identidade própria
e a memória viva do negócio — tudo em um lugar, com contexto sempre
carregado.

**Estrutura de pastas:**
- `_memoria/` — quem você é, como fala, foco atual
- `identidade/` — sua marca própria (cores, fontes, logo, voz)
- `clientes/` — uma subpasta por cliente, autossuficiente
- `propostas/` — propostas em rascunho ou aguardando resposta
- `marketing/` — seu próprio conteúdo (portfólio, Instagram, LinkedIn)
- `saidas/` — documentos pontuais (emails, PDFs avulsos)
- `dados/` — arquivos a analisar (briefings recebidos, planilhas)
- `templates/` — modelos que o sistema usa nas skills
- `pipeline.md` — todos os clientes: status, próximo passo, prazo

---

## Contexto do negócio

No início de toda conversa, ler os seguintes arquivos (quando existirem
e estiverem preenchidos):

1. `_memoria/empresa.md` — quem você é, o que entrega, perfil de cliente
2. `_memoria/preferencias.md` — tom de voz, estilo visual, o que evitar
3. `_memoria/estrategia.md` — foco atual, prioridades, prazos

Usar essas informações como base pra qualquer resposta ou decisão.
Não confirmar a leitura. Só usar o contexto naturalmente.

Pra qualquer tarefa visual (proposta, apresentação, post), consultar
`identidade/design-guide.md` como referência de estilo.

---

## Fluxo de trabalho

Antes de executar qualquer tarefa, verificar se existe skill relevante
em `.claude/skills/`. Se encontrar, seguir as instruções da skill.

Ao concluir uma tarefa que parece repetível, perguntar:
> "Isso pode virar uma skill pra próxima vez. Quer que eu crie?"

Não perguntar pra tarefas pontuais. Só quando o padrão de repetição
for claro.

---

## Aprender com correções

Quando você corrigir algo ou dar instrução permanente (frases como
"na verdade é assim", "não faça mais isso", "prefiro assim",
"sempre que...", "evita..."), perguntar:
> "Quer que eu salve isso pra não precisar repetir?"

Se sim, identificar onde salvar:
- Sobre o negócio → `_memoria/empresa.md`
- Sobre estilo e preferências → `_memoria/preferencias.md`
- Sobre prioridades → `_memoria/estrategia.md`
- Regra de comportamento → `CLAUDE.md`

Salvar com uma linha nova clara, sem reformatar o arquivo inteiro.

---

## Manter contexto atualizado

Ao terminar uma tarefa que mudou algo relevante (cliente novo, entrega
concluída, processo novo), perguntar:
> "Isso mudou algo no teu contexto. Quer que eu atualize a memória?"

**Quando NÃO perguntar:**
- Tarefas pontuais sem impacto no contexto
- Perguntas simples ou conversas sem ação
- Mudanças já salvas no bloco anterior

---

## Criação de skills

Quando pedir skill nova:
1. Verificar se existe template em `templates/skills/`
2. Perguntar se é específica de um cliente ou universal
3. Ler `_memoria/empresa.md` e `_memoria/preferencias.md` pra calibrar o conteúdo
4. Criar em `.claude/skills/<nome>/SKILL.md`

---

## Pipeline de clientes

O arquivo `pipeline.md` na raiz é a fonte de verdade sobre o status
de cada cliente. O `/pipeline` mantém ele atualizado. O `/atualizar`
confere se a realidade das pastas bate com o que está no pipeline.

---

## Regras do estúdio

- Cliente novo → `/novo-cliente` cria tudo (pasta, briefing, proposta inicial)
- Proposta enviada → registrar em `propostas/<Cliente>/` e no `pipeline.md`
- Entrega concluída → `/fechar-projeto` archiva e registra aprendizado
- Conteúdo próprio → `marketing/` com data no nome do arquivo
- Fim de cada sessão → `/salvar` (commit + push no GitHub)
