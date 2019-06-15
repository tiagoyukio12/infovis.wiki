![diagrama](https://github.com/tiagoyukio12/TCC-2019/blob/master/doc/PCS3553_laboratorio_engenharia_software_II/diagrama.jpg)

especificar flask e outros ferram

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

# Projeto da Solução Técnica
Erro quadrático entre validação e predição.
Os dados de consumo dos eletrodomésticos serão obtidos a partir de smart meters. Para garantir a integridade destas informações (**NF001**), deve-se utilizar redundância espacial, por meio de votação entre múltiplos sensores do mesmo eletrodoméstico, além de redundância temporal, comparando os resultados atuais com instantes anteriores para identificar possíveis erros de medição. Dos RFs e NFs focados, o NF001 é o único não implementado, devido à existência de data sets de consumo disponíveis publicamente para uso acadêmico.

Para representação destes dados, foram utilizados dois datasets: REDD (Reference Energy Disaggregation Data Set) [1] e Smart [2].

O REDD possui as seguintes características:
* Período entre amostragens dos sensores: 1 s
* Residências disponíveis: 6
* Período total de medições: 1 mês

O Smart possui as seguintes características:
* Período entre amostragens dos sensores: 1 / 15 / 30 min
* Residências disponíveis: 7
* Período total de medições: 3 anos

Os data sets estão disponíveis em formatos csv. Eles são carregados como objetos DataFrames pela biblioteca Pandas, simulando o uso de armazenamento de dados de consumo em plataforma não-volátil (**NF002**).

Atualmente, é necessário carregar todos os dados de consumo por arquivo csv. Para otimizar o uso de memória, é possível utilizar o formato HDF5 (Hierarchical Data Format 5).

> HDF5 is a unique technology suite that makes possible the management of extremely large and complex data collections [3].

Para realizar a comunicação com o usuário por meio de linguagem natural (**RF002**), será utilizado o Dialogflow. Ele permite identificar intenções do usuário para enviar a consulta adequada

Foi utilizado o modelo de predição ARIMA, o qual permite estimar séries históricas dependentes de seus valores anteriores (AR - Auto Regressive), com médias variáveis (MA - Moving Average), e com graus de subtração em relação a valores anteriores (I - Integrated).

A variante utilizada neste projeto é o SARIMA, possibilitando considerar a sazonalidade das séries de consumo. Por exemplo, para frequências de amostragem diários, é interessante utilizar sazonalidade de 7 períodos, e para taxa mensal, de 12 períodos. O SARIMA não é utilizado para séries de períodos semanais, por possuírem períodos muito longos, de 52 semanas.

O data set Smart possui também informações diárias de temperatura, umidade, visibilidade, temperatura ambiente, pressão, velocidade do vento, e precipitação. É possível utilizar o modelo ARIMAX para incorporar estas variáveis explicatórias à predição.

Para escolha adequada da variante e dos parâmetros (**NF005**), é escolhido o modelo com menor AIC (Akaike Information Criterion). O AIC mede a aderência ao conjunto de dados e seu trade-off com a simplicidade do modelo.

# Referências
[1] J. Zico Kolter and Matthew J. Johnson. **REDD: A public data set for energy disaggregation research**. SustKDD workshop on Data Mining Applications in Sustainability, 2011.

[2] Sean Barker et al. **Smart\*: An Open Data Set and Tools for Enabling Research in Sustainable Homes**. SustKDD workshop on Data Mining Applications in Sustainability, 2012.

[3] The HDF Group. **WHAT IS HDF5?**. Disponível em: [https://support.hdfgroup.org/HDF5/whatishdf5.html](https://support.hdfgroup.org/HDF5/whatishdf5.html). Acessado em 14/06/2019.