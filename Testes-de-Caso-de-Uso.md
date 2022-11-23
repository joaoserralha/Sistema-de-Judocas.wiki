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
| Registro CBJ | Válido | Válido |  Vazio |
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
| Pós-condições| Cadastrado, emite a carteira de filiado | Erro: Dados inválidos | Erro: Dados obrigatórios não fornecidos |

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