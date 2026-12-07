# Índice de cenários para jogadores

A rota `/manual/jogador/cenarios` apresenta os contextos de jogo que já possuem material
público suficiente. Nesta primeira versão, o índice reúne Mukashi e Colapso sem antecipar
segredos, reproduzir regras de módulos ou anunciar conteýo ainda incompleto.

## Base analisada

- origem proposta: commit `324ebd3` do repositório do sistema;
- página: `jogador.cenarios.indice`;
- fontes: os arquivos `README.md` e `00-visao-geral.md` de Mukashi e Colapso;
- relacionados: índice de módulos e futuras páginas de jogador dos dois cenários.

## Estrutura pública

1. **Escolhendo um cenário** — diferencia sistema-base, módulos e cenário sem repetir as
   regras básicas.
2. **Mukashi** — Japão feudal mitológico em Yamato, com honra, dever, intriga entre clãs e a
   proximidade entre humanos, Kami e yokai.
3. **Colapso** — futuro junkpunk pós-apocalíptico no Brasil, com sobrevivência, escassez,
   radiação, mutações e conflitos veiculares.
4. **Como continuar** — encaminha aos módulos públicos de cada cenário e explica que as
   páginas completas serão destinos canônicos quando forem publicadas.

Os cards levam a seções da própria página nesta etapa. Assim, o índice já permite comparar
as propostas sem criar links mortos para `/manual/cenarios/mukashi` e
`/manual/cenarios/colapso`.

## Curadoria

### Publicar

- contexto e proposta de jogo de cada cenário;
- tom e temas reconhecíveis pelo jogador;
- diferenças gerais que cada cenário acrescenta;
- lista curta de módulos utilizados, com links para suas páginas canônicas.

### Reescrever

- transformar os manifestos de pastas em descrições de escolha;
- resumir mecânicas exclusivas sem publicar procedimentos que pertencem às futuras páginas
  dos cenários;
- apresentar `KI` como o nome dado por Mukashi à magia, nunca como quinto atributo;
- descrever Colapso pelo período posterior à invasão, sem depender de uma notação ambígua
  para o ano atual.

### Encaminhar ao Manual do Narrador

- segredos, ameaças e conflitos centrais;
- ferramentas de preparação e condução;
- ganchos, soluções e materiais de playtest;
- informações reservadas de facções, locais e criaturas.

### Manter no bastidor

- frontmatter, datas, autoria, status e estado de importação;
- afirmações sobre versão Alpha ou grau de desenvolvimento;
- lacunas de bestiário, listas, mutações, custos e revisões;
- a campanha particular Yokai-Taiji;
- caminhos internos, responsáveis e justificativas de extração de módulos.

## Contradições e decisões necessárias

Foi procurada contradição que impedisse o índice e nenhuma foi encontrada. As lacunas
mecânicas de ambos os cenários bloqueiam somente os trechos correspondentes das futuras
páginas detalhadas; elas não impedem a publicação de contexto, temas e relações com módulos.

O índice não apresenta raças, arquétipos, equipamentos ou efeitos individuais. Essas opções
exigem curadoria própria e permanecem para as páginas de Mukashi e Colapso.

## Impactos na plataforma

- catálogo, ficha, banco, migrations e seed: nenhum;
- regras automatizadas: nenhuma alteração;
- navegação: nova entrada no Manual do Jogador e no índice geral;
- links: somente rotas e âncoras públicas já existentes;
- imagens: nenhuma nesta etapa, pois a autorização dos assets de cenário ainda não foi
  confirmada.

## Ordem de execução proposta

1. aprovar esta estrutura e os dois resumos;
2. implementar o índice responsivo e suas âncoras;
3. validar temas, acessibilidade, links, testes e build;
4. curar a página de Mukashi para jogadores;
5. curar a página de Colapso para jogadores;
6. depois criar o percurso correspondente para narradores.

## Aprovação

- André aprovou o índice inicial com Mukashi e Colapso.
- Os cards usam destino interno enquanto as páginas detalhadas ainda não existem.
- Mukashi será a próxima página curada após a validação final do índice.
