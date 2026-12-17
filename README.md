# Roteiro — Do zero ao app com as skills do Matt Pocock (Claude Code)

> **Como usar:** este roteiro leva uma ideia de software até código rodando passando por quatro skills, nesta ordem:
>
> **`/grill-with-docs` → `/to-spec` → `/to-tickets` → `/implement`**
>
> Em todo o texto, o que está entre `<colchetes angulares>` é um espaço a preencher com os dados do seu projeto antes de colar o prompt.

Não existe "resposta certa" para o app; o que importa é a qualidade das decisões e o caminho entre elas.

**Variáveis do projeto** (defina uma vez e reutilize nos prompts):

| Variável | O que é | Exemplo |
| --- | --- | --- |
| `<descrição>` | O que o app é e para quem | "Um app que permite X fazer Y" |
| `<slug>` | Nome do projeto em minúsculas e com hífens, usado nas pastas de `.scratch/` | `meu-projeto` |
| `<stack>` | Linguagem, framework e ferramenta de testes | "Python + Flask + pytest" |
| `<pasta-do-app>` | Pasta onde fica o código | `app/` |
| `<persistência>` | Como os dados são guardados | "arquivo JSON local" |
| `<restrições>` | Decisões já tomadas que não precisam ser discutidas | "sem login, sem banco de dados" |

### Variáveis em branco: o agente pesquisa e você escolhe

Se você ainda não decidiu alguma variável (`<slug>`, `<stack>`, `<pasta-do-app>`, `<persistência>`, `<restrições>` etc.), deixe-a em branco e cole o bloco abaixo **junto do prompt inicial do grilling (etapa 1)**, logo depois das restrições:

```
Se alguma das variáveis acima estiver vazia, não preenchida ou ainda entre <colchetes angulares> (por exemplo: slug, stack, pasta do app, persistência, restrições), NÃO escolha por mim nem invente um valor. Para cada uma delas:
1. Pesquise (na web, se tiver acesso) as melhores soluções possíveis para o meu projeto, considerando a descrição dele.
2. Apresente as opções com prós, contras e a sua recomendação.
3. Espere eu escolher a que mais combina com o projeto antes de seguir adiante.
4. Depois que eu escolher, grave o valor escolhido no AGENTS.md, no lugar do respectivo <colchete>.
Só depois de todas as variáveis estarem definidas, continue o grilling.
```

---

## 0. Setup

### 0.0 Gravar as variáveis no AGENTS.md

Copie o `AGENTS.md` deste roteiro para a raiz do projeto e substitua os `<colchetes>` pelas variáveis do projeto (a tabela do início explica cada uma). Variável ainda não decidida pode ficar em branco: o bloco "Variáveis em branco" (acima) faz o agente pesquisar opções e gravar a sua escolha no mesmo arquivo.

O `AGENTS.md` fica guardado no projeto, e o `CLAUDE.md` o importa com `@AGENTS.md` (passo 0.3). Assim o agente lê as variáveis em toda sessão, e você usa os mesmos valores nos prompts sem se preocupar em lembrá-los.

### 0.1 Abrir o Claude Code no projeto

1. Crie (ou abra) a pasta do projeto e inicialize o git, se ainda não houver: `git init`.
2. Abra um terminal **dentro da pasta do projeto** e rode `claude`.
3. Escolha o modelo com `/model` (use o melhor modelo disponível no seu plano; modelos mais fracos seguem mal as skills longas).

> 💡 Não é preciso GitHub nem Issues. A spec e as issues serão **arquivos markdown locais**, na pasta `.scratch/` do projeto.

### 0.2 Instalar as skills no lugar certo

O Claude Code procura skills de projeto em **`.claude/skills/<nome-da-skill>/SKILL.md`**. Cada skill é uma pasta; o nome da pasta vira o comando `/nome` no chat.

Vamos instalar **só as 9 skills** que este fluxo usa. As 4 etapas chamam outras skills por baixo: o `grill-with-docs` usa o `grilling` e o `domain-modeling`, e o `implement` usa o `tdd` e o `code-review`. O `setup-matt-pocock-skills` configura o repositório.

Cole no **terminal**, na raiz do projeto:

```bash
git clone -q https://github.com/mattpocock/skills /tmp/mp-skills
git -C /tmp/mp-skills checkout -q 5863806dd4e15c63174bee4e7515a4256792ecfa
mkdir -p .claude/skills
for s in productivity/grilling \
         engineering/grill-with-docs engineering/domain-modeling \
         engineering/setup-matt-pocock-skills engineering/to-spec engineering/to-tickets \
         engineering/implement engineering/tdd engineering/code-review; do
  cp -r "/tmp/mp-skills/skills/$s" .claude/skills/
done
ls .claude/skills
```

Saída esperada (9 pastas):

```
code-review  domain-modeling  grill-with-docs  grilling  implement  setup-matt-pocock-skills  tdd  to-spec  to-tickets
```

> 💡 Se `/grill-with-docs` não aparecer quando você digitar `/` no chat: saia (`/exit`) e rode `claude` de novo na raiz do projeto.

### 0.3 Configurar o repositório para as skills

As skills precisam saber **onde ficam as issues**. Neste roteiro elas ficam em **arquivos markdown locais** (pasta `.scratch/`), e não nas Issues do GitHub. Essa escolha já vai no prompt.

No chat do Claude Code, cole assim:

```
/setup-matt-pocock-skills Já está tudo decidido. Não precisa perguntar nem pedir confirmação do rascunho, pode escrever direto:
- Issue tracker: Local markdown. A spec e as issues ficam em arquivos markdown locais em .scratch/. NÃO use o GitHub Issues nem o gh, mesmo que o git remote aponte para o GitHub.
- Domain docs: single-context.
- Arquivo a editar: CLAUDE.md (crie se não existir). Garanta que o CLAUDE.md tenha a linha `@AGENTS.md`, para importar as regras do AGENTS.md.
- Acrescente em docs/agents/issue-tracker.md como fechar uma issue: ao concluir, marque os critérios de aceite com [x] e troque a linha Status para "done".
Responda em português.
```

Ao final, confiram que existe o arquivo `docs/agents/issue-tracker.md` falando em **Local Markdown** e que o `CLAUDE.md` tem a linha `@AGENTS.md` e ganhou a seção `## Agent skills`.

### 0.4 Salvar o setup

```bash
git add -A && git commit -m "Setup das skills"
```

> 💡 O commit é só local. Não é preciso `git push`.

✅ **Checklist do setup:** Claude Code aberto na raiz do projeto ✔ · modelo escolhido ✔ · 9 skills em `.claude/skills` ✔ · `/setup-matt-pocock-skills` com issues locais ✔ · commit ✔

---

## 1. Grilling

🎯 **Objetivo:** o agente entrevista você até estar decidido **o que** é o app. Ele faz as perguntas em rodadas e traz uma recomendação em cada uma. Você pode aceitar, recusar ou discutir. Conforme você responde, ele registra os termos do domínio em `GLOSSARY.md` e, só quando a decisão for difícil de reverter, propõe um ADR em `docs/adr/`.

**Prompt inicial** — preencha as variáveis e cole no chat:

```
/grill-with-docs <descrição>. O repositório ainda não tem código.

Restrições já decididas — NÃO precisam ser discutidas:
- Stack: <stack>. O app fica na pasta <pasta-do-app>.
- Persistência: <persistência>.
- As regras de negócio ficam num módulo separado da interface, testável sem a camada de interface/HTTP.
- <restrições de interface, ex.: CSS próprio, mobile-first, sem biblioteca de UI>
- <outras restrições>

Priorize as decisões de maior impacto no produto e na experiência do usuário (quais são as entidades principais, o que o usuário consegue fazer com elas, o que aparece na tela e como) e deixe detalhes cosméticos para o fim. Responda em português.
```

**Dicas:**
- Pense antes de responder. "Sim" aceita a recomendação do agente.
- Pode responder várias perguntas de uma vez: `Q1 sim, Q2 não — quero X, Q3 sim`.
- Não sabe responder? Peça: `explique as opções da Q3 com um exemplo`.

**Para encerrar o grilling** quando já houver decisões suficientes, mesmo que o agente ainda tenha perguntas, digite o comando abaixo. NÃO FECHE A SESSÃO E NÃO USE O COMANDO /clear!

```
Vamos encerrar o grilling aqui. Liste as decisões que tomamos e assuma suas recomendações para o que ficou em aberto.
```

---

## 2. Spec

🎯 **Objetivo:** transformar a conversa numa spec salva como **arquivo markdown local**, em `.scratch/<slug>/spec.md`.

> ⚠️ **Use a mesma sessão** do grilling. A spec é escrita a partir do que foi conversado.

```
/to-spec Escreva a spec em português, a partir das decisões do grilling acima. As seams de teste devem ficar no módulo de regras de negócio (sem a camada de interface/HTTP). Salve a spec em .scratch/<slug>/spec.md.
```

O agente vai confirmar as seams de teste com você e depois criar o arquivo.

📝 **Abra o `.scratch/<slug>/spec.md`** no seu editor e confira se ele reflete o que foi decidido. Ele vai ser usado nas próximas etapas.

---

## 3. Tickets + DAG

🎯 **Objetivo:** quebrar a spec em tickets verticais (cada um entrega algo que funciona de ponta a ponta) e **enxergar as dependências** entre eles como um **grafo direcionado acíclico (DAG)**.

> Por que um DAG? Cada ticket diz quais outros o **bloqueiam**. Se desenharmos "A bloqueia B" como uma seta `A → B`, o resultado tem que ser um grafo **sem ciclos**. Um ciclo significaria que nenhum dos tickets envolvidos consegue começar. Os nós sem setas chegando formam a **fronteira**: é o que dá para implementar agora.

Cada ticket vira **uma issue local**: um arquivo em `.scratch/<slug>/issues/`, numerado a partir de `01` (ex.: `01-esqueleto-do-app.md`).

````
/to-tickets Quebre a spec em .scratch/<slug>/spec.md em tickets pequenos, escritos em português. O primeiro ticket deve ser o esqueleto do app (<stack> em <pasta-do-app>, com a estrutura mínima, uma tela/rota inicial vazia e um teste passando).

Depois de criar os arquivos das issues em .scratch/<slug>/issues/, monte o grafo direcionado acíclico (DAG) das dependências em Mermaid:
- use `graph TD`, com um nó por issue rotulado "NN título curto" (NN é o número do arquivo da issue);
- desenhe uma aresta A --> B quando A bloqueia B (a seta vai de quem bloqueia para quem é bloqueado);
- confira que não há ciclos; se houver, corrija o "Blocked by" das issues antes de desenhar;
- destaque com classDef os nós da fronteira (sem bloqueios em aberto), que podem começar já.

Salve o grafo em .scratch/<slug>/dag.md, dentro de um bloco ```mermaid, e mostre o mesmo grafo aqui no chat.
````

O agente vai propor a quebra e perguntar se a granularidade e os bloqueios estão certos. **Pense antes de aprovar.**

👀 Depois, abra a pasta `.scratch/<slug>/issues/` e leia as issues criadas. O grafo fica em `.scratch/<slug>/dag.md`. Se ele aparecer só como código, cole o bloco em [mermaid.live](https://mermaid.live) para vê-lo desenhado. Exemplo do formato esperado:

```mermaid
graph TD
  T01["01 Esqueleto do app"] --> T02["02 Criar entidade principal"]
  T02 --> T03["03 Adicionar itens"]
  T03 --> T04["04 Alterar estado do item"]
  T02 --> T05["05 Persistir dados"]
  classDef fronteira fill:#d1fae5,stroke:#059669,stroke-width:2px
  class T01 fronteira
```

---

## 4. Implementação

🎯 **Objetivo:** implementar issues **seguindo o DAG**: comece pela fronteira e siga as setas.

> 💡 **Comece uma sessão nova** para implementar (`/clear`, ou saia e rode `claude` de novo). As issues e a spec já têm tudo o que o agente precisa, e um contexto limpo trabalha melhor.

### Uma issue

```
/implement a issue 01 de .scratch/<slug>/issues/
```

### Várias issues — **sempre em sequência, nunca em paralelo**

Liste as issues **na ordem do DAG** (quem bloqueia vem antes):

```
/implement as issues 01, 02 e 03 de .scratch/<slug>/issues/

Implemente essas issues UMA DE CADA VEZ, na ordem em que estão listadas. Regras:
1. Antes de começar, confira a ordem com o DAG em .scratch/<slug>/dag.md: cada issue só pode vir depois de todas as que a bloqueiam (já com Status "done" ou listadas antes dela). Se a ordem violar o DAG, pare e me diga.
2. Para cada issue: crie um subagente que irá ler o arquivo da issue → diga o título → implemente com TDD → rode os testes até passarem → faça o code-review → marque os critérios de aceite com [x] e troque o Status da issue para "done" → faça commit com a mensagem "<título da issue> (issue NN)" → encerre o subagente → só então o coordenador começa a próxima.
3. Nada em paralelo: subagentes estão liberados, porém não trabalhe em duas issues ao mesmo tempo.
4. Se uma issue travar, pare e me avise. Não pule para a próxima.
```

### Ver o app rodando e rodar os testes

Use os comandos da sua stack. Exemplo para Python + Flask + pytest:

```bash
cd <pasta-do-app> && pip install -r requirements.txt && python -m flask run --debug
cd <pasta-do-app> && python -m pytest
```

Abra a URL local que o servidor mostrar no terminal.

### Acompanhando o progresso

- Cada issue concluída fica com `Status: done` e os critérios de aceite marcados com `[x]` no próprio arquivo. Para ver o placar no terminal:

  ```bash
  grep -H "Status:" .scratch/<slug>/issues/*.md
  ```

- Volte ao DAG: a cada issue fechada, a fronteira avança. O que dá para implementar agora?

Ao parar de trabalhar, faça commit (`git add -A && git commit -m "<descrição do ponto em que parou>"`). O que não ficou pronto continua como issue aberta, e isso faz parte do resultado.

---

## 🧯 Problemas comuns

| Sintoma | Solução |
| --- | --- |
| `/grill-with-docs` não aparece no `/` | Confira se a pasta existe em `.claude/skills/grill-with-docs/SKILL.md` e reinicie a sessão (`/exit` e `claude` de novo na raiz do projeto). |
| Agente diz que não consegue chamar o `grilling` e o `domain-modeling` | Use `/grilling` direto com o mesmo prompt inicial e acrescente no fim: "siga também a skill em `.claude/skills/domain-modeling/SKILL.md`". |
| `/to-spec` pede para rodar `/setup-matt-pocock-skills` | O passo 0.3 não foi feito. Rode de novo. |
| Agente tenta usar o `gh` ou criar issue no GitHub | Diga: "o issue tracker é local markdown, veja `docs/agents/issue-tracker.md`". Se esse arquivo não existir, refaça o passo 0.3. |
| Agente quer discutir framework/banco de dados | Lembre: "a stack já está decidida no prompt inicial". |

---

## 📚 Referências

- Skills: [mattpocock/skills](https://github.com/mattpocock/skills) (commit `5863806`)
- [Skills no Claude Code](https://code.claude.com/docs/en/skills)
- [Mermaid Live Editor](https://mermaid.live), para ver o DAG desenhado
