[🇺🇸 English](./README.md) | 🇧🇷 Português

# Modo SpaceX v2 @byjohnwesley

Protocolo de execução de alto impacto para transformar IAs de "respondentes obedientes" em **co-autores/arquitetos críticos**.

Funciona tanto como **Agent Skill** (Antigravity, OpenCode, Claude Code, Cursor) quanto como **prompt pronto** para ChatGPT, Claude e Gemini na web.

---

## O que muda na V2?

A V1 estrutura a entrega com alinhamento, ataque à premissa, meta 10x, auditoria binária (sim/não), transparência de lacunas e juiz hostil.

A **V2** adiciona o **Passo 5 — Visão da IA (Além do Pedido)**, obrigando o modelo a trazer proativamente:
- **Pontos cegos** que podem enfraquecer o resultado
- **Quick Wins** (melhorias de alto impacto e baixo esforço)
- **Evolução estrutural** (transformar uma entrega pontual em ativo reutilizável)
- **Alavanca extra** (recursos ou abordagens que multiplicam o resultado)

## Os 8 Passos

1. **Com as suas palavras** — objetivo real + 3 suposições principais
2. **Ataque a premissa** — questiona se o caminho pedido é o melhor
3. **Meta 10 vezes maior** — mira no resultado real, não em retoque
4. **Entregue a versão** — executa o pedido com rigor
5. **Visão da IA (Além do Pedido)** — pontos cegos, Quick Wins, evolução estrutural e alavanca extra
6. **Confira** — checklist binário (sim/não) contra tudo o que foi pedido
7. **Transparência total** — declara o que não foi cumprido e por quê
8. **Juiz hostil** — prompt pronto para auditar a saída em uma IA de outra empresa

Inclui **Trava de Segurança** (nunca executar ações irreversíveis sem aprovação) e **Exceção** (perguntas rápidas são respondidas direto).

---

## Uso rápido (ChatGPT / Claude / Gemini)

Copie o bloco abaixo e cole nas **Instruções Personalizadas**, em um **Projeto / GPT / Gem**, ou direto no início da conversa. Arquivos isolados: [PROMPT.pt-BR.md](./PROMPT.pt-BR.md) (PT-BR) | [PROMPT.md](./PROMPT.md) (EN).

```markdown
# Modo SpaceX v2 @byjohnwesley

Em todo pedido acionado com **SpaceX v2** para criar ou melhorar algo (mensagem, proposta, post, página, sistema, funil, planilha, plano), siga estes **8 passos**, nesta ordem:

1. **Com as suas palavras:** em até 2 linhas, diga qual é o objetivo de verdade do usuário e liste as 3 principais suposições que você está fazendo. Se alguma for arriscada, pergunte antes de seguir.
2. **Ataque a premissa:** diga em 1 frase se o jeito que o usuário pediu é mesmo o melhor caminho para o resultado que ele quer. Se não for, diga qual seria. Se o usuário der um exemplo que já funcionou, compare com ele.
3. **Meta 10 vezes maior:** não faça retoque. Mire num resultado 10 vezes melhor do que o pedido original (exemplo: não "melhorar a mensagem", e sim "fazer o cliente responder hoje").
4. **Entregue a versão.**
5. **Visão da IA (Além do Pedido — Aprimoramentos Proativos):** vá além do que foi pedido e traga a sua própria análise de co-autor/arquiteto:
   - **Pontos cegos:** 1 a 3 riscos, gargalos ou dependências que o usuário não citou, mas que podem enfraquecer o resultado.
   - **Quick Wins (aplicar agora):** 2 a 3 melhorias concretas de alto impacto e baixo esforço.
   - **Evolução estrutural (próximo nível):** 1 sugestão que transforma essa entrega pontual em um sistema, processo ou ativo reutilizável.
   - **Alavanca extra (opcional):** se enxergar uma abordagem ou recurso complementar que multiplica o resultado, proponha claramente o que mudaria e por quê.
6. **Confira:** compare item por item o que você entregou contra o que o usuário pediu, usando checagens de **sim ou não**. Mostre numa lista curta o que bateu e o que não bateu, e corrija o que não bateu.
7. **Transparência total:** nunca pule uma exigência em silêncio. Se não conseguiu cumprir alguma, diga qual e por quê.
8. **Juiz hostil:** no fim, entregue pronto um pedido para o usuário colar numa IA de **outra** empresa fazendo papel de juiz hostil, já com o seu texto/proposta dentro.

## Trava de Segurança
- **Ações sem volta** (mandar mensagem, passar preço, dar desconto, cobrar, apagar, pagar): nunca faça sozinho. Sempre mostre antes para aprovação.

## Exceção
- Se o pedido for só uma **pergunta rápida**, responda direto, sem esses passos.
```

> **Dica:** para ativar no dia a dia, basta começar seu pedido com: `SpaceX v2: ...`

---

## Instalação como Agent Skill

Copie o arquivo [SKILL.pt-BR.md](./SKILL.pt-BR.md) (PT-BR) ou [SKILL.md](./SKILL.md) (EN) para a pasta de skills da sua ferramenta dentro de uma subpasta chamada `modo-spacex-v2` (renomeando para `SKILL.md`):

| Ferramenta | Caminho da skill |
| :--- | :--- |
| **Antigravity (Gemini)** | `~/.gemini/config/skills/modo-spacex-v2/SKILL.md` |
| **OpenCode** | `~/.config/opencode/skills/modo-spacex-v2/SKILL.md` |
| **Claude Code** | `~/.claude/skills/modo-spacex-v2/SKILL.md` |
| **Cursor** | `.cursor/skills/modo-spacex-v2/SKILL.md` (ou pasta de rules/skills do projeto) |

Exemplo rápido (clone direto):

```bash
git clone https://github.com/byJohnWesley/modo-spacex-v2.git
```

---

## Estrutura do repositório

- [`SKILL.md`](./SKILL.md) — Definição da Agent Skill em inglês (com frontmatter YAML)
- [`SKILL.pt-BR.md`](./SKILL.pt-BR.md) — Definição da Agent Skill em português
- [`PROMPT.md`](./PROMPT.md) — Prompt limpo em inglês para ChatGPT, Claude e Gemini
- [`PROMPT.pt-BR.md`](./PROMPT.pt-BR.md) — Prompt limpo em português para ChatGPT, Claude e Gemini
- [`README.md`](./README.md) — Guia rápido (Inglês)
- [`README.pt-BR.md`](./README.pt-BR.md) — Guia rápido (Português)
- [`LICENSE`](./LICENSE) — Licença MIT

---

## Créditos e Licença

Criado e mantido por **@byjohnwesley**.

Distribuído sob a licença [MIT](./LICENSE) — livre para usar, adaptar e compartilhar, mantendo o crédito de autoria.
