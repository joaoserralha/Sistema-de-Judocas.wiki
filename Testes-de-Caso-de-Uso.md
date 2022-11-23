## 1. E1 - Adicionar Aluno

### 1.1 Tabela de Cenários

| Cenário 01| Fluxo Principal | |
| - | - | - |
| Cenário 02 | Fluxo Principal | Fluxo Alternativo 6a |
| Cenário 03 | Fluxo Principal | Fluxo Alternativo 6b |


### 1.2 Tabela de Decisão

| Condição | Cenário 01 |  Cenário 02 |  Cenário 03 |
| :- | :- | :- |  :- |
| Nome | Válido | Válido | Vazio |
| Registro CBJ | Válido | Válido |  Vazio 
| Data de nascimento | Válido | Inválido | Vazio |
| Endereço | Válido | Válido |  Vazio |
| Telefone 1 | Válido | Inválido | Vazio |
| Telefone 2 | Válido | Válido | Vazio | 
| Email | Válido | Inválido | Vazio |
| RG | Válido | Inválido | Vazio 
| Orgão Expedidor | Válido | Válido | Vazio |
| CPF | Válido | Inválido | Vazio |
| Faixas | Válido | Válido | Válido |
| Observações | Válido | Válido | Válido |
| Pós-condições| Cadastrado, emite a carteira de filiado | Erro: Dados inválidos, solicita o preenchimento | Erro: Dados obrigatórios não fornecidos, solicita o preenchimento |

### 1.3 Roteiro de Teste

#### 1.3.1 Cenário 01

1. Assegure que a tela atual seja a principal
2. Selecione a opção de cadastrar aluno
3. Insira os dados do Aluno
    * Nome: John Doe
    * Registro CBJ: 12345
    * Data de Nascimento: 01/01/2001
    * Endereço: Rua Deputado Benoni Portela, Número 877,  Bairro Gurupi, Teresina, Piauí
    * Telefone 1: (11) 25145-9460
    * Telefone 2: " ".
    * Email: johndoe@mail.com
    * RG: 46.363.893-1
    * Orgão Expedidor: SSP
    * CPF: 861.516.060-00
    * Faixas: N.A.
    * Observações: N.A.
4. Verificar a mensagem de confirmação do cadastro e emissão da carteira de filiado.


#### 1.3.2 Cenário 02

1. Assegure que a tela atual seja a principal
2. Selecione a opção de cadastrar aluno
3. Insira os dados do Aluno
    * Nome: John Doe
    * Registro CBJ: 12345
    * Data de Nascimento: 12/12/1000
    * Endereço: Rua Deputado Benoni Portela, Número 877,  Bairro Gurupi, Teresina, Piauí
    * Telefone 1: "abvfg"
    * Telefone 2: " ".
    * Email:  @mail
    * RG: 46.363.893
    * Orgão Expedidor: SSP
    * CPF: 861.516.060
    * Faixas: N.A.
    * Observações: N.A.
4. Verificar a mensagem de alerta sobre os campos inválidos.

#### 1.3.3 Cenário 03

1. Assegure que a tela atual seja a principal
2. Selecione a opção de cadastrar aluno
3. Insira os dados do Aluno
    * Nome: " "
    * Registro CBJ: " "
    * Data de Nascimento: " "
    * Endereço: " "
    * Telefone 1: " "
    * Telefone 2: " ".
    * Email: " "
    * RG: " "
    * Orgão Expedidor: " "
    * CPF: " "
    * Faixas: N.A.
    * Observações: N.A.
4. Verificar a mensagem de alerta sobre os campos obrigatórios.

<!--------------------------------------------------->
<!--------------------------------------------------->
<!--------------------------------------------------->

## 2. E2 - Atualizar Aluno

### 2.1 Tabela de Cenários

| Cenário 01| Fluxo Principal | |
| - | - | - |
| Cenário 02 | Fluxo Principal | Fluxo Alternativo 3a |
| Cenário 03 | Fluxo Principal | Fluxo Alternativo 6a |
| Cenário 04 | Fluxo Principal | Fluxo Alternativo 6b |
 
### 2.2 Tabela de Decisão

| Condição | Cenário 01 |  Cenário 02 |  Cenário 03 |  Cenário 04 |
| :- | :- | :- | :- | :- |
| Registro FPIJ | Válido | N.A. | Válido |  Válido |
| Nome | N.A. | Válido | N.A | Vazio | 
| Email | Válido | Válido | Inválido | Vazio |
| Pós-condições| Atualizado | Atualizado | Erro: Dados inválidos, solicita o preenchimento | Erro: Dados obrigatórios não foram fornecidos, solicita o preenchimento |

### 2.3 Roteiro de Teste
Dado que o seguinte Aluno foi registrado:
    • Registro FPIJ: 1
    • Nome: John Doe
    • Registro CBJ: 12345
    • Data de Nascimento: 01/01/2001
    • Endereço: Rua Deputado Benoni Portela, Número 877,  Bairro Gurupi, Teresina, Piauí
    • Telefone 1: (11) 25145-9460
    • Telefone 2: " "
    • Email: johndoe@mail.com
    • RG: 46.363.893-1
    • Orgão Expedidor: SSP
    • CPF: 861.516.060-00
    • Faixas: N.A.
    • Observações: N.A.

#### 2.3.1 Cenário 01

1. Assegure que a tela atual seja a principal
2. Selecione a opção de atualizar aluno
3. Forneça o número de registro FPIJ: "1"
4. Forneça os novos dados do aluno:
   * Email: "johnDnew@mail.com"
5. Seleciona o botão de atualizar dados
6. Verificar a mensagem de confirmação da atualização


#### 2.3.2 Cenário 02

1. Assegure que a tela atual seja a principal
2. Selecione a opção de atualizar aluno
3. Selecione a opção de procurar aluno
4. Forneça os dados conhecidos do aluno:
   * Nome: "John Doe"
5. Selecione o aluno na lista
6. Forneça os novos dados do aluno:
   * Email: "johnDnew@mail.com"
7. Seleciona o botão de atualizar dados
8. Verificar a mensagem de confirmação da atualização 

#### 2.3.3 Cenário 03

1. Assegure que a tela atual seja a principal
2. Selecione a opção de atualizar aluno
3. Forneça o número de registro FPIJ: "1"
4. Forneça os novos dados do aluno:
   * Email: "@ @.com"
5. Seleciona o botão de atualizar dados
6. Verificar a mensagem de alerta sobre os campos inválidos.

#### 2.3.4 Cenário 04

1. Assegure que a tela atual seja a principal
2. Selecione a opção de atualizar aluno
3. Forneça o número de registro FPIJ: "1"
4. Forneça os novos dados do aluno:
   * Nome: "
   * Email: ""
5. Seleciona o botão de atualizar dados
6. Verificar a mensagem de alerta sobre os campos obrigatórios não preenchidos.


<!--------------------------------------------------->
<!--------------------------------------------------->
<!--------------------------------------------------->

## 3. E3 - Buscar Aluno

### 3.1 Tabela de Cenários

| Cenário 01| Fluxo Principal | |
| :- | :- | :- |
| Cenário 02 | Fluxo Principal | Fluxo Alternativo 4a |

### 3.2 Tabela de Decisão

| Condição | Cenário 01 |  Cenário 02 | 
| :- | :- | :- | :- | :- |
| Nome | Válido | Inválido |
| Pós-condições| Aluno(s) encontrado(s) | Nenhum aluno encontrado |

### 3.3 Roteiro de Teste
Dado que o seguinte Aluno foi registrado:
    • Registro FPIJ: 1
    • Nome: John Doe
    • Registro CBJ: 12345
    • Data de Nascimento: 01/01/2001
    • Endereço: Rua Deputado Benoni Portela, Número 877,  Bairro Gurupi, Teresina, Piauí
    • Telefone 1: (11) 25145-9460
    • Telefone 2: " "
    • Email: johndoe@mail.com
    • RG: 46.363.893-1
    • Orgão Expedidor: SSP
    • CPF: 861.516.060-00
    • Faixas: N.A.
    • Observações: N.A.

#### 3.3.1 Cenário 01

1. Assegure que a tela atual seja a principal
2. Selecione a opção de buscar aluno
3. Forneça os dados conhecidos do aluno:
   * Nome: "John Doe"
4. Verificar a lista de alunos encontrados


#### 3.3.2 Cenário 02

1. Assegure que a tela atual seja a principal
2. Selecione a opção de buscar aluno
3. Forneça os dados de um aluno não presente no sistema:
   * Nome: "Bob"
4. Verificar a mensagem de aluno não encontrado