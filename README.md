# Studio English

Studio English é um app gamificado para aprender inglês, feito para falantes de português. Ele cobre os níveis A1 a C2 e funciona junto com o **Claude gratuito**: o Claude cria as aulas e corrige os textos e a conversa, e o app transforma tudo em exercícios interativos e guarda o progresso.

**Acesse:** https://g-u-i-l-h-e-r-m-e.github.io/studio-english/

---

## Sumário
1. [Visão geral](#visão-geral)
2. [Como instalar](#como-instalar)
3. [Primeiro uso](#primeiro-uso)
4. [O ciclo de estudo com o Claude](#o-ciclo-de-estudo-com-o-claude)
5. [Telas e funcionalidades](#telas-e-funcionalidades)
6. [Tipos de exercício](#tipos-de-exercício)
7. [Regras de negócio](#regras-de-negócio)
8. [Formato das aulas (JSON)](#formato-das-aulas-json)
9. [Dados, privacidade e backup](#dados-privacidade-e-backup)
10. [Estrutura do repositório](#estrutura-do-repositório)
11. [Limitações conhecidas](#limitações-conhecidas)

---

## Visão geral

| Peça | Papel |
|---|---|
| **App (este repositório)** | Roda os exercícios, conta XP e erros por área, guarda o progresso no aparelho e monta os pedidos e relatórios para o Claude. Não usa IA nem servidor. |
| **Claude (projeto "Coach de Inglês")** | Gera aulas personalizadas em JSON, corrige textos, conduz conversas (de preferência no modo de voz) e devolve "notas do coach". |
| **Bloco PROGRESSO** | Resumo que o app anexa a tudo que é copiado para o Claude. É a memória do curso, por isso não existe nenhum arquivo para manter no Claude. |

Por que assim? No plano gratuito, um app publicado dentro do Claude não pode chamar o Claude nem guardar dados. Então a inteligência fica no Claude, a memória fica no app, e os dois conversam por copiar e colar.

---

## Como instalar

**Celular (recomendado como app):**
- **iPhone:** abra o link no Safari, toque em Compartilhar e depois em *Adicionar à Tela de Início*.
- **Android:** abra o link no Chrome, toque no menu ⋮ e depois em *Instalar app*.

Instalado, o app ganha ícone, abre em tela cheia, funciona sem internet e não perde o progresso.

**Computador:** abra o link no Chrome ou no Edge, ou use o arquivo `index.html` direto no navegador.

> O progresso de cada aparelho é separado. Para levar de um para outro, use o backup (veja [Dados, privacidade e backup](#dados-privacidade-e-backup)).

---

## Primeiro uso

1. **Perfil inicial:** no primeiro acesso, uma janela pede o nome, o nível (A1 a C2) e os temas de interesse. Quem não sabe o nível escolhe um palpite e depois faz o NIVELAMENTO com o Claude.
2. **Preparar o Claude (uma vez só):** na aba **Claude**, abra *Preparar uma vez*:
   - no claude.ai, crie um projeto chamado **Coach de Inglês**;
   - em *Instruções do projeto*, cole o texto do botão **Copiar instruções**;
   - sempre abra as conversas dentro desse projeto.

---

## O ciclo de estudo com o Claude

A aba **Claude** organiza cada sessão em 4 passos:

| Passo | O que fazer | O que volta |
|---|---|---|
| **1. Peça a aula** | Escolha o tema (ou adicione outro), toque em **Copiar pedido de aula** e cole numa conversa do projeto. | O Claude responde com um bloco de código JSON. |
| **2. Cole aqui o que o Claude mandar** | Copie o bloco de código e cole no campo do app, depois toque em **Importar**. | O app reconhece sozinho se é **aula**, **cartões** ou **notas do coach**. |
| **3. Faça a aula** | A aula aparece em *Obra*, no filtro *Do Claude*. | Erros, textos e falas vão para o relatório da sessão. |
| **4. Feche a sessão no Claude** | Toque em **Copiar relatório** e cole na mesma conversa. | O Claude corrige os textos (é só ler) e termina com um bloco de **notas do coach**, que vai no passo 2. |

Depois disso, **Encerrar sessão** zera o relatório para a próxima vez. Pede confirmação com um segundo toque.

### Comandos que o Claude entende
Os comandos já vão prontos nos botões do app.

| Comando | Para que serve |
|---|---|
| `AULA` | Gera uma aula de 10 a 12 exercícios no nível, no tema e nos pontos fracos dela. |
| `ESCUTA` | Gera só exercícios de escuta e ditado (notícia, podcast, cena de série, entrevista). |
| `CONVERSA` | Role-play no tema, com correções curtas. Ao dizer "fim", o Claude manda cartões de palavras novas e as notas do coach. |
| `RELATÓRIO` | Corrige os textos, analisa os padrões de erro e devolve as notas do coach. |
| `NIVELAMENTO` | Teste de 12 perguntas (A1 a C2) que termina com o nível sugerido. |

### O bloco PROGRESSO
Todo pedido e todo relatório terminam com um bloco assim:

```
--- PROGRESSO (mantido pelo app, atualizado em 2026-12-08) ---
Aluna: Ana · nível B1 · arquiteta · temas: Arquitetura, Urbanismo
XP: 340 · sequência: 4 dias · cartões: 28
Acerto por área: Preposições [prep] 58% (12); Artigos [art] 71% (7); ...
Padrões de erro (notas do coach): ...
Pronúncia: ...
Situações já praticadas: ...
Próximos focos: ...
Vocabulário a reforçar: ...
Últimas aulas: ...
--- FIM DO PROGRESSO ---
```

### Notas do coach
É o bloco que o Claude devolve para atualizar a memória do curso:

```json
{"coach":{"padroes":"...","pronuncia":"...","situacoes":"...","focos":["...","...","..."],"nivel":"B1"}}
```

- Cada campo de texto **substitui** o anterior (o Claude reescreve juntando o antigo e o novo). O app guarda até 600 caracteres por campo e até 4 focos.
- Se `nivel` vier diferente do nível do perfil, o app mostra o botão **"O Claude sugere o nível X: mudar"**. O nível só muda se ela tocar no botão.
- O mesmo bloco pode trazer `items` com cartões, que viram uma aula *Do Claude*.
- As notas ficam visíveis na aba **Pontos fracos**.

---

## Telas e funcionalidades

### Obra (início)
- **Prédio:** desenho de um prédio em obra que ganha um andar a cada **120 XP**. Mostra o andar atual, a porcentagem do andar em construção, quanto falta para o próximo e o "projeto" em blocos de 6 andares.
- **Meta de hoje:** barra de XP do dia contra a meta diária.
- **Continuar:** abre a próxima aula do nível dela que ainda não foi concluída.
- **Onde focar:** as 3 áreas com menor acerto.
- **Aulas:** lista de aulas filtrável por nível (Todos, A1 a C2) e por origem (*Do Claude*). Cada cartão mostra nível, título, tema, número de exercícios e estrelas.

### Revisão (cartões)
- Repetição espaçada em 5 caixas, com um gráfico de prateleiras mostrando quantos cartões há em cada caixa e quantos vencem hoje.
- **Revisar agora:** até 20 cartões vencidos, em ordem aleatória. O cartão vira com um toque e fala a palavra.
- **Criar um cartão:** inglês, português e uma associação opcional.

### Escuta
- **Começar treino:** 8 trechos de escuta e ditado das aulas próximas ao nível dela.
- **Pedir trechos novos ao Claude:** copia o comando `ESCUTA`.
- **Para ouvir de verdade:** fontes reais e gratuitas, escolhidas conforme a faixa de nível (A, B ou C).

### Fala
- **Treinar frases:** 6 frases das aulas próximas ao nível, com modelo em áudio e gravação.
- **Copiar pedido de conversa:** comando `CONVERSA` para usar no modo de voz do Claude.

### Pontos fracos
- **Acerto por área:** todas as áreas com pelo menos 2 respostas, da pior para a melhor. Abaixo de 70% fica em destaque.
- **Notas do coach:** padrões, pronúncia, situações praticadas e próximos focos.
- **Erros recentes:** os últimos 12 erros, com a resposta dela e a certa.
- **Copiar pedido de aula focada:** pedido de aula que prioriza esses pontos.

### Claude
O ciclo de 4 passos, o *Preparar uma vez* e a prévia do relatório da sessão.

### Perfil
- Nome, nível, temas e meta diária. **Tudo é salvo na hora.** Um tema novo já aparece na aba Claude.
- **Aparência:** Automático (segue o sistema), Claro ou Escuro.
- **Voz do inglês:** voz principal, segunda voz para diálogos, velocidade de 70% a 120% e botões de teste. Inclui dicas de como instalar vozes mais naturais em cada sistema.
- **Conquistas** e **Backup do progresso**.

---

## Tipos de exercício

| Tipo | Código | Como funciona | Quando conta como certo |
|---|---|---|---|
| Cartão | `card` | Vira o cartão e marca "Já sabia" ou "Ainda não sabia". O cartão entra na revisão. | Não é corrigido. |
| Múltipla escolha | `mc` | Toca na opção. | Opção certa. |
| Lacuna | `gap` | Toca na peça, que "cai" na lacuna da frase. | Peça certa. |
| Montar frase | `order` | Toca ou arrasta as palavras embaralhadas para montar a frase. | A frase fica igual à esperada (ignorando maiúsculas e pontuação). |
| Ligar pares | `match` | Toca um item de cada coluna. A palavra em inglês é falada ao tocar. | Todos os pares ligados sem nenhum erro. |
| Achar o erro | `fix` | Toca na palavra errada e depois escolhe ou digita a correção. | Achou a palavra **e** corrigiu certo. |
| Separar em grupos | `sort` | Toca na palavra e no grupo, ou arrasta. | Todas no grupo certo. |
| Escuta | `listen` | Ouve o trecho (normal ou devagar, quantas vezes quiser) e responde. Diálogos usam duas vozes. A transcrição aparece depois de responder. | Opção certa. |
| Ditado | `dict` | Ouve e escreve. As palavras que faltaram ficam marcadas. | Pelo menos 90% das palavras. |
| Fala | `speak` | Ouve o modelo, grava e vê quais palavras foram reconhecidas. Tem dica de pronúncia. Até 3 tentativas. | Pelo menos 85% das palavras reconhecidas. Sem microfone, ela mesma avalia. |
| Escrita | `write` | Escreve um texto com contador de palavras. | Não é corrigido no app: o texto vai no relatório para o Claude corrigir. |

Depois de cada resposta aparece a explicação: a regra, **por que** é assim e como funciona em outros casos.

---

## Regras de negócio

### XP e níveis do prédio
| Evento | XP |
|---|---|
| Resposta certa | 10 + bônus de combo (2 por acerto seguido, até +10) |
| Resposta errada | 2 |
| Exercício sem correção (cartão, escrita, fala autoavaliada como boa) | 8 |
| Concluir uma aula | 15 |
| Revisão de cartão: Errei / Difícil ou Fácil | 1 / 4 |

- **Andar:** a cada 120 XP. Ao subir de andar, toca uma comemoração.
- **Meta diária:** padrão de 60 XP, ajustável no Perfil (mínimo 20).
- **Sequência de dias:** soma 1 quando ela ganha XP num dia seguido ao último dia de estudo. Se pular um dia, recomeça em 1. O contador mostra 0 se o último estudo foi antes de ontem.

### Estrelas da aula
Calculadas sobre os exercícios corrigíveis: **3 estrelas** com 90% ou mais, **2** com 70% ou mais, **1** com 40% ou mais. O app guarda a melhor nota de cada aula. Ao fim, **Refazer os erros** repete só os exercícios errados, como treino, sem mudar as estrelas.

### Repetição espaçada (cartões)
- Cartão novo: "Ainda não sabia" vai para a **caixa 1**, para hoje; "Já sabia" vai para a **caixa 2**, para amanhã.
- Na revisão:
  - **Errei:** volta para a caixa 1 e reaparece na mesma sessão.
  - **Difícil:** fica na mesma caixa.
  - **Fácil:** sobe uma caixa (até a 5).
- Intervalo depois de acertar, conforme a caixa: 1 → 1 dia, 2 → 3 dias, 3 → 7 dias, 4 → 16 dias, 5 → 35 dias.
- Cartões marcados como Errei ou Difícil entram no relatório como "cartões difíceis". Os das caixas 1 e 2 vão para "Vocabulário a reforçar" no bloco PROGRESSO.

### Pontos fracos
- Cada exercício tem uma **área** (`cat`): vocabulário, tempos verbais, concordância, artigos, preposições, ordem das palavras, falsos cognatos, plural, modais, condicionais, voz passiva, phrasal verbs, conectores, compreensão auditiva, pronúncia, ortografia, escrita e perguntas.
- Uma área só aparece com 2 ou mais respostas.
- O pedido de aula manda como foco as 3 piores áreas abaixo de 80%, mais os "próximos focos" das notas do coach.
- O app guarda os últimos 60 erros e as últimas 30 aulas.

### Conquistas
| Conquista | Como ganhar |
|---|---|
| Pedra fundamental | Concluir a primeira aula |
| Sem retrabalho | Aula com 100% de acerto |
| Três dias seguidos | Sequência de 3 dias |
| Uma semana de obra | Sequência de 7 dias |
| Quinto andar | Chegar ao 5º andar |
| Cobertura | Chegar ao 10º andar |
| Memória de arquivo | 50 cartões revisados |
| Primeira fala | Gravar a primeira frase |
| Caneta solta | Entregar 3 textos |
| Ouvido afiado | 10 exercícios de escuta |
| Parceria | Importar uma aula do Claude |

### Importação do que o Claude manda
- O app procura blocos de código na resposta colada e usa o primeiro que tiver `items` ou `coach`.
- Exercícios com formato inválido são ignorados, e o app avisa quantos ficaram de fora.
- Aspas curvas são convertidas, e o texto em volta do bloco é ignorado.

### Vozes
- O app usa as vozes em inglês do próprio aparelho e do navegador, por isso elas mudam de um aparelho para outro.
- Vozes de efeito (robóticas, de brincadeira) são escondidas. As mais naturais (Natural, Neural, Premium, Enhanced, Google) aparecem primeiro.
- Em diálogos com "A:" e "B:", cada personagem fala com uma voz. Se o aparelho só tiver uma voz, a segunda muda o tom.

---

## Formato das aulas (JSON)

```json
{"v":1,"title":"Site visit","level":"B1","topic":"Arquitetura",
 "intro":{"rule":"Regra em português, com o porquê.","ex":["Example 1.","Example 2."]},
 "items":[
  {"t":"card","front":"deadline","back":"prazo final","ex":"We need to meet the deadline.","hint":"associação"},
  {"t":"mc","q":"Pergunta","opts":["a","b","c"],"a":1,"why":"...","cat":"tense"},
  {"t":"gap","s":"She is interested ___ design.","opts":["in","on","at"],"a":0,"why":"...","cat":"prep"},
  {"t":"order","s":"The plans are on the table","why":"...","cat":"order"},
  {"t":"match","pairs":[["beam","viga"],["slab","laje"]],"why":"...","cat":"vocab"},
  {"t":"fix","s":"She have two projects.","wrong":1,"right":"has","opts":["has","haves","is"],"why":"...","cat":"agree"},
  {"t":"sort","buckets":["in","on"],"words":[["May",0],["Monday",1]],"why":"...","cat":"prep"},
  {"t":"listen","text":"A: ...\nB: ...","q":"Pergunta","opts":["a","b","c"],"a":0,"why":"...","cat":"listen"},
  {"t":"dict","text":"One sentence.","cat":"listen"},
  {"t":"speak","text":"Sentence to say.","tip":"dica de pronúncia"},
  {"t":"write","prompt":"Tarefa em português","min":40}
 ]}
```

- `a` é o índice da resposta certa, começando em 0.
- `wrong` é a posição da palavra errada na frase, contando a partir de 0.
- O app já vem com **6 aulas de exemplo**, uma por nível, com temas de arquitetura, trabalho, sustentabilidade e arte.

---

## Dados, privacidade e backup
- Tudo fica no `localStorage` do navegador, na chave `studioEnglish.v1`. Nada é enviado a servidores, e nada sai do aparelho a não ser o que ela mesma copia para o Claude.
- O app pede ao navegador armazenamento persistente. No iPhone, instalar na Tela de Início evita que os dados sejam apagados por falta de uso.
- **Backup (Perfil):** *Baixar backup* gera um arquivo `.json`, e *Copiar backup* copia o texto. *Restaurar* aceita o arquivo ou o texto colado e substitui o progresso atual.

---

## Estrutura do repositório

| Arquivo | Função |
|---|---|
| `index.html` | O app inteiro: HTML, CSS, JavaScript, aulas de exemplo e as instruções do projeto do Claude. |
| `manifest.webmanifest` | Nome, cores e ícones do app instalado (PWA). |
| `sw.js` | *Service worker*: guarda o app em cache para funcionar offline. Busca a versão nova quando há internet. |
| `icon-192.png`, `icon-512.png` | Ícones do app. |

**Para publicar uma atualização:** substitua o `index.html` e mude o nome do cache em `sw.js` (por exemplo, de `studio-english-v4` para `studio-english-v5`). O GitHub Pages publica em cerca de um minuto, e o app instalado se atualiza na próxima abertura com internet.

---

## Limitações conhecidas
- O reconhecimento de fala depende do navegador. Funciona bem no Chrome e no Edge e de forma limitada no Safari do iPhone. Sem ele, o exercício de fala vira autoavaliação.
- No modo de voz, o Claude recebe a transcrição, não o som. O feedback de pronúncia vem de palavras entendidas errado.
- O progresso não sincroniza sozinho entre aparelhos: use o backup.
- A qualidade das vozes depende das vozes instaladas no aparelho.
- O QECR vai de A1 a C2 (não existe C3).
