RF001 | Informar histórico de consumo de energia por eletrodoméstico por meio de interface gráfica
--- | ---
**Complemento** | Informa ao usuário o consumo instantâneo por eletrodoméstico monitorado por meio de aplicativo para celular.

RF002 | Informar dados de consumo de energia por meio de linguagem natural
--- | ---
**Complemento** | Informa ao usuário o consumo instantâneo por eletrodoméstico monitorado por meio de interação por voz ou texto.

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

NF003 | Tempo de resposta para notificação de pico de consumo
--- | ---
**Complemento** | Garantir tempo de resposta <5s em situações críticas de congestionamento ou falha de equipamento por meio de alocação de rede dedicada e redundâncias na topologia.

NF004 | Garantir envio de notificação de pico de consumo durante indisponibilidade da rede local
--- | ---
**Complemento** | Garantir que o morador tenha conhecimento do pico de consumo por meio de aviso sonoro ou visual no próprio módulo de IoT.

NF005 | Garantir conformidade da predição de consumo elétrico
--- | ---
**Complemento** | Usar estimadores de comportamento de modelos estatísticos como Akaike Information Criterion (AIC) para definir o melhor modelo.
