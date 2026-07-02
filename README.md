# miniguia-estudos-investimentos
Repositório dedicado para um caderno temático de estudos em investimentos no NotebookLM

# Contexto e Objetivos: Inicie seu README explicando qual foi o assunto de interesse escolhido para o seu caderno temático e defina claramente quais são os seus objetivos de estudo com esse material.
R: Escolhi o tema referente a investimentos pensando em ajudar as pessoas a investirem, para que assim possam aprender do básico ao avançado em relação a tecnicas e modelos de investimentos ou tirar dúvidas sempre que necessário.

# Curadoria de Fontes:
* https://investidor10.com.br/conteudo/benjamin-graham | Entender os princípios da análise fundamentalista |
* https://br.investing.com/academy/trading/melhores-estrategias-de-investimento/ | Conhecer estratégias gerais de investimento |
* https://blog.xpeducacao.com.br/estrategias-de-investimento/ | Comparar diferentes estratégias de investimento |
* https://investidor10.com.br/conteudo/estrategia-de-decio-bazin/ | Estudar investimentos focados em dividendos |
* https://investidor10.com.br/conteudo/metodo-bazin/ | Aprofundar no metodo focado em dividendos |
* https://www.youtube.com/watch?v=3HyK-n6SIRc | Audiobook Rápido e Devagar Duas Maneiras de Pensar |
* https://www.youtube.com/watch?v=fMo_xntieUo | Audiobook O Investidor Inteligente |
* https://www.youtube.com/watch?v=W6q2fth7HKY | Audiobook Faça Fortuna com Ações Antes que Seja Tarde |

# Engenharia de Prompts e "Cicatrizes": Documente as perguntas estratégicas que você elaborou e as variações de prompts que testou. Dica de ouro: registre as respostas obtidas, suas referências e também as dificuldades que encontrou para extrair a melhor resposta da IA (troubleshooting). O mercado valoriza profissionais que mostram o raciocínio por trás dos resultados!
* Prompt 1: Compare o método Bazin com o método Graham.
Resposta:
Os métodos de Décio Bazin e Benjamin Graham são duas abordagens consagradas na análise fundamentalista, mas diferem substancialmente em seus objetivos principais, métricas utilizadas e formas de calcular o "preço justo" de uma ação. 

Aqui estão as principais diferenças e características de cada método:

**1. Objetivo Principal**
-   **Método Bazin:** O foco principal é a **geração de renda passiva por meio de dividendos**. Bazin não prioriza tanto a valorização rápida da ação, mas sim a previsibilidade e a consistência do fluxo de caixa pago ao investidor ao longo do tempo.
-   **Método Graham:** O foco é a **valorização do capital a longo prazo com base na margem de segurança**. Graham busca empresas subavaliadas (sólidas, mas que estão sendo negociadas abaixo do seu valor intrínseco), lucrando com a diferença entre o preço atual de mercado e o valor real do negócio.

**2. Cálculo do Preço Justo**
-   **Fórmula de Bazin (Preço-Teto):** O cálculo é muito simples e direto, focado no retorno desejado. A fórmula é o dividendo por ação dividido pelo *dividend yield* (rendimento) desejado. Bazin estabeleceu 6% como a taxa mínima aceitável, resultando na fórmula: **Preço-teto = Dividendos por ação / 0,06**. Se o preço da ação no mercado estiver abaixo desse teto, ela é considerada atrativa para compra.
-   **Fórmula de Graham (Valor Intrínseco):** O cálculo busca mensurar o valor da empresa por meio de seus lucros e patrimônio. A fórmula é **VI = √ (22,5 x LPA x VPA)**, onde LPA é o Lucro Por Ação e VPA é o Valor Patrimonial da Ação. A constante 22,5 surge da premissa de Graham de que o investidor não deve pagar mais do que 15 vezes o lucro (P/L) e 1,5 vezes o valor patrimonial (P/VP) de uma empresa.

**3. Fundamentos e Critérios de Avaliação**
-   **Critérios de Bazin:** Além de exigir um *Cash Yield* de no mínimo 6% nos últimos três pagamentos, o método de Bazin estabelece outros quatro fundamentos estritos: **liquidez** (investir apenas em empresas com alto volume de negociação); **endividamento moderado**; **análise de notícias** (vender a ação imediatamente se a empresa ou seus sócios se envolverem em notícias negativas ou escândalos); e **rebalanceamento semestral** (vender a empresa se ela passar dois semestres com dividendos abaixo de 6%).
-   **Critérios de Graham:** Graham olha primordialmente para o balanço financeiro e os lucros constantes. O método avalia o desconto da ação frente aos seus fundamentos, buscando empresas que o mercado precificou erroneamente para baixo. Uma desvantagem apontada de sua fórmula é que ela se limita a empresas de lucros constantes e não se aplica tão bem a empresas de tecnologia, por exemplo, que não devem ser avaliadas unicamente por seu patrimônio.

**Qual método é o melhor?**
Não existe um método superior ao outro, pois **a escolha ideal depende do perfil e do objetivo de cada investidor**. O Método Bazin é ideal para quem prioriza o recebimento de uma renda recorrente e estável. Já o Método Graham é voltado para quem busca comprar ações baratas visando ao crescimento e à valorização do patrimônio. Na prática, muitos investidores optam por mesclar elementos dos dois modelos para construir uma carteira que equilibre a geração de renda com o potencial de crescimento.

* Prompt 2: Como um investidor iniciante poderia utilizar essas estratégias no mercado brasileiro?
Um investidor iniciante no mercado brasileiro (B3) pode utilizar as estratégias de Graham e Bazin de forma complementar, construindo uma carteira com foco em **segurança, valorização a longo prazo e geração de renda passiva**.
Resposta:
Para aplicar esses conceitos na prática, o investidor pode seguir estes passos:

**1. Escolher empresas sólidas e em setores perenes**
Tanto Graham quanto Bazin priorizam empresas com fundamentos sólidos, lucros constantes e bom histórico. No Brasil, o iniciante deve focar em **setores mais previsíveis e com menor volatilidade, como energia elétrica, bancos e saneamento**, que costumam ser excelentes geradores de caixa e bons pagadores de dividendos. Bazin também alerta para a importância de buscar negócios com **endividamento moderado** e alta liquidez na bolsa.

**2. Calcular o Preço-Teto (Método Bazin)**
Para focar em renda passiva, o investidor deve exigir um retorno em dividendos (*dividend yield*) de **no mínimo 6% ao ano**. A aplicação prática consiste em utilizar a fórmula do **Preço-teto = Dividendos anuais por ação / 0,06**. Se uma empresa pagou R$ 3,00 em dividendos nos últimos 12 meses, seu preço-teto é de R$ 50,00. O iniciante **só deve comprar a ação se ela estiver sendo negociada abaixo desse valor**, garantindo que o retorno desejado seja atingido.

**3. Buscar a Margem de Segurança (Método Graham)**
Para evitar pagar caro, o investidor deve calcular o **Valor Intrínseco (VI)** da ação usando a fórmula de Graham: **VI = √ (22,5 x LPA x VPA)**, onde LPA é o Lucro Por Ação e VPA é o Valor Patrimonial da Ação. O múltiplo de 22,5 reflete a regra de Graham de **nunca pagar mais do que 15 vezes o lucro e 1,5 vezes o valor patrimonial** da empresa. Comprar a ação com "desconto" em relação a esse valor intrínseco é o que cria a **margem de segurança**, protegendo o investidor contra oscilações de mercado e riscos de erro na avaliação.

**4. Diversificar a carteira**
Graham recomenda que o "investidor defensivo" (perfil ideal para iniciantes) não coloque todos os ovos na mesma cesta. A orientação é **manter uma diversificação adequada, possuindo um mínimo de 10 e um máximo de 30 ações diferentes**. Isso dilui os riscos caso alguma companhia do portfólio enfrente problemas isolados.

**5. Ignorar o "Sr. Mercado" e controlar as emoções**
O iniciante não deve se deixar levar pelo pânico ou pela euforia da bolsa de valores. Graham utiliza a metáfora do "Sr. Mercado", um sócio maníaco-depressivo que oferece preços irracionais todos os dias. A estratégia orienta a **ser ganancioso quando todos estão medrosos (comprando na baixa) e medroso quando todos estão gananciosos**. O próprio Décio Bazin exemplificou essa virtude da paciência ao aguardar quase uma década, até 1979, para investir nas ações do Banco do Brasil, comprando-as apenas quando o preço caiu consideravelmente e o rendimento (*cash yield*) superou seu critério de 6%.

**6. Fazer o monitoramento e rebalanceamento**
Investir a longo prazo não significa esquecer a carteira. O iniciante deve aplicar o filtro de Bazin: **vender imediatamente as ações de empresas envolvidas em notícias ruins ou escândalos**, pois é difícil prever os danos no longo prazo. Além disso, deve-se realizar um rebalanceamento semestral, preferencialmente em abril e outubro, **vendendo as ações que passarem dois semestres consecutivos pagando um dividend yield inferior a 6%**.

**7. Utilizar ferramentas de automação e análise**
Hoje, o investidor iniciante não precisa calcular as fórmulas manualmente. Plataformas de investimentos brasileiras oferecem recursos automatizados, como **rankings de ações mais baratas segundo Graham**, **rankings de Bazin**, rastreadores de ativos e calculadoras de dividendos, que facilitam enormemente a triagem de oportunidades dentro da B3.

* Prompt 3: Quais são os erros mais comuns de iniciantes segundo as referências utilizadas?
Resposta:
A principal armadilha para os iniciantes é **confundir investimento com especulação**. Eles entram na bolsa de valores buscando enriquecimento rápido por meio de negociações de curtíssimo prazo, como o *Day Trade*. Na prática, essa agitação constante apenas enriquece as corretoras e o governo devido aos altos custos de transação e impostos, enquanto corrói o capital do indivíduo. Em vez de analisar os negócios, o novato frequentemente investe o dinheiro que tem em uma única "tacada", guiado por boatos, intuições infundadas ou "dicas quentes" de terceiros.

Outro erro clássico é **seguir o mercado de forma puramente emocional**. O iniciante costuma comprar ações na euforia (quando os preços estão no topo e todos estão otimistas) e vender no pânico (quando os preços despencam), fazendo exatamente o oposto do que dita a racionalidade financeira. Eles carecem da disciplina necessária para ignorar as flutuações de curto prazo e acabam sendo escravos do sobe e desce das cotações.

A **ilusão de conhecimento** também é uma falha recorrente. Muitos novatos compram ações de empresas apenas porque conhecem ou gostam de seus produtos (por exemplo, tomar café na Starbucks e comprar suas ações por causa disso), ignorando completamente o preço que estão pagando pelo ativo e a saúde contábil do negócio. Esse erro é impulsionado pelo viés cognitivo do **WYSIATI ("O que você vê é tudo o que há")**, no qual a mente tira conclusões precipitadas e constrói histórias coerentes baseadas em informações extremamente limitadas, suprimindo a dúvida e ignorando as estatísticas reais.

Muitos iniciantes também caem na tentação de **comprar ações da moda e IPOs** (Ofertas Públicas Iniciais). Seduzidos por empresas de alto crescimento ou por setores que estão nas manchetes (como empresas de tecnologia), eles pagam preços absurdamente elevados, esquecendo-se da regra de ouro de que até mesmo uma excelente empresa se torna um péssimo negócio se comprada por um valor exagerado. Acreditam, de forma irracional, que o crescimento acelerado se manterá para sempre.

O **excesso de confiança** é outro fator de ruína. Se o novato tem lucro em suas primeiras operações em um mercado de alta, ele tende a confundir sorte com habilidade, tornando-se arrogante e assumindo riscos desproporcionais. Quando o mercado vira e os prejuízos inevitavelmente aparecem, esse mesmo investidor se recusa a assumir a própria falta de preparo, preferindo culpar a corretora, as circunstâncias ou acusar a bolsa de ser um ambiente de desonestos.

Por fim, a **falta de diversificação e planejamento** sela o destino de muitos iniciantes. Eles frequentemente colocam "todos os ovos na mesma cesta", sem antes definir seus objetivos financeiros reais, seu horizonte de tempo e o seu limite de tolerância ao risco. Sem um plano definido e sem proteção, não possuem o estômago necessário para suportar a volatilidade, abandonando seus investimentos com perdas severas no pior momento possível.


# Miniguia de Estudo: Apresente o resultado final consolidado, que deve conter:
* Resumos estruturados do assunto;
* Um glossário com os principais conceitos aprendidos;
* Um conjunto de prompts reutilizáveis:

- Prompt 1
> Faça um resumo dividido em:
>
> * conceito
> * vantagens
> * riscos
> * exemplos
> * quando utilizar

- Prompt 2
> Baseie sua resposta apenas nas fontes enviadas.

- Prompt 3
> Cite qual documento foi utilizado em cada resposta.
