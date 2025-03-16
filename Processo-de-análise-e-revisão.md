- Detalhamento das tarefas do processo de uma concessionária  
  O processo envolve diferentes etapas fundamentais para o funcionamento da concessionária. Serão detalhados os processos de venda, pagamento, entrega e controle de estoque. Cada etapa será analisada para garantir eficiência e organização, desde o primeiro contato com o cliente até a finalização da entrega do veículo, assegurando também a correta gestão dos estoques.

## Processo de Venda de Veículo  

| Nome da Tarefa | Solicitar informações de carros disponíveis |
|---------------|---------------------------------------------|
| **Dados de entrada** | Início |
| **Detalhamento do passo a passo da tarefa** | Cliente requisita ao vendedor quais os carros disponíveis na concessionária |
| **Dados de saída** | Requerimento dos carros disponíveis |

| Nome da Tarefa | Consulta de carros disponíveis |
|---------------|--------------------------------|
| **Dados de entrada** | Requerimento dos carros disponíveis |
| **Detalhamento do passo a passo da tarefa** | Vendedor requisita ao fornecedor quais os carros em estoque na concessionária |
| **Dados de saída** | Mensagem para o fornecedor |

| Nome da Tarefa | Retorna os carros disponíveis |
|---------------|--------------------------------|
| **Dados de entrada** | Recebe a tarefa de ver os carros disponíveis |
| **Detalhamento do passo a passo da tarefa** | Fornecedor recebe a mensagem do vendedor sobre a requisição e responde com a lista de carros em estoque |
| **Dados de saída** | Lista de carros disponíveis |


