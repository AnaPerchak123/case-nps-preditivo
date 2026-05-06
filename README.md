## Case NPS Preditivo

## Objetivo

Analisar os fatores que impactam a satisfação do cliente em um e-commerce, utilizando dados operacionais para gerar insights acionáveis e ajudar as áreas a decidir o que corrigir primeiro.

## 1. Entendimento do negócio

### Problema de negócio

A empresa enfrenta dificuldade em entender quais fatores operacionais impactam a satisfação do cliente, uma vez que o NPS é medido apenas ao final da jornada. Isso impede ações preventivas e limita a capacidade de melhorar a experiência de forma proativa.

### Importância do NPS

O NPS é um indicador-chave da experiência do cliente, pois sintetiza a percepção geral da jornada em uma métrica simples e comparável. Ele está diretamente relacionado à lealdade, retenção e crescimento do negócio.

### Áreas impactadas

- **Logística:** atrasos e falhas de entrega impactam diretamente a satisfação  
- **Atendimento:** volume de contatos e tempo de resolução indicam fricção  
- **Produto:** qualidade percebida influencia a experiência  
- **Pricing:** percepção de valor afeta a expectativa do cliente

> **Insight:**  
> O NPS é um excelente indicador de resultado, mas não deve ser utilizado isoladamente como diagnóstico, sendo necessário combiná-lo com dados operacionais.

### Impactos do NPS

- **Recompra:** clientes com alto NPS tendem a recomprar com maior frequência, enquanto detratores apresentam maior risco de churn.  

- **Boca a boca:** promotores impulsionam a marca por meio de recomendações, enquanto detratores podem gerar impactos negativos na reputação.  

- **Market share:** empresas com melhor experiência tendem a reter mais clientes e crescer de forma sustentável no mercado.  

### Indicadores complementares

- Benchmark de NPS no setor  
- SLA logístico (tempo de entrega, taxa de atraso)  
- Taxa de recompra  
- Tempo de atendimento e resolução  
- Indicadores de concorrência (preço, prazo, experiência)  

## 2. Definição da Target 

### Qual variável representa a satisfação do cliente?

A variável que representa a satisfação do cliente é o nps_score, que varia de 0 a 10.

### Por que ela foi escolhida?

O NPS foi escolhido por ser uma métrica amplamente utilizada no mercado para medir a experiência do cliente de forma simples e direta.

- Permite classificar clientes em detratores, neutros e promotores  
- Está diretamente relacionado à lealdade e recomendação da marca  
- Facilita a interpretação para áreas de negócio

### Em que momento da jornada essa informação é coletada?

O NPS é coletado após a finalização da jornada de compra, normalmente depois da entrega do pedido e da experiência completa do cliente, refletindo a experiência final do cliente.


### Existe algum risco de usar essa variável de forma inadequada?

Sim, existem alguns riscos importantes:

- **Caráter reativo:** o NPS é medido após o problema acontecer, não permitindo ação preventiva  
- **Viés de momento:** a nota pode ser influenciada por um único evento (ex: atraso na entrega)  
- **Viés de resposta:** nem todos os clientes respondem à pesquisa  
- **Falta de granularidade:** o NPS indica que há um problema, mas não explica sozinho a causa  

> **Insight:**  
> O NPS é um excelente indicador de resultado, mas não deve ser utilizado isoladamente como diagnóstico, sendo necessário combiná-lo com dados operacionais para identificação das causas da insatisfação.

## Principais insights

- Atrasos na entrega são o principal fator de insatisfação  
- Clientes detratores possuem maior volume de contatos e reclamações  
- Existe um ponto de ruptura na experiência relacionado a atrasos  
- Perfis de clientes (tempo de relacionamento e região) influenciam o nível de satisfação  

## Base de dados

A base contém informações sobre pedidos, logística e atendimento, incluindo variáveis como:

- Dados do pedido (valor, quantidade de itens)
- Dados logísticos (tempo de entrega, atrasos)
- Dados de atendimento (contatos, tempo de resolução)
- Indicadores de satisfação (NPS)

## Como rodar

1. Baixar o dataset e salvar na pasta `/data`
2. Acessar a pasta `/notebooks`
3. Executar o notebook principal (EDA)
4. Garantir que as bibliotecas necessárias estejam instaladas (pandas, matplotlib, seaborn)

## Conclusão

A análise evidencia que a satisfação do cliente está diretamente relacionada a fatores operacionais, especialmente logística e atendimento. A utilização do NPS como indicador, combinada com dados operacionais, ajuda a priorizar onde a operação precisa melhorar primeiro. O principal problema não está no NPS, mas na operação que gera a experiência.