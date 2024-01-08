## Resumo do Funcionamento

O sistema de monitoramento de rede consiste em vários serviços Docker que trabalham juntos para monitorar, simular condições de rede e visualizar métricas. Aqui está um resumo do funcionamento:


![big_picturev4](https://github.com/GABRIELalmeida0/Projeto-integrador-Servico-de-Monitoramento-de-KPI-de-Rede/assets/107738969/38be8445-764f-473c-94cd-8bf6f7b89fb9)

1. **Serviço de Monitoramento (`app-metrics`):**
   - Este serviço executa um servidor Python que coleta métricas de rede usando a biblioteca `icmplib`.
   - As métricas, como atraso (delay), jitter e perda de pacotes, são expostas por meio de uma API Flask.
   - Um objeto `Gauge` do Prometheus é atualizado com essas métricas.

2. **Cliente de Simulação (`user01`):**
   - Um cliente Docker que simula alterações na rede.
   - Utiliza um cron job para executar comandos que alteram os parâmetros da interface de rede.

3. **Serviço de Prometheus (`prometheus-local`):**
   - Um serviço que executa uma instância local do Prometheus para coletar e armazenar métricas.
   - Configurado para escutar métricas expostas pelo serviço de monitoramento.
   - Armazena dados em um volume Docker para persistência.

4. **Serviço Grafana (`grafana-local`):**
   - Executa uma instância local do Grafana para visualização de métricas.
   - Configurado para se conectar ao Prometheus como uma fonte de dados.
   - Permite a criação de dashboards para análise visual.

5. **Servidor de Streaming (`streaming_server`):**
   - Um serviço que fornece um servidor de streaming utilizando o `ffmpeg`.
   - Usado para simular tráfego de rede de mídia.
