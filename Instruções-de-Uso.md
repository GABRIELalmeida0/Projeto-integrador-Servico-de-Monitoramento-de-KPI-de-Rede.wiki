## Instruções de Uso

### Pré-requisitos

- Docker e Docker Compose instalados no sistema.
- Certifique-se de que todas as dependências, como bibliotecas Python e pacotes necessários, estejam instaladas.

### Passos para Executar o Sistema

1. **Construir Imagens Docker:**
   - No diretório raiz do projeto, execute o seguinte comando para construir todas as imagens Docker necessárias:

     ```bash
     docker-compose build
     ```

2. **Iniciar Serviços:**
   - Inicie todos os serviços definidos no arquivo `docker-compose.yml`:

     ```bash
     docker-compose up -d
     ```

   - Isso iniciará os contêineres em segundo plano.

3. **Acessar Grafana:**
   - Após iniciar os serviços, acesse o Grafana em [http://localhost:3000](http://localhost:3000).
   - Use as credenciais padrão (admin/admin) para fazer login.
   - Adicione Prometheus como uma fonte de dados no Grafana.

4. **Importar Dashboards:**
   - Importe dashboards pré-configurados no Grafana para visualizar métricas de rede.
   - Pode haver modelos prontos disponíveis online ou crie seus próprios dashboards conforme necessário.

5. **Visualizar Métricas:**
   - Agora, você deve poder visualizar métricas de rede no Grafana, incluindo atraso, jitter e perda de pacotes.

6. **Simular Alterações na Rede (Opcional):**
   - Se desejar simular alterações na rede, você pode iniciar o cliente de simulação:

     ```bash
     docker-compose exec client bash
     # Execute os comandos necessários para simular alterações na rede dentro do contêiner do cliente.
     ```

7. **Encerrar o Sistema:**
   - Para encerrar o sistema e parar todos os contêineres, execute:

     ```bash
     docker-compose down
     ```

Essas instruções fornecem uma visão geral de como iniciar e interagir com o sistema de monitoramento de rede usando Docker e Docker Compose. Certifique-se de ajustar as configurações conforme necessário para atender às suas necessidades específicas.

Isso é um projeto em andamento. Serão adicionadas novas modificações futuramente.