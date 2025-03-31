## Requisitos Funcionais

### **RF1: O sistema deve ser capaz de registrar Veículos**
* A equipe responsável irá inserir os dados de modelo, motor, tipo de combustível, marca, cor, ano e quantidade no sistema.

### **RF2: O sistema deve possibilitar consultar os veículos registrados**
* Ele terá uma ferramenta de pesquisa a partir de filtros selecionados, após escolhidos os filtros apareceram os carros que atendem os requisitos ditados previamente.

### **RF3: O sistema deve aceitar o cadastro de clientes**
* Irá receber o nome, CPF, data de nascimento, numero de telefone, e-mail e senha para o cadastro. Assim possibilitando o mais fácil acesso aos dados necessários além de registrar os dados de pagamento de cada cliente)

### **RF4: O sistema deve realizar a simulação de financiamentos**
* Deve realizar o financiamento considerando dados como a entrada, prazo e juros

### **RF5: O sistema deve ter um controle de estoque**
* Deve ser registrado de maneira precisa a quantidade de veículos disponíveis em estoque, assim sendo constantemente atualizado.

### **RF6: O sistema deve estar presente nas vendas**
* Assim registrando cada venda, além de gerar dados como a nota fiscal após receber os dados do comprador forma de cliente e preço pago

### **RF7: Gerar relatório de vendas**
* Deve gerar um relatório mensal mostrando todas as vendas efetuadas no mês

### **RF8: Integração com redes de pagamento**
* Integrar sistemas de pagamento para permitir pagamento online online usando cartão, pix e boleto

### **RF9:Conexão api**
* O sistema vai se integrar-se a uma API confiável  como Mercado Pago

### **RF10: Alertas de vencimentos**
* O sistema vai alertar o usuário quando a garantia e/ou a parcela estiver próxima da expiração.

## Requisitos não funcionais

### **RNF1: Banco de dados para armazenar dados inseridos**
* Terá um banco de dados onde todos os dados inseridos por nós e pelos clientes serão adicionados nele através de uma conexão entre o software e o banco de dados

### **RNF2: Uso do SQL Server da Microsoft**
* A linguagem escolhida para o banco de dados foi o SQL Server da Microsoft

### **RFN3: Segurança e Governança de Dados**
* A segurança será garantida a partir de um sistema de acesso restrito, onde apenas usuários autorizados terão acesso a dados específicos, de acordo com suas funções.

### **RNF4 Desempenho:**
* O sistema deve ser capaz de processar até 10.000 transações simultâneas sem degradação de desempenho e isso so sera possivel por conta do sistema de cloud

### **RFN5 Intuitivo:**
* O sistema deve ser entendível em simples de usar, para que não haja desistência durante a compra de um carro e sim incentivo onde todas as abas e para que elas servem esteja bem explícito

### **RFN6 Pagamento eficiente:**
* As requisições vão ser otimizadas para garantir resposta abaixo de 5 segundos, utilizando APIs eficientes, conexões assíncronas, cache de dados e redução de latência.

### **RFN7: Backup e Recuperação de Dados**
* O sistema vai ter um mecanismo de backup diário dos dados, com capacidade de recuperação completa em caso de falha, garantindo a integridade e segurança das informações.

## Regra de negócio

### REGRAS DE NEGÓCIO PARA VENDAS

* RN01 - O sistema poderá registrar veículos somente se os dados de modelo, motor, tipo de combustível, cor, ano e quantidade forem informados.

* RN02 - O usuário somente consegue completar o cadastro se informar todos os dados necessários pessoais e de pagamento.

### REGRAS DE NEGÓCIO PARA PAGAMENTO
* RN03 - O sistema deve permitir diferentes formas de pagamento: à vista, parcelado ou financiamento (cartão, PIX ou boleto) via bancos parceiros.

### REGRAS DE NEGÓCIO PARA ESTOQUE
* RN04 - O sistema deve registrar cada veículo com informações como modelo, marca, ano, cor, preço, status (disponível, reservado, vendido).

### REGRAS DE NEGÓCIO PARA PÓS-VENDA
* RN05 - O sistema deve registrar as garantias de cada veículo vendido e alertar quando estiver próximo da expiração.


