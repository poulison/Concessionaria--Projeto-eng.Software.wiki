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

| Nome da Tarefa | Escolher o modelo do carro |
|---------------|-----------------------------|
| **Dados de entrada** | Carros disponíveis na concessionária |
| **Detalhamento do passo a passo da tarefa** | Cliente escolhe, de acordo com os carros disponíveis na concessionária, qual carro deseja comprar |
| **Dados de saída** | Carro escolhido |

| Nome da Tarefa | Consulta o valor do carro |
|---------------|--------------------------|
| **Dados de entrada** | Recebe o carro escolhido |
| **Detalhamento do passo a passo da tarefa** | Vendedor consulta o setor financeiro sobre o valor do carro |
| **Dados de saída** | Solicita o valor do carro |

| Nome da Tarefa | Retorna o valor do carro |
|---------------|--------------------------|
| **Dados de entrada** | Solicitação sobre o valor do carro |
| **Detalhamento do passo a passo da tarefa** | Setor financeiro envia o valor do carro e o tempo de garantia para o vendedor informar ao cliente |
| **Dados de saída** | Valor do carro |

---

## Processo de Pagamento  

| Nome da Tarefa | Negociação de preços e método de pagamento |
|---------------|--------------------------------------------|
| **Dados de entrada** | Valor do carro |
| **Detalhamento do passo a passo da tarefa** | O vendedor propõe ao cliente o valor do carro, o cliente negocia até chegarem a um acordo. Também decidem o método de pagamento, garantia e serviços de revisão. |
| **Dados de saída** | Envia proposta |

| Nome da Tarefa | Aprovação da proposta |
|---------------|----------------------|
| **Dados de entrada** | Recebe proposta do vendedor |
| **Detalhamento do passo a passo da tarefa** | Cliente analisa a proposta e, se estiver de acordo, passam para a próxima etapa |
| **Dados de saída** | Envia uma confirmação da proposta |

| Nome da Tarefa | Apresentação do contrato |
|---------------|--------------------------|
| **Dados de entrada** | Recebe a confirmação da proposta |
| **Detalhamento do passo a passo da tarefa** | Vendedor apresenta ao cliente o contrato veicular, formalizando o vínculo entre as partes |
| **Dados de saída** | Envia o contrato com os termos acordados |

| Nome da Tarefa | Assinatura do contrato |
|---------------|----------------------|
| **Dados de entrada** | Recebe o contrato |
| **Detalhamento do passo a passo da tarefa** | Cliente assina o contrato para confirmar o acordo entre as partes envolvidas no processo |
| **Dados de saída** | Envia o contrato assinado |

| Nome da Tarefa | Pagamento |
|---------------|----------|
| **Dados de entrada** | Recebe o contrato assinado |
| **Detalhamento do passo a passo da tarefa** | Cliente envia o pagamento do carro para o setor financeiro |
| **Dados de saída** | Envia o pagamento do carro |

| Nome da Tarefa | Aprovação do pagamento |
|---------------|----------------------|
| **Dados de entrada** | Recebe o pagamento |
| **Detalhamento do passo a passo da tarefa** | Setor financeiro aprova o pagamento, formaliza a documentação do contrato (assina o contrato de venda e financiamento) e envia uma solicitação ao fornecedor para o envio do carro |
| **Dados de saída** | Envia uma solicitação da entrega do carro |

---

## Processo de Pós-Venda  

| Nome da Tarefa | Envio do carro para a concessionária |
|---------------|-------------------------------------|
| **Dados de entrada** | Recebe a solicitação da entrega do carro |
| **Detalhamento do passo a passo da tarefa** | O fornecedor envia o carro para a concessionária para que o cliente possa recebê-lo |
| **Dados de saída** | Envia o carro |

| Nome da Tarefa | Recebe o carro |
|---------------|--------------|
| **Dados de entrada** | Recebe o carro |
| **Detalhamento do passo a passo da tarefa** | A concessionária recebe o carro para poder entregá-lo ao cliente |
| **Dados de saída** | Envia mensagem para o cliente |

