## Instruções de Uso

### Pré-requisitos

- Docker e Docker Compose instalados no sistema.
- Certifique-se de que todas as dependências, como bibliotecas Python e pacotes necessários, estejam instaladas.

### Passos para Executar o Sistema

1. **Construindo o ambiente automaticamente:**

   - No diretório raiz do projeto, execute o seguinte comando para construir todas as imagens Docker necessárias:

     ```bash
     sudo python3 conteinernet.py 
     ```

   - Isso iniciará os contêineres em segundo plano e subira toda a topologia automaticamente, com as pastas e os vídeos necessários para realização da experimentação.




2. **rodar código para iniciar as requisições, a captura do vídeo e, a criação dos experimentos para retirada e analise posterior do MOS e fazer a retirada das métricas automaticamente:**

   -No diretório raiz do projeto, execute o seguinte comando para automatização dos processos de captura de métricas e requisições do vido, além da criação de experimentos que serão usados posteriormente para retirada do MOS:

     ```bash
     python3 curl.py 
     ```


3. **criação do dataset com base nos experimentos criados com o código anteriormente. Esse dataset servirá para retirada do MOS e sejam escolhidas amostras da condição da rede e da condição do vídeo, para se poder fazer o teste com base na rede do cliente de forma mais precisa.:**

   - No diretório raiz do projeto, execute o seguinte comando para criação do dataset:

     ```bash
     python3 ssim_for_mos.py 
     ```


4. **Testes manuais para visualização dos videos com a perspectiva do cliente com base nas amostras retiradas do dataset anterior:**

   - Depois de se analisar o dataset criado anteriormente, escolha 6 amostras que atendam a tabela MOS estipulada para se aproximar da percepção do cliente.

   - pegue as 6 amostras e mude o código "curl.sh" para criação dos experimentos de comparação entre os vídeos

     ```bash

     # exemplo do código curl.sh.
     curl "http://localhost:5000/capture_streaming?node_name=d2&delay=20ms&jitter=50ms&loss=5%"
     curl "http://localhost:5000/capture_streaming?node_name=d2&delay=25ms&jitter=50ms&loss=0.1%"
     curl "http://localhost:5000/capture_streaming?node_name=d2&delay=200ms&jitter=200ms&loss=2%"

     ```
   - abra o vídeo original e o vídeo com a percepção do usuário

     ```bash

     # abrindo video original
     ffplay [caminho_do_video_original]
     

     ```
     ```bash

     # abrindo video do experimento
     ffplay [caminho_do_video_do experimento]
     
     ```


Essas instruções fornecem uma visão geral de como iniciar e interagir com o sistema de monitoramento de rede usando Containernet, Python, Flask, FFmpeg, MediaMTX, e outras bibliotecas do Python. Certifique-se de ajustar as configurações conforme necessário para atender às suas necessidades específicas.

Isso é um projeto em andamento. Serão adicionadas novas modificações futuramente.
