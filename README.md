# Studio English

Studio English é um app gamificado para aprender inglês, feito para falantes de português. Ele cobre os níveis A1 a C2 e funciona junto com o **Claude gratuito**: o Claude cria as aulas e corrige os textos e a conversa, e o app transforma tudo em exercícios interativos e guarda o progresso.

**Acesse:** https://g-u-i-l-h-e-r-m-e.github.io/studio-english/

---

## Sumário
1. [Visão geral](#visão-geral)
2. [Como instalar](#como-instalar)
3. [Primeiro uso](#primeiro-uso)
4. [O ciclo de estudo com o Claude](#o-ciclo-de-estudo-com-o-claude)
4b. [Teste de nivelamento](#teste-de-nivelamento)
5. [Trilha de estudos e prova de nível](#trilha-de-estudos-e-prova-de-nível)
6. [Telas e funcionalidades](#telas-e-funcionalidades)
7. [Tipos de exercício](#tipos-de-exercício)
8. [Regras de negócio](#regras-de-negócio)
9. [Formato das aulas (JSON)](#formato-das-aulas-json)
10. [Dados, privacidade, backup e sincronização](#dados-privacidade-backup-e-sincronização)
11. [Estrutura do repositório](#estrutura-do-repositório)
12. [Limitações conhecidas](#limitações-conhecidas)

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

1. **Perfil inicial:** no primeiro acesso, uma janela pede o nome, o nível (A1 a C2) e os temas de interesse. Quem não sabe o nível toca em **Não sei meu nível: fazer o teste** e faz o teste de nivelamento na hora (veja abaixo).
2. **Preparar o Claude (uma vez só):** na aba **Claude**, abra *Preparar uma vez*:
   - no claude.ai, crie um projeto chamado **Coach de Inglês**;
   - em *Instruções do projeto*, cole o texto do botão **Copiar instruções**;
   - copie o endereço do projeto na barra do navegador (começa com `claude.ai/project/`) e cole no campo do passo 3 ou em **Perfil > Seu projeto no Claude**;
   - sempre abra as conversas dentro desse projeto.

---

## O ciclo de estudo com o Claude

A aba **Claude** organiza cada sessão em 4 passos:

| Passo | O que fazer | O que volta |
|---|---|---|
| **1. Peça a aula** | Escolha o tema (ou adicione outro), toque em **Copiar pedido e abrir o Claude**: o app copia o pedido e abre o projeto. Comece uma conversa e cole. | O Claude responde com um bloco de código JSON. |
| **2. Cole aqui o que o Claude mandar** | Copie o bloco de código e cole no campo do app, depois toque em **Importar**. | O app reconhece sozinho se é **aula**, **cartões** ou **notas do coach**. |
| **3. Faça a aula** | A aula aparece em *Obra*, no filtro *Do Claude*. | Erros, textos e falas vão para o relatório da sessão. |
| **4. Feche a sessão no Claude** | Toque em **Copiar relatório e abrir o Claude** e cole numa conversa do projeto (a mesma da aula ou uma nova). | O Claude corrige os textos (é só ler) e termina com um bloco de **notas do coach**, que vai no passo 2. |

### Abrir direto no projeto do Claude
- Com o link do projeto salvo, todo botão que copia um pedido (aula, escuta, conversa, aula focada, prova, relatório) também **abre o projeto Coach de Inglês numa aba nova**. Ela só precisa colar (Ctrl+V, ou segurar e Colar no celular).
- O Claude não aceita texto pré-preenchido dentro de um projeto, por isso o app copia e abre, e o colar fica com ela.
- O link é validado: precisa começar com `https://claude.ai/project/`. Sem link salvo, os botões abrem a lista de projetos do Claude.
- **Copiar instruções** e o backup só copiam, sem abrir nada.
- Em **Perfil** dá para desligar a abertura automática (*Abrir o projeto no Claude sempre que eu copiar um pedido*). Desligada, os botões voltam a só copiar.

Depois disso, **Encerrar sessão** zera o relatório para a próxima vez. Pede confirmação com um segundo toque.

### Plano gratuito: tamanho da aula e respostas cortadas

O app não consegue ver quanto sobra do limite do plano gratuito (o Claude não mostra isso para apps). Por isso ele se guia pelo que dá para medir: se a resposta chegou inteira ou cortada.

- **Tamanho da aula** (passo 1 da aba Claude): *Automático*, *Mini* (5 a 6 exercícios), *Leve* (7 a 8) ou *Normal* (12 a 15, pelo plano 70/30). O Automático começa no Leve, diminui um tamanho a cada resposta cortada e volta a crescer depois de 3 aulas inteiras seguidas.
- **Resposta enxuta:** os pedidos de aula, escuta e prova pedem JSON minificado, explicações curtas e o glossário por último, para que um corte leve o glossário e não os exercícios. Nos tamanhos Mini e Leve, a Escuta pede 2 episódios.
- **Aula pela metade:** quando a resposta vem cortada, o app guarda os exercícios que chegaram completos. A aula já pode ser jogada.
- **Copiar continuar:** copia um pedido para colar na mesma conversa do Claude. A resposta colada no passo 2 é juntada na mesma aula, sem repetir exercícios. Se cortar de novo, repita. *Deixar a aula assim* encerra. A prova de nível só entra completa.
- Essa pendência fica só no aparelho (não vai no QR).

### Comandos que o Claude entende
Os comandos já vão prontos nos botões do app.

| Comando | Para que serve |
|---|---|
| `AULA` | Gera uma aula de 10 a 12 exercícios no nível, no tema e nos pontos fracos dela. |
| `ESCUTA` | Gera 3 episódios de gêneros diferentes no formato `ep` (texto, perguntas de ideia geral e de detalhe, frases para ditado). |
| `CONVERSA` | Role-play no tema, com correções curtas. Ao dizer "fim", o Claude manda cartões de palavras novas e as notas do coach. |
| `RELATÓRIO` | Corrige os textos, analisa os padrões de erro e devolve as notas do coach. |
| `PROVA` | Gera a prova final do nível: 20 a 24 questões que cobrem todos os conceitos da trilha. |
| `DIÁRIO` | Correção de uma página do diário: erros com o porquê, versão corrigida, versão natural, elogio e dica, e um bloco json com `diario`, exercícios feitos dos erros e notas do coach. |
| `NIVELAMENTO` | Parte 2 do teste de nivelamento: perguntas de escrita e fala em volta do nível que o teste do app indicou. Termina com as notas do coach com o nível sugerido. |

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
- Um bloco com `"exam":true` é uma **prova**: vai para a aba Trilha, e não para a lista de aulas.
- As notas ficam visíveis na aba **Pontos fracos**.

---

## Teste de nivelamento
Funciona dentro do app, sem internet e sem o Claude. Aparece no primeiro acesso (**Não sei meu nível: fazer o teste**) e em **Perfil > Fazer o teste de nivelamento**, para refazer quando quiser.

**Como funciona (adaptativo)**
- O banco tem 6 perguntas por nível, do A1 ao C2, cada uma ligada a um conceito da trilha. Cada bloco sorteia 5 delas.
- O teste começa no **B1**. Para passar num bloco: **4 de 5** certas.
- Se passar, sobe um nível e continua subindo até errar um bloco ou passar no C2. Se não passar no B1, desce e continua descendo até passar num bloco ou chegar ao A1.
- São de 10 a 20 perguntas (cerca de 5 minutos). Não há correção durante o teste: a resposta certa aparece em verde e o app segue sozinho.
- **Resultado:** o nível mais alto em que ela passou (A1, se não passou em nenhum). Esse vira o nível do perfil, a trilha começa nele e os níveis abaixo aparecem como *anterior*.
- As respostas do nível dela e do nível seguinte entram no acerto por área, nos conceitos da trilha e nos pontos fracos, para as próximas aulas já focarem nisso. As dos outros níveis não contam.
- Ganha +30 XP e a conquista **Planta baixa**. O resultado fica salvo e aparece no Perfil (*Último: B1, em 08/12/2026*).

**Parte 2, opcional, com o Claude:** a tela de resultado tem **Copiar pedido e abrir o Claude**, que manda o comando `NIVELAMENTO` com o resultado do teste. O Claude faz 6 perguntas de escrita e fala, do nível abaixo ao nível acima do resultado, e termina com as notas do coach. Colando essas notas no passo 2, o app pode sugerir outro nível. Os limites (4 de 5, 6 perguntas por nível) são um palpite inicial e podem ser ajustados.

---

## Trilha de estudos e prova de nível

Cada nível (A1 a C2) tem uma trilha com **8 conceitos**, baseados no que o QECR espera daquele nível. A lista é uma curadoria própria e pode ser ajustada.

| Nível | Conceitos |
|---|---|
| A1 | verbo to be · artigos a/an/the · present simple · plural e this/that · there is/are · possessivos · preposições de lugar · ordem da frase |
| A2 | past simple regular · verbos irregulares · present continuous · futuro (going to/will) · comparativos e superlativos · contáveis e incontáveis · in/on/at de tempo · perguntas e negativas no passado |
| B1 | present perfect · present perfect x past simple · condicionais 1 e 2 · modais de obrigação e conselho · voz passiva básica · orações relativas · falsos cognatos · preposições com verbos e adjetivos |
| B2 | present perfect continuous · past perfect · terceira condicional · passiva avançada · discurso indireto · modais de dedução · collocations de trabalho · phrasal verbs de trabalho |
| C1 | condicionais mistas · conectores de contraste · hedging · frases de ênfase (cleft) · inversão básica · idioms profissionais · nominalização e registro formal · argumentação escrita |
| C2 | inversões avançadas · registro e tom · idioms e expressões · precisão de vocabulário · formas formais e subjuntivo · coesão e estilo · crítica e avaliação · implicação e ironia |

### Como o domínio é medido
- Cada exercício conta para um conceito. As aulas do Claude trazem o campo `c` com o id do conceito. Nas aulas sem esse campo (como as 6 primeiras aulas prontas), o app associa pela área do exercício, dando preferência a um conceito ainda não dominado do mesmo nível.
- O app guarda as últimas 10 respostas de cada conceito.

| Estado | Regra |
|---|---|
| **novo** | Nenhuma resposta ainda. |
| **praticando** | Já tem respostas, mas ainda não chegou ao domínio. |
| **dominado** | Pelo menos 6 respostas e 80% de acerto nas últimas 8. |
| **reforçar** | Ficou fraco na prova. Volta a "dominado" quando cumprir a regra de novo. |

### O caminho até o próximo nível
1. **Aulas da trilha:** cada pedido de aula leva os 3 próximos conceitos, na ordem: primeiro os de *reforçar*, depois os em *praticando* com menor acerto, e por fim os *novos* na ordem da trilha.
2. **Prova liberada:** quando os 8 conceitos estão dominados, a aba Trilha libera **Copiar pedido da prova** (comando `PROVA`). Quem já domina o nível pode usar **Já domino: pedir a prova antes**.
3. **A prova:** a resposta do Claude é colada no passo 2 da aba Claude, e a prova aparece na aba Trilha. São só exercícios corrigíveis, sem explicação entre as questões. Cada prova pode ser feita uma vez: para tentar de novo, é preciso pedir uma nova ao Claude, com questões diferentes.
4. **Resultado:**
   - **Aprovada** com pelo menos 80% no total **e** pelo menos 60% em cada conceito: o nível do perfil sobe, a trilha seguinte é liberada e ela ganha +100 XP e a conquista *Nível conquistado*.
   - **Não aprovada:** os conceitos com menos de 70% na prova voltam para *reforçar* e perdem o histórico de domínio. As próximas aulas focam neles, e uma nova prova libera quando estiverem dominados de novo. Ela ganha +20 XP pelo esforço.
5. O histórico de tentativas (data e nota) fica na aba Trilha.

As notas de corte (80%, 60% e 70%) e as regras de domínio são um ponto de partida e podem ser ajustadas.

---

## Telas e funcionalidades

As abas ficam em **4 grupos** com subabas (pensado para o celular): **☀️ Hoje** (Obra · Diário · Claude) | **🎯 Praticar** (Escuta · Fala · Jogos) | **📈 Progresso** (Painel · Trilha · Pontos fracos) | **🏢 Perfil** (Meu prédio · Perfil). Cada grupo lembra a última subaba aberta; *Hoje* sempre abre a Obra. Os endereços antigos (`#diary`, `#errors`, `#review`...) e os botões internos abrem a subaba certa.

### Obra (início)
- **Prédio:** o mascote (veja *Meu prédio*), que cresce com a trilha. Mostra a fase, os andares, a barra do nível atual, quantos conceitos ela já domina e o próximo item a liberar.
- **Recado do prédio:** ao lado da saudação, um recado do dia com um link para a tela certa: diário pendente (abre o Diário), erros na fila (abre Revisar meus erros), sequência ou meta batida (abre o Painel), próximo item ou fase (abre Meu prédio).
- **Meta de hoje:** barra de XP do dia contra a meta diária.
- **Continuar:** abre a próxima aula do nível dela que ainda não foi concluída. Com dados suficientes (40 respostas medidas), escolhe entre as não feitas a que mais combina com o *Plano 70/30*.
- **Aula sob medida:** monta uma aula no próprio app, sem o Claude, seguindo o *Plano 70/30*: ~70% nos formatos que ela mais faz e ~30% nos pontos fracos (primeiro os erros da fila, depois itens dos assuntos e conceitos fracos, nos formatos preferidos, e 1 item de um formato em que ela erra). Os itens fracos ficam espalhados no meio da aula.
- **Trilha:** quantos conceitos do nível atual já estão dominados, com atalho para a trilha.
- **Onde focar:** as 3 áreas com menor acerto.
- **Aulas:** 18 aulas **prontas** (3 por nível, marcadas como *pronta*) mais as aulas do Claude. Lista filtrável por nível (Todos, A1 a C2) e por origem (*Do Claude*). Cada cartão mostra nível, título, tema, número de exercícios e estrelas.

### Trilha
- Sequência de níveis A1 a C2, com o atual em destaque e os já aprovados marcados.
- Os 8 conceitos do nível atual, cada um com estado, barra de acerto recente e porcentagem.
- Caixa da prova final: o que falta para liberar, o pedido da prova, o botão para fazer a prova e as tentativas anteriores.

### Painel
Mostra só a evolução dela, sem comparar com ninguém:
- **Trilha:** nível atual e conceitos dominados.
- **Atividade nas últimas 12 semanas:** calendário de dias estudados, com cor mais forte quanto mais XP. Também mostra quantos dos últimos 28 dias tiveram estudo e a sequência atual.
- **Acerto por semana:** as últimas 8 semanas.
- **Áreas e tendência:** acerto de cada área, comparando os últimos 14 dias com o período anterior. Fica *subindo* com mais de 5 pontos de melhora, *pede atenção* com mais de 5 pontos de queda, *estável* no meio, e *começando* quando ainda não há dados dos dois períodos.
- **Vocabulário:** cartões aprendendo (caixas 1 e 2), revisando (3 e 4) e dominados (5).
- **Conquistas recentes:** as 4 últimas, com data.
- **Seu perfil de estudo:** montado só com dados concretos (sem questionário), nos últimos 30 dias:
  - *O que os dados dizem:* conclusões em texto, cada uma só aparece quando há dados suficientes;
  - *Plano 70/30 em uso* (veja abaixo);
  - *Onde o tempo vai:* tempo ativo por área (exercícios, escuta, fala, escrita, diário, revisão, aba Claude);
  - *Gosta × precisa:* gosta = 20% ou mais do tempo de estudo (depois de 30 min medidos); precisa = menos de 70% de acerto (no diário, 6 ou mais erros a cada 100 palavras);
  - *Horário*, *Dias da semana* (histórico todo), *Sessões* e *Acerto ao longo da sessão* (sinal de cansaço);
  - *Ritmo por exercício:* respostas, acerto e tempo médio por tipo;
  - *Começa × termina:* atividades começadas, terminadas e abandonadas, por origem (sugerida, escolhida, sob medida, erros...);
  - *Baixar dados (CSV):* uma linha por dia e área (minutos, respostas, acertos), acertos por assunto e a lista de sessões.

#### Como o uso é medido
- O tempo só conta enquanto ela está mexendo no app: um toque, tecla ou rolagem nos últimos 30 s, com a página visível. A área vem da tela aberta, e dentro de uma aula vem do tipo do exercício.
- Uma sessão termina depois de 10 min sem uso.
- Cada resposta guarda o tempo até responder, o horário e em que minuto da sessão aconteceu.
- Tudo fica em `use` no estado: até 120 dias de tempo e acerto por área e 150 sessões.

#### Plano 70/30
- **70%:** os formatos que ela mais faz e termina (com 50% de acerto ou mais).
- **30%:** os pontos fracos: assuntos com menos de 70% de acerto (6 respostas ou mais) e os conceitos da trilha a reforçar. Vêm nos formatos preferidos, com no máximo 1 ou 2 itens de um formato em que ela erra (menos de 65%).
- **Tamanho:** 12 itens; 10 ou 8 se o acerto cai cedo na sessão; 15 se não cai até 30 min; 2 a menos se ela abandona 30% ou mais.
- **Onde vale:** Aula sob medida, Continuar, ordem da fila de *Revisar meus erros* e todos os pedidos ao Claude. O bloco `PLANO 70/30` vai junto do `PROGRESSO`. O pedido de aula diz quantos itens e quais formatos usar. O relatório pede que os próximos focos sigam o plano e que o Claude explique os sinais de falha (formato com erro alto, resposta lenta, abandono, cansaço). O diário pede os exercícios no formato preferido.
- Antes de 40 respostas medidas, o plano avisa que ainda está coletando e pede formatos variados.

### Cartões de vocabulário (revisados nos Jogos)
- A aba Revisão foi retirada. Os cartões continuam em 5 caixas de repetição espaçada (1, 3, 7, 16 e 35 dias), criados pelas aulas.
- Os cartões vencidos entram primeiro nos Jogos. Cada palavra que ela acerta na Memória ou na Chuva sobe uma caixa e volta mais tarde. Errar num jogo não muda nada.
- O quadro *Vocabulário* do Painel mostra as caixas. O endereço antigo `#review` abre Jogos.

### Baú de palavras (na aba Jogos)
- Toda palavra em que ela toca para pedir dica entra no baú, com a frase onde apareceu, quantas vezes tocou e de 1 a 3 estrelas (3 = descobriu com 1 dica, 1 = precisou do significado).
- Em cada palavra: **Significado** (escondido até tocar) e **Tirar** (toque duas vezes). As palavras do baú entram primeiro nos jogos.
- **Pedir ao Claude:** para as palavras sem significado conhecido, copia um pedido `GLOSSÁRIO`. A resposta é colada ali mesmo, em *Colar a resposta do Claude*.
- Mostra o tamanho do dicionário: as palavras prontas mais as trazidas pelo Claude.

### Jogos (área de descompressão)
- Aba própria, depois de Diário. Mostra o baú de palavras embaixo dos jogos. Um intervalo leve para fixar as palavras, sem o peso de teste: sem nota, e nada vai para pontos fracos, fila de erros ou estatísticas. Dá só XP.
- **Memória:** ache os pares (palavra em inglês × emoji e significado). 4, 6 ou 8 pares, sem relógio; o app fala a palavra ao virar. +5 XP e +2 por par.
- **Chuva de palavras:** uma palavra cai por vez e ela toca no significado entre 3 opções. Ritmos Calma (11 s), Normal (7,5 s) e Rápida (5 s). Se a palavra chega ao chão, mostra o significado e ela volta mais tarde. +4 XP e +1 por palavra pega (até 20).
- **Palavras:** primeiro do baú, dos cartões difíceis (caixas 1 e 2) e dos erros recentes; depois do vocabulário das aulas do nível dela. Os significados vêm do dicionário.

### Dicas em camadas
- Nas questões, as palavras em inglês do enunciado têm um sublinhado pontilhado. Os botões de resposta ficam de fora, para a dica nunca entregar a resposta.
- Ao tocar numa palavra, abre um painel embaixo da tela, sem bloquear a questão:
  1. emoji e a palavra em outra frase simples (com botão de ouvir);
  2. "Parece com ... em português" quando é cognato, senão um sinônimo em inglês simples (ou as primeiras letras da tradução);
  3. o significado.
- Se ela acertar a questão, ganha XP por palavra: +3 com 1 dica, +2 com 2, +1 com o significado.
- **De onde vêm as dicas:**
  - o dicionário dela (o que o Claude manda), por cima de um dicionário embutido de 217 palavras das aulas prontas;
  - os pares que as aulas já trazem (cartões, ligar pares) e os cartões dela;
  - as frases do banco de aulas e episódios.
  - Funciona offline.

### Dicionário que cresce com o Claude
- Todo pedido ao Claude (aula, escuta, conversa, relatório, diário, nivelamento, prova) pede um bloco `glossario` com 3 a 8 palavras **tiradas do conteúdo daquela resposta**: as que aparecem nos exercícios, no texto ou na correção. O pedido lista as últimas palavras que ela já tem, para não repetir.
- Toda resposta colada (aba Claude, Diário ou Baú) alimenta o dicionário. O app **descarta** palavras que não aparecem no conteúdo da resposta, no texto dela, nos erros da sessão ou no baú. Uma palavra que já existe é atualizada.
- Até 1.500 palavras; saem as mais antigas, nunca as do baú.

### Não consigo falar agora
- Toda questão de fala tem o botão **Não consigo falar agora**. Ele troca a questão por *montar a mesma frase* e pausa a fala por 10 minutos.
- Durante a pausa, as questões de fala da aula (e de outras aulas) já chegam trocadas, com o aviso do horário e o botão **Já posso falar**. Frases de 1 ou 2 palavras são puladas. Abrir o *Treino de fala* encerra a pausa.
- Pular não conta como erro nem como abandono. O app conta os pulos: com 2 ou mais, o *Plano 70/30* pede ao Claude falas mais curtas.

### Escuta
- **Episódios:** áudios curtos (notícia, podcast, entrevista, cena de série, recado de voz). O app traz 12, dois por nível, e os que o Claude manda entram na mesma lista. O filtro mostra *Perto do meu nível* (o nível dela, um acima e um abaixo) ou *Todos*. Cada cartão guarda as estrelas.
  - Cada episódio tem 1 pergunta de **ideia geral** (sempre a primeira) e 2 de **detalhe**, e termina com **ditado** de 1 ou 2 frases do próprio áudio.
  - **Player:** *Ouvir* (inteiro), *Devagar* (70%), *Parar* e **frase por frase** (botões 1, 2, 3...). Nos diálogos, cada pessoa fala com uma voz.
  - A **transcrição** só aparece depois da resposta, frase por frase, com um ▶ para ouvir cada uma.
  - Cada resposta conta na área *Compreensão auditiva* e, quando erra, o exercício vai para a fila de erros.
- **Ditado dos seus temas:** 6 frases de ditado tiradas das aulas e episódios perto do nível dela, com peso dobrado para as aulas dos temas favoritos. Mostra o número de palavras. Pontuação e maiúsculas não contam, e acerta com 90% das palavras.
- **Treino rápido:** 8 itens soltos de escuta e ditado das aulas.
- **Pedir episódios novos ao Claude:** copia o comando `ESCUTA` já com o formato de episódio e abre o projeto.
- **Para ouvir de verdade:** fontes reais e gratuitas, escolhidas conforme a faixa de nível (A, B ou C).

### Diário
Uma página por dia, escrita em inglês.
- **Tema do dia:** sorteado por data entre 6 temas do nível dela (arquitetura, trabalho, cidade, opinião), com a tradução em português e a dica *Tente usar:* com o próximo conceito da trilha. **Outro tema** troca a sugestão.
- **Meta de palavras por nível:** A1 30, A2 50, B1 80, B2 120, C1 150, C2 180. O contador mostra quanto falta. Abaixo de 10 palavras, o envio fica bloqueado.
- **Rascunho:** fica salvo enquanto ela escreve, mesmo fechando o app.
- **Enviar ao Claude para corrigir:** salva a página, copia o pedido `DIÁRIO` (texto, tema, nível, ids de conceito, formato da resposta e o bloco PROGRESSO) e abre o projeto. Ela pode reenviar no mesmo dia, e a página é atualizada.
- **Importar correção:** cola o bloco que o Claude mandar (também funciona no passo 2 da aba Claude). O app:
  - guarda na página os erros (original → correção, com o porquê), a versão corrigida, a versão natural (com botão Ouvir) e a nota;
  - soma cada erro como resposta errada na área e no conceito, e põe na lista de erros recentes;
  - coloca os exercícios feitos dos erros dela na **fila de erros** (Pontos fracos);
  - aplica as notas do coach.
- **Páginas anteriores:** todas as páginas, da mais nova para a mais antiga, com o texto dela e a correção. Uma página sem correção tem o botão para copiar o pedido de novo.
- **XP:** +20 pela página do dia (+10 se bater a meta), +10 quando a correção é importada. Reimportar a mesma correção não conta de novo. Conta para a sequência de dias.


**Correção (atualizado):**
- **Salvar página (padrão):** guarda a página e dá o XP, sem abrir o Claude. A página fica como "vai no relatório".
- **Relatório de fim de sessão (aba Claude, passo 4):** leva as páginas ainda sem correção (até 7) e pede ao Claude a correção de todas no mesmo bloco json, em `"diario":[...]`, junto com `"coach"` e `"items"`. Ao colar a resposta no passo 2, cada página recebe a sua correção pela data.
- **Corrigir agora (opcional):** manda só a página ao Claude, para quando ela escreve sem fazer aula. Essa página sai do relatório.
- **Campo de correção do diário:** só aceita a correção. Se colarem uma aula, uma prova ou as notas do coach, nada é importado e aparece um aviso, com a opção "Importar como aula mesmo assim".
- **Pedido ao Claude:** traz só o formato dos exercícios curtos (mc, gap, fix) e diz para não mandar uma aula.
- **Importação tolerante:** aceita data como 10/12/2026, erros escritos como "a → b", categorias com outro nome e chaves em inglês. Erros e XP de uma página contam uma vez só, mesmo depois de editar e colar de novo.

### Fala
- **Treinar frases:** 6 frases das aulas próximas ao nível, com modelo em áudio e gravação.
- **Copiar pedido de conversa:** comando `CONVERSA` para usar no modo de voz do Claude.

### Pontos fracos
Tem duas abas: **Visão geral** e **Revisar meus erros (N)**.

**Visão geral**
- **Acerto por área:** todas as áreas com pelo menos 2 respostas, da pior para a melhor. Abaixo de 70% fica em destaque.
- **Notas do coach:** padrões, pronúncia, situações praticadas e próximos focos.
- **Erros recentes:** os últimos 12 erros, com a resposta dela e a certa.
- **Revisar os erros de uma área:** atalhos com o número de erros na fila de cada área. Um toque já começa a revisão daquela área.
- **Copiar pedido de aula focada:** pedido de aula que prioriza esses pontos.

**Revisar meus erros**
- A fila mostra cada exercício errado com a área, o conceito da trilha, quantas vezes ela errou, a última data, a resposta dela, a certa e a explicação da regra.
- Filtros por **área** e por **conceito da trilha**.
- **Revisar 10 agora:** refaz até 10 exercícios da fila (ou do filtro), primeiro os mais errados, em ordem embaralhada, com correção e explicação na hora.
- **Treinar só este** refaz um exercício. **Já sei, tirar da fila** remove na mão, com um segundo toque para confirmar.
- No fim da revisão, o app diz quantos erros saíram da fila e quantos ainda restam.

### Claude
O ciclo de 4 passos, o *Preparar uma vez* e a prévia do relatório da sessão.

### Meu prédio (o mascote)
O mascote é o próprio prédio da tela inicial: um prédio com rosto e bracinhos que cresce com a trilha de estudos e que ela decora. É um modelo 3D estilizado (com cara de brinquedo), desenhado pelo próprio app com three.js (MIT), que vai embutido no arquivo: funciona offline e não usa imagens prontas. Na prévia grande dá para girar o prédio arrastando com o dedo. Ele pisca, olha em volta e respira; ao tocar, acena, pula, dá um giro com confete ou faz cara de surpresa. Nos exercícios aparece no canto, comemora acertos e fica pensativo nos erros (tocar nele dá uma dica). Se o aparelho não tiver suporte a 3D (WebGL), o app usa o desenho antigo em SVG.

**Evolução: segue a trilha, não o XP.** Cada nível da trilha é uma fase, e o ápice só vem ao concluir o C2:

| Nível | Fase | Andares |
|---|---|---|
| A1 | Casinha | 1 |
| A2 | Sobrado | 2 a 3 |
| B1 | Prédio baixo | 4 a 5 |
| B2 | Edifício | 6 a 8 |
| C1 | Torre | 9 a 11 |
| C2 | Arranha-céu | 12 a 14 |
| C2 concluído (prova aprovada) | Edifício de luxo | 14, com térreo de vidro e detalhes dourados |

- Dentro do nível, cada conceito dominado sobe a obra (andares e barra). Passar na prova do nível muda a fase.
- Por dentro, a obra conta pontos: 8 por nível. Os conceitos dominados valem até 7 (proporcional aos 8 conceitos) e a prova completa os 8. C2 concluído = 48. A fase vem do nível atual do Perfil.
- O prédio nunca encolhe: o app guarda o maior ponto já alcançado (`obraBest`).
- Ao liberar um item, subir andar ou mudar de fase, aparece um aviso e ele comemora.

**Aba Meu prédio:** prévia grande (tocar faz ele reagir), fase atual, conceitos dominados, barra do nível, o próximo item e o caminho das 7 fases. Opções:
- **Nome** (aparece no letreiro), **cor da fachada** (8 cores, todas livres).
- **Livres desde o início:** janelas quadradas, pintura, tijolo, telhado, laje, entrada simples, toldo listrado, bandeira e letreiro.
- **Liberados pela trilha** (conceitos dominados no nível indicado):

| Nível | Itens |
|---|---|
| A1 | janelas em arco (2), varandas com plantas (4), antena (6), janelas redondas (7) |
| A2 | concreto (2), marquise com vasos (4), painéis solares (7) |
| B1 | terraço jardim (2), fachada verde (4), relógio (7) |
| B2 | mármore (2), luzes neon (5), vidro contínuo (7) |
| C1 | vidro espelhado (2), detalhes dourados (5), heliponto (7) |
| C2 | cobertura com piscina (3), portaria de luxo (7) |

- Quem começa num nível mais alto (pelo nivelamento) já recebe tudo dos níveis anteriores.
- Itens que já estavam liberados pelas regras antigas (XP e conquistas) continuam liberados (`mascot.kept`).
- *O que ainda vai liberar* lista cada item bloqueado e como liberar.
- **Mostrar o prédio nos exercícios e na tela inicial:** liga e desliga.
- **🏅 Prêmios das conquistas:** cada uma das 15 conquistas dá um item para o prédio (caixa de correio, banco de jardim, cata-vento, placa de inauguração, medalha no peito, postes de luz, floreiras nas janelas, balões, passarinhos, óculos, gravata-borboleta, lápis de arquiteta, fones de ouvido, bandeirinhas e coroa). Ao ganhar a conquista aparece um aviso com o botão *Abrir meu prêmio*, que leva à página de conquistas (Perfil). Lá a conquista brilha; tocar nela abre o prêmio (`przClaim`) e já o coloca no prédio (`mascot.prz`). Em Meu prédio ela liga e desliga cada prêmio. A coroa não aparece enquanto o gorro de Natal estiver ligado.
- **🎄 Enfeites de Natal** (de 1º de dezembro a 6 de janeiro, livres para todos): pisca-pisca, guirlanda na porta, gorro de Papai Noel, estrela no topo, neve com flocos caindo, árvore de Natal e presentes na entrada. Ela liga cada um ou usa *Decorar tudo*. Funcionam em todas as fases, no 3D e no desenho simples. Fora da época eles somem, mas a escolha fica guardada (`mascot.xmas`) e volta no Natal seguinte; vai junto no QR e no backup.

**Na tela inicial:** o prédio ocupa o quadro da obra, com a barra do nível e o próximo item a liberar. Tocar nele abre Meu prédio. Ao lado da saudação, ele deixa um recado do dia.

**Nos exercícios:** fica no canto inferior direito. No acerto acena e sorri, no combo de 3 seguidos festeja com os dois braços, no erro fica pensativo e dá uma frase de incentivo. No fim da aula, comemora ou chama para revisar. Nas provas e no nivelamento, fica quieto. Tocar nele mostra uma dica da área do exercício, sem a resposta. Pisca, respira e balança a bandeira sozinho, e respeita a opção do sistema de reduzir animações.

### Perfil
- Nome, nível, temas e meta diária. **Tudo é salvo na hora.** Um tema novo já aparece na aba Claude.
- **Aparência:** Automático (segue o sistema), Claro ou Escuro.
- **Voz do inglês:** voz principal, segunda voz para diálogos, velocidade de 70% a 120% e botões de teste. Inclui dicas de como instalar vozes mais naturais em cada sistema.
- **Celular e computador:** enviar e receber o progresso por QR code.
- **Seu projeto no Claude:** o link do projeto e a opção de abrir o Claude ao copiar.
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

### XP
| Evento | XP |
|---|---|
| Resposta certa | 10 + bônus de combo (2 por acerto seguido, até +10) |
| Resposta errada | 2 |
| Exercício sem correção (cartão, escrita, fala autoavaliada como boa) | 8 |
| Concluir uma aula | 15 |
| Jogos: Memória / Chuva de palavras | até 21 / até 20 |
| Prova final: aprovada / não aprovada | 100 / 20 |

- O XP mede o esforço (meta diária, sequência, conquistas). O crescimento do prédio vem da trilha (veja *Meu prédio*).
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

### Fila de erros
- Todo exercício corrigido errado (em aula, revisão, prova ou teste de nivelamento) entra na fila com o exercício inteiro. Escrita livre e cartões não entram, porque têm revisão própria.
- O mesmo exercício errado de novo não duplica: aumenta o contador e zera os acertos.
- **Sai da fila depois de 2 acertos seguidos**, em qualquer lugar do app. Os resolvidos somam no contador *Já resolvidos*.
- A fila guarda até 120 exercícios. Passando disso, saem os mais antigos.
- Erros registrados antes desta versão só tinham o texto. Na primeira abertura, o app procura o exercício nas aulas instaladas e recupera os que encontrar.
- Na sincronização por QR, as filas dos dois aparelhos se juntam.

### Conquistas
| Conquista | Como ganhar |
|---|---|
| Planta baixa | Fazer o teste de nivelamento |
| Primeira página | Escrever a primeira página do diário |
| Diário de obra | Escrever 7 páginas do diário |
| Pedra fundamental | Concluir a primeira aula |
| Sem retrabalho | Aula com 100% de acerto |
| Três dias seguidos | Sequência de 3 dias |
| Uma semana de obra | Sequência de 7 dias |
| Quinto andar | Prédio com 5 andares |
| Cobertura | Prédio com 10 andares |
| Memória de arquivo | 50 cartões revisados |
| Primeira fala | Gravar a primeira frase |
| Caneta solta | Entregar 3 textos |
| Ouvido afiado | 10 exercícios de escuta |
| Parceria | Importar uma aula do Claude |
| Nível conquistado | Passar na prova final de um nível |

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
  {"t":"ep","genre":"podcast","title":"...","text":"A: ...\nB: ...","qs":[{"kind":"gist","q":"...","opts":["a","b","c"],"a":0,"why":"..."},{"kind":"detail","q":"...","opts":["a","b"],"a":1}],"dict":[1]},
  {"t":"dict","text":"One sentence.","cat":"listen"},
  {"t":"speak","text":"Sentence to say.","tip":"dica de pronúncia"},
  {"t":"write","prompt":"Tarefa em português","min":40}
 ],
 "glossario":[{"w":"deadline","e":"⏰","ex":"The deadline is Friday.","syn":"the last day to finish","pt":"prazo final"}]}
```

- `a` é o índice da resposta certa, começando em 0.
- `wrong` é a posição da palavra errada na frase, contando a partir de 0.
- `glossario` (opcional) traz as dicas em camadas de palavras da aula: `e` emoji, `ex` outra frase, `syn` sinônimo em inglês simples, `pt` tradução. Pode vir também junto das notas do coach ou da correção do diário.
- `c` (opcional) é o id do conceito da trilha, como `b1-pp`. A prova usa o mesmo formato, com `"exam":true`.
- O app já vem com **18 aulas prontas**, 3 por nível, com temas de arquitetura, obra, trabalho, sustentabilidade e arte. As 12 mais novas trazem o campo `c` e contam direto para os conceitos da trilha.

---

## Dados, privacidade, backup e sincronização
- Tudo fica no `localStorage` do navegador, na chave `studioEnglish.v1`. Nada é enviado a servidores, e nada sai do aparelho a não ser o que ela mesma copia para o Claude.
- O app pede ao navegador armazenamento persistente. No iPhone, instalar na Tela de Início evita que os dados sejam apagados por falta de uso.
- **Backup (Perfil):** *Baixar backup* gera um arquivo `.json`, e *Copiar backup* copia o texto. *Restaurar* aceita o arquivo ou o texto colado e pergunta se é para **juntar** ou **substituir** (veja abaixo). As métricas de uso, o baú e o dicionário vão junto no backup e no QR (o QR leva as 250 palavras mais recentes do dicionário e todas as do baú; o backup leva tudo). Ao juntar, fica o maior valor de cada dia e área e entram as sessões dos dois aparelhos, sem repetir.

### Celular e computador (QR code)
Em **Perfil > Celular e computador**, sem servidor, sem conta e sem internet:
1. No aparelho que tem o progresso mais novo, toque em **Enviar meu progresso**. Aparece um QR code.
2. No outro aparelho, toque em **Receber por QR** e aponte a câmera. Uma barra mostra quantas partes já foram lidas.
3. Ao terminar, o app mostra o resumo dos dois lados (XP, aulas feitas, cartões) e pergunta:
   - **Juntar (recomendado):** fica com o que cada aparelho tem de mais avançado.
   - **Substituir tudo neste aparelho:** apaga o progresso daqui e copia o outro. Pede um segundo toque para confirmar.

**Como funciona por dentro**
- O progresso é comprimido (deflate) e vira texto. Se passar de 800 caracteres, é dividido em vários QR codes que passam sozinhos em ciclo (um a cada 0,4 s). O leitor junta as partes em qualquer ordem e ignora repetidas. **Mais devagar** aumenta o tempo de cada QR.
- Um progresso pequeno cabe num QR só. Um progresso grande (muitas aulas do Claude e cartões) pode dar umas 30 partes e cerca de 15 segundos de leitura.
- Não vão no QR: voz, aparência, sessão em andamento e a opção de abrir o Claude, que são de cada aparelho. Os erros vão só os 40 mais recentes.
- Sem câmera, **Copiar como código** copia o mesmo conteúdo em texto, e no outro aparelho **Colar código** faz o mesmo papel.
- A leitura usa o leitor nativo do navegador quando existe (BarcodeDetector) e, se não, a biblioteca jsQR embutida.

**Regras do Juntar** (nunca soma em dobro, fica com o maior):
| Dado | Regra |
|---|---|
| XP, contadores, XP por dia | o maior de cada um |
| Acerto por área e domínio de cada conceito | o lado com mais respostas |
| Aulas do Claude | as dos dois, sem repetir (mesmo id, ou mesmo título e nível) |
| Aulas feitas | mais estrelas, melhor nota e data mais recente |
| Cartões | os dos dois; no repetido, o que está mais adiantado na revisão |
| Erros e histórico | os dos dois, sem repetir, mais recentes primeiro (60 erros, 30 aulas) |
| Conquistas | as dos dois, com a data mais antiga |
| Provas | aprovada se passou em qualquer um |
| Notas do coach | as mais recentes |
| Perfil | nome deste aparelho (ou do outro, se vazio), o nível mais alto e os temas dos dois |
| Sequência de dias e meta de hoje | a do aparelho que estudou por último |

---

## Estrutura do repositório

| Arquivo | Função |
|---|---|
| `index.html` | O app inteiro: HTML, CSS, JavaScript, aulas prontas e as instruções do projeto do Claude. |
| `manifest.webmanifest` | Nome, cores e ícones do app instalado (PWA). |
| `sw.js` | *Service worker*: guarda o app em cache para funcionar offline. Busca a versão nova quando há internet. |
| `icon-192.png`, `icon-512.png` | Ícones do app. |

**Abrir o app do Claude no celular:** no Android, os botões usam um link `intent://` para o app `com.anthropic.claude`, com o site como reserva. No iPhone, usam o link universal `https://claude.ai/project/<id>`, que o app do Claude declara. Sem o app instalado, abre o site. A opção fica no Perfil e só aparece no celular.

**Para publicar uma atualização:** substitua o `index.html` e mude o nome do cache em `sw.js` (por exemplo, de `studio-english-v20` para `studio-english-v21`). O GitHub Pages publica em cerca de um minuto, e o app instalado se atualiza na próxima abertura com internet.

---

## Limitações conhecidas
- O reconhecimento de fala depende do navegador. Funciona bem no Chrome e no Edge e de forma limitada no Safari do iPhone. Sem ele, o exercício de fala vira autoavaliação.
- No modo de voz, o Claude recebe a transcrição, não o som. O feedback de pronúncia vem de palavras entendidas errado.
- O progresso não sincroniza sozinho: ela precisa enviar o QR ao trocar de aparelho. Como o Juntar fica com o maior valor de cada coisa, estudar nos dois aparelhos sem sincronizar no meio pode subcontar um pouco o XP.
- A câmera precisa de permissão do navegador. No iPhone, se a câmera não abrir no app instalado, use Colar código ou abra o app no Safari.
- A qualidade das vozes depende das vozes instaladas no aparelho.
- O QECR vai de A1 a C2 (não existe C3).

---

## Créditos
- [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator), de Kazuhiko Arase (licença MIT), gera os QR codes.
- [jsQR](https://github.com/cozmo/jsQR), de Cosmo Wolfe (licença Apache 2.0), lê os QR codes pela câmera.

As duas vêm embutidas no `index.html`.
