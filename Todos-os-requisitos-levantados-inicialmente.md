# 2. Perfis de Usuário

[← Voltar para a Home](Home)

> **Esta página é o escopo oficial do produto.** Qualquer outra página desta wiki que contradiga o que está definido aqui deve ser corrigida para se alinhar a ela.

## 2.1 Usuário visitante (sem cadastro)

_**CONVERTER DEPENDENCIAS EM LISTA E ADICIONAR STACK**_

Dependências: frontend, backend, banco de dados, modelo de receitas, sistema de busca, cadastro de conteúdo.
Dificuldade: 🟢 Baixa/Média — base do MVP, deve ser priorizada.

**Alinhamento geral:** todas as informações necessárias (receitas, tags, ingredientes, dietas, etc.) ficam modeladas no banco de dados. Cada filtro na tela é uma caixinha/checkbox ligada diretamente a um campo/valor do banco — ao marcar, o sistema filtra e retorna somente os registros que casam exatamente com aquele critério (não é uma busca "aproximada" nos filtros, é seleção exata sobre o dado modelado).

### 2.1.1 Pesquisar, filtrar e visualizar receitas

- **Como funciona:** campo de busca por texto livre (nome do prato, ingrediente, tipo de cozinha) + filtros combináveis via checkbox: tempo de preparo, dificuldade, tipo de dieta (vegano, low carb, sem glúten etc.), número de porções, ingredientes disponíveis. Cada checkbox marcado = filtro exato sobre o campo correspondente no banco.
- **Decidido: busca no backend/banco.** Cada digitação (com debounce) dispara uma query ao backend, que consulta o banco (ou um índice de busca dedicado tipo Elasticsearch/Algolia, se o volume justificar) e retorna só os resultados relevantes.
- **Fluxo:** usuário digita/filtra → sistema consulta banco/índice de busca → resultados em grid com foto, tempo, dificuldade e avaliação média.
- **Regra de negócio (modelagem):** busca por ingrediente deve suportar "o que eu tenho na geladeira" — usuário seleciona múltiplos ingredientes, sistema calcula % de match de cada receita (ingredientes que o usuário tem / total de ingredientes da receita) e ordena pelo maior match.
- **Dados envolvidos:** tabela/índice de receitas, tags, metadados nutricionais básicos, tabela de ingredientes normalizada (para permitir o cálculo de match).

### 2.1.2 Assistir vídeos de preparo

- **Como funciona:** cada receita pode ter vídeo embutido (upload próprio da plataforma), sincronizado com o passo a passo do texto.
- **Fluxo:** usuário abre a receita → player carrega → pode navegar por capítulos que correspondem aos passos da receita (ex: clicar em "Passo 3" pula para o timestamp certo).
- **Arquitetura:** ver [08 · Vídeo e Modo Cozinha](08-Video-e-Modo-Cozinha) para o detalhamento correto de armazenamento/distribuição.
- **Prioridade:** funcionalidade central do visitante — faz parte do MVP (ver [16 · MVP vs. Fases Futuras](16-MVP-e-Fases-Futuras)).

### 2.1.3 Página da receita / "modo cozinhar"

- **Como funciona de fato:** não é um modo separado de tela cheia — é a própria **página de instruções da receita**, organizada em passos. Cada passo pode ter texto longo (a "dica"), imagem explicativa, e o usuário clica em "Próximo" para avançar ao passo seguinte, concluindo a etapa. Não existe uma tela dedicada separada da página da receita — este é o design final, sem ambiguidade.
- **Dicas do chef:** além do passo a passo padrão da receita, existem dicas extras postadas por chefs da comunidade, associadas à receita. É uma relação **many-to-many**: um chef pode postar dicas em várias receitas, e uma receita pode ter dicas de vários chefs diferentes. Essas dicas aparecem destacadas dentro do passo relevante (ou agrupadas na página).
- **Comentários da comunidade:** exibidos na página da receita. Por enquanto (fase inicial) serão **dados mockados**; depois evoluem para comentários reais de usuários cadastrados.
- **Demais funções da página:** a página da receita deve reunir tudo que for relevante — vídeo de preparo (2.1.2), tabela nutricional (2.1.7), avaliações, e qualquer outra função relacionada. Esta seção deve ser tratada como um "hub" que incorpora as demais funcionalidades da receita, não como uma feature isolada.
- **Dificuldade:** 🟡 Média — envolve modelagem many-to-many (receita ↔ dicas de chef) e composição de várias fontes de conteúdo em uma única página.

### 2.1.4 Montar listas

- **Como funciona:** usuário adiciona receitas a uma "lista" (ex: lista de compras, cardápio da semana, favoritos).
- **Sem cadastro:** lista fica em `localStorage`/sessão local do navegador — some se limpar cache ou trocar de dispositivo.
- **Com cadastro (gatilho de conversão):** ao tentar salvar/sincronizar a lista, o sistema oferece criar conta para persistir e acessar de qualquer dispositivo. É um dos principais pontos de conversão de visitante → usuário cadastrado.

### 2.1.5 Encontrar restaurantes

- **Como funciona:** busca geolocalizada (usuário permite acesso à localização ou digita cidade/bairro) → mapa + lista de restaurantes cadastrados na plataforma.
- **Filtros:** tipo de cozinha, faixa de preço, avaliação, aberto agora, delivery/reserva disponível.
- **Roadmap:** o cadastro de restaurante pelo próprio dono (self-service) fica para uma fase posterior — nesta etapa o foco é a experiência de descoberta pelo usuário visitante. A **página completa do restaurante** (cardápio, história, bastidores etc.) é um aprimoramento posterior — ver [10 · Restaurantes e Mapa Gastronômico](10-Restaurantes-e-Mapa).

### 2.1.6 Encontrar profissionais

- **Como funciona:** diretório de chefs e nutricionistas com busca por especialidade (ex: "chef para eventos", "nutricionista esportivo"), localização e faixa de preço.
- **Diferença chave:** o usuário não solicita atendimento por um formulário dentro da plataforma — ele visualiza o perfil, uma base dos valores cobrados e a nota do profissional, e o contato efetivo acontece **por fora, via redes sociais** do profissional (link/handle exibido no perfil). Não há caixa de entrada nem sistema de solicitação interno em nenhuma parte do produto — isso vale igualmente para chef, restaurante e nutricionista (ver 2.2.4).

### 2.1.7 Consultar informações nutricionais

- **Como funciona:** cada receita exibe tabela nutricional calculada (calorias, macros) por porção — precisa ser feito **da forma mais correta e profissional possível, com dados verídicos** (não é um "chute" ou estimativa genérica).
- **Origem do dado:** pode ser (a) inserida manualmente pelo profissional que publicou, ou (b) calculada automaticamente via base de dados de ingredientes (ex: tabela TACO no Brasil, ou USDA), somando os valores de cada ingrediente da receita.
- **Recomendação:** cálculo automático via base de ingredientes é mais escalável e confiável que depender do profissional preencher manualmente — reduz erro humano e garante consistência entre receitas.

### 2.1.8 Participar da comunidade

- **Decidido: ambos.** Existirão dois espaços de interação distintos:
  1. **Comentários vinculados a receitas/perfis** (nota + texto + foto opcional), no contexto da receita ou do profissional (ver 2.1.3).
  2. **Fórum/discussão livre**, sem vínculo obrigatório com uma receita específica — espaço aberto de comunidade. Modelagem-wise, é uma entidade separada de "post de fórum" (autor, título/texto, respostas), distinta do "comentário em receita".
- **Sem cadastro:** só pode *ler* comentários, avaliações e posts do fórum, não publicar — publicar exige conta (mesmo padrão do ponto de conversão das listas). Ver detalhamento completo em [09 · Comunidade](09-Comunidade).
- **Sem moderação preventiva (ver 2.2.2):** vale a opção de denúncia pelo usuário, tratada manualmente pela [Área Administrativa](14-Area-Administrativa).

### 2.1.9 Consultar mapa gastronômico

- **Como funciona:** um **mini mapa**, embutido em outras telas (ex: home, ou perto da lista de restaurantes), trazendo os restaurantes próximos com pins — não é uma página de mapa dedicada de início. Pode evoluir para uma visão de mapa completa depois, incluindo eventos de chefs (aulas, pop-ups) — ver [10 · Restaurantes e Mapa Gastronômico](10-Restaurantes-e-Mapa).

### 2.1.10 Momento de conversão (visitante → cadastrado)

- **Gatilhos sugeridos:** salvar lista permanentemente, comentar/avaliar, seguir um chef/restaurante, salvar receita como favorita entre dispositivos, agendar atendimento com nutricionista.
- **Como funciona:** ação é permitida até certo ponto localmente; ao tentar persistir/sincronizar, aparece modal de cadastro rápido (email, Google, Apple).

---

## 2.2 Profissional (chef / restaurante / nutricionista)

Cadastro com verificação.

### 2.2.1 Criar perfil e construir reputação

- **Como funciona:** cadastro com dados profissionais (CNPJ para restaurantes, registro profissional para nutricionistas — CRN no Brasil), foto/capa, bio, especialidades, portfólio de receitas/pratos.
- **Página de onboarding dedicada:** para se tornar chef/nutricionista na plataforma haverá uma **página própria só para isso** — um fluxo de cadastro específico, separado do cadastro comum de usuário, guiando o profissional pelos dados exigidos e pela verificação. Chef/restaurante e nutricionista têm fluxos de cadastro **diferentes entre si** (campos e documentos distintos).
- **Verificação:** processo manual (equipe/Admin revisa documento), com selo de "verificado" exibido publicamente — ver [13 · Sistema Profissional](13-Sistema-Profissional).
- **Reputação:** média de avaliações recebidas + número de receitas publicadas + engajamento (seguidores, salvamentos). Vira um "score" ou ranking usado na busca (2.1.6).

### 2.2.2 Publicar receitas e vídeos

- **Vídeos de receita:** ficam atribuídos diretamente à receita (dentro da página da receita, ver 2.1.2/2.1.3) — servem para ensinar o preparo daquele prato específico.
- **Vídeos do chef (perfil):** são um conteúdo separado, vinculado ao **perfil do chef**, não a uma receita específica. Esses vídeos podem aparecer também na **página da comunidade em formato de feed**, no estilo Instagram — ao clicar em um vídeo, a experiência de consumo é como os Reels do Instagram (vertical, tela cheia, deslizar para o próximo).
- **Dica/Erro em receita:** callout destacado dentro do passo a passo (ver 2.1.3), postado pelo chef que criou a receita ou por outros chefs da comunidade (relação many-to-many).
- **Decidido: sem moderação.** Todo conteúdo (receita, vídeo, dica, comentário, post de fórum) publica direto, sem fila de revisão prévia. Isso acelera a publicação, mas conteúdo impróprio pode ficar visível até alguém reportar manualmente e a equipe remover na mão (via [Área Administrativa](14-Area-Administrativa)).

### 2.2.3 Divulgar restaurante, aulas e eventos

- **Como funciona:** restaurante tem página própria (cardápio, endereço, horário, fotos); chefs podem criar "eventos" (aula presencial, aula online, jantar especial). A versão completa dessa página é um aprimoramento posterior — ver [10 · Restaurantes e Mapa Gastronômico](10-Restaurantes-e-Mapa).
- **Priorização:** confirmado como funcionalidade do produto, mas **não é prioridade de MVP** — só entra depois que a base do projeto (receitas, busca, perfis, comunidade) estiver funcionando.

### 2.2.4 Contato com profissionais

- **Como funciona:** o usuário navega pelo diretório (2.1.6) e vê os chefs/nutricionistas que atendem aos requisitos que ele buscou. O perfil exibe uma base de valores cobrados e a nota/avaliação do profissional.
- **Contato:** não existe formulário de solicitação nem caixa de entrada dentro da plataforma — o usuário entra em contato **diretamente pelas redes sociais** do profissional (link exibido no perfil), seja para contratar um chef particular, agendar consulta com nutricionista ou negociar um kit. A plataforma atua como vitrine/descoberta, não como intermediária da negociação, em nenhum desses casos.

### 2.2.5 Disponibilizar kits (formato "caixa surpresa")

- **Conceito:** funciona como uma caixa surpresa temática (tipo "nerd box"), não um item fixo e previsível. O conteúdo varia por edição/tema: pode vir uma faca, uma panela especial, um livro de receitas, ingredientes especiais etc. É um **lootbox real e físico** — o usuário sabe o tema/faixa de valor, mas não exatamente o que vai vir dentro.
- **Como funciona:** profissional cadastra o kit com tema, descrição do tipo de itens que podem aparecer, preço, estoque/disponibilidade e forma de entrega (retirada, entrega própria, correios) — como **informação exibida**, não como transação real.
- **Decidido: 100% ilustrativo, nada de pagamento.** Sem checkout, sem split de pagamento, sem gestão real de pedido/estoque/logística dentro da plataforma. O kit é só exibido no perfil (foto, tema, descrição, faixa de preço); se o usuário se interessar, o contato segue o mesmo caminho do 2.2.4 (redes sociais). Esta é a mesma feature descrita em [12 · Kits Ilustrativos](12-Kits-Ilustrativos) — não são duas funcionalidades diferentes.

---
Próxima página: [Caminhos de Desenvolvimento](Caminhos-de-Desenvolvimento)
