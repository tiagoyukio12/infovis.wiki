Foram focados os seguintes RFs e NFs:

RF001 | Informar histórico de consumo de energia por eletrodoméstico por meio de interface gráfica
--- | ---
**Complemento** | Informa ao usuário o consumo instantâneo por eletrodoméstico monitorado por meio de aplicativo para celular.

RF003 | Alertar o usuário sobre picos de consumo total ou de equipamento
--- | ---
**Complemento** | Utiliza informações do histórico de consumo para detectar picos ou atividades atípicas e alertar o usuário por meio de notificações de texto.

RF004 | Realizar predição de consumo elétrico total
--- | ---
**Complemento** | Informar ao usuário estimativas de consumo diário, semanal, e mensal.

NF001 | Garantir integridade dos dados de consumo energético
--- | ---
**Complemento** | Uso de redundância espacial e temporal por meio de votação com múltiplos sensores e comparação com instantes diferentes.

NF002 | Armazenar dados de consumo em plataforma não-volátil
--- | ---
**Complemento** | Armazenar dados sobre medições dos sensores em nuvem.

NF005 | Garantir conformidade da predição de consumo elétrico
--- | ---
**Complemento** | Usar estimadores de comportamento de modelos estatísticos como Akaike Information Criterion (AIC) para definir o melhor modelo.

Destes, todos foram implementados, com exceção do NF 001 (falar sobre redundâncias).

# Projeto da Solução Técnica
Erro quadrático entre validação e predição.
Para realizar a comunicação com o usuário por meio de linguagem natural (RF002), será utilizado o Dialogflow. 

Com o intuito de testar e selecionar modelos de predição, utilizou-se os datasets REDD e Smart (REFERENCIAR). O REDD (Reference Energy Disaggregation Data Set) possui granularidade temporal de um segundo, com dados de 6 residências em um período de um mês. O Smart dataset possui granularidade de 1, 15 e 30 minutos, embora possua dados de 3 anos de consumo para 7 residências.

Utiliza ARIMA sazonal para predição diária e mensal

# Implementação
Foi utilizado o Jupyter Notebook para implementar e visualizar os dados de consumo e predições dos datasets usados. Nele, é possível escolher qual dos dois datasets deseja-se carregar, visualizar o consumo instantâneo e diário/semanal/mensal de cada canal, e realizar a predição de consumo total ou para um eletrodoméstico específico.

Possui os seguintes queries:

Notebook jupyter - possui os seguintes queries
É necessário utilizar a versão 1.2.0 do scipy
conda install scipy=1.2.0