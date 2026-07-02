# Miniguia de Estudos - Investimentos com NotebookLM

## Contexto

Este projeto foi desenvolvido como parte do desafio da DIO utilizando o NotebookLM como ferramenta de aprendizagem ativa.

O tema escolhido foi **Investimentos**, com foco em análise fundamentalista, estratégias de investimento de longo prazo e construção de patrimônio.

A proposta foi utilizar fontes confiáveis para criar um caderno temático capaz de responder dúvidas, comparar métodos de investimento e servir como material de consulta durante futuros estudos.

## Objetivos

- Aprender os principais conceitos da análise fundamentalista.
- Comparar diferentes estratégias de investimento.
- Entender os métodos de Benjamin Graham e Décio Bazin.
- Construir um material de consulta utilizando IA.
- Desenvolver prompts reutilizáveis para estudos futuros.

## Curadoria de Fontes

| Fonte | Objetivo |
|--------|----------|
| https://investidor10.com.br/conteudo/benjamin-graham | Estudar os princípios da análise fundamentalista de Benjamin Graham. |
| https://investidor10.com.br/conteudo/metodo-bazin | Entender o Método Bazin para seleção de ações pagadoras de dividendos. |
| https://investidor10.com.br/conteudo/estrategia-de-decio-bazin | Conhecer a estratégia prática utilizada por Décio Bazin. |
| https://br.investing.com/academy/trading/melhores-estrategias-de-investimento/ | Comparar diferentes estratégias de investimento. |
| https://blog.xpeducacao.com.br/estrategias-de-investimento/ | Complementar o estudo sobre estratégias de longo prazo. |
| https://www.youtube.com/watch?v=fMo_xntieUo | Audiobook "O Investidor Inteligente". |
| https://www.youtube.com/watch?v=W6q2fth7HKY | Audiobook "Faça Fortuna com Ações Antes que Seja Tarde". |
| https://www.youtube.com/watch?v=3HyK-n6SIRc | Audiobook "Rápido e Devagar". |

## Engenharia de Prompts

### Prompt 1

"Compare o Método Bazin com o Método Graham."

Resultado:

A IA realizou uma comparação detalhada dos dois métodos.

Ponto positivo:

- comparação clara
- explicou fórmulas
- mostrou diferenças

Limitação:

A resposta ficou muito extensa.

---

### Prompt 2

"Compare o Método Bazin e Graham em formato de tabela."

Resultado:

A resposta ficou mais organizada.

Aprendizado:

Adicionar o formato desejado melhora bastante a resposta.

---

### Prompt 3

"Compare os dois métodos utilizando apenas as fontes enviadas."

Resultado:

A resposta ficou mais confiável e evitou informações externas.

Aprendizado:

Limitar as fontes aumenta a qualidade do estudo.

## Cicatrizes (Troubleshooting)

Durante o desenvolvimento encontrei alguns desafios:

- Algumas respostas utilizavam conhecimento externo em vez das fontes enviadas.
- Alguns prompts geravam respostas muito extensas.

Soluções utilizadas:

- Solicitar que a IA utilizasse apenas os documentos enviados.
- Pedir respostas em formato de tabela.
- Solicitar citações das fontes utilizadas.
- Dividir perguntas grandes em perguntas menores.

# Miniguia de Estudos

## O que é Análise Fundamentalista

É uma metodologia que avalia empresas utilizando indicadores financeiros para encontrar ativos negociados abaixo do seu valor real.

---

## Método Benjamin Graham

Objetivo:

Comprar empresas descontadas em relação ao seu valor intrínseco.

Principais indicadores:

- LPA
- VPA
- P/L
- P/VP
- Margem de Segurança

Vantagens:

- Redução do risco
- Foco no longo prazo

Desvantagens:

- Pouco aplicável para empresas de crescimento.

---

## Método Décio Bazin

Objetivo:

Construir renda passiva através de dividendos.

Critérios:

- Dividend Yield acima de 6%
- Empresas lucrativas
- Baixo endividamento
- Liquidez

Vantagens:

- Fluxo constante de dividendos

Desvantagens:

- Pode deixar passar empresas de crescimento.

---

## Comparação

| Graham | Bazin |
|---------|-------|
| Crescimento patrimonial | Dividendos |
| Valor Intrínseco | Dividend Yield |
| Margem de Segurança | Preço-Teto |

# Glossário

**Análise Fundamentalista**

Avaliação financeira de empresas.

**Dividend Yield**

Percentual pago em dividendos em relação ao preço da ação.

**Margem de Segurança**

Diferença entre o valor intrínseco e o preço de mercado.

**Valor Intrínseco**

Preço justo estimado de uma empresa.

**LPA**

Lucro por ação.

**VPA**

Valor patrimonial por ação.

**P/L**

Preço dividido pelo lucro.

**P/VP**

Preço dividido pelo patrimônio.

**Dividendos**

Parte do lucro distribuída aos acionistas.

**B3**

Bolsa de Valores brasileira.

# Aprendizados Obtidos

Ao utilizar o NotebookLM foi possível perceber que:

- A qualidade das respostas depende diretamente da qualidade dos documentos enviados.
- Prompts específicos produzem respostas significativamente melhores.
- Solicitar tabelas, resumos e comparações melhora a organização do conteúdo.
- Limitar a resposta às fontes reduz alucinações da IA.
- O NotebookLM é excelente para revisão de conteúdos técnicos.

# Biblioteca de Prompts

## Resumo

Faça um resumo dividido em:

- Conceito
- Funcionamento
- Vantagens
- Desvantagens
- Exemplos

---

## Comparação

Compare os dois métodos em formato de tabela.

---

## Explicação

Explique este conceito como se eu fosse iniciante.

---

## Revisão

Crie 10 perguntas sobre este conteúdo.

---

## Flashcards

Crie flashcards de perguntas e respostas.

---

## Quiz

Monte um quiz com 20 questões.

---

## Mapa Mental

Organize o conteúdo em formato de mapa mental.

---

## Referências

Informe qual documento foi utilizado em cada resposta.

---

## Limitação

Baseie sua resposta apenas nas fontes enviadas.

