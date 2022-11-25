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
| Entidade | Válido | Válido | Vazio |
| Professor | Válido | Válido | Vazio |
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
4. Seleciona uma entidade: JudoPlus
5. Seleciona um professor: Digory
6. Verificar a mensagem de confirmação do cadastro e emissão da carteira de filiado.


#### 1.3.2 Cenário 02

1. Assegure que a tela atual seja a principal
2. Selecione a opção de cadastrar aluno
3. Insira os dados do Aluno
    * Nome: John Doe
    * Registro CBJ: 12345
    * Data de Nascimento: 12/12/1000
    * Endereço: Rua Deputado Benoni Portela, Número 877,  Bairro Gurupi, Teresina, Piauí
    * Telefone 1: "abvfg"
    * Telefone 2: " "
    * Email:  @mail
    * RG: 46.363.893
    * Orgão Expedidor: SSP
    * CPF: 861.516.060
    * Faixas: N.A.
    * Observações: N.A.
4. Seleciona uma entidade: JudoPlus
5. Seleciona um professor: Digory
6. Verificar a mensagem de alerta sobre os campos inválidos.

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
<ul>
    <li>Registro FPIJ: 1</li>
    <li>Nome: John Doe</li>
    <li>Registro CBJ: 12345</li>
    <li>Data de Nascimento: 01/01/2001</li>
    <li>Endereço: Rua Deputado Benoni Portela, Número 877,  Bairro Gurupi, Teresina, Piauí</li>
    <li>Telefone 1: (11) 25145-9460</li>
    <li>Telefone 2: " "</li>
    <li>Email: johndoe@mail.com</li>
    <li>RG: 46.363.893-1</li>
    <li>Orgão Expedidor: SSP</li>
    <li>CPF: 861.516.060-00</li>
    <li>Faixas: N.A.</li>
    <li>Observações: N.A.</li>
    <li>Professor: Digory</li>
    <li>Entidade: JudoPlus</li>
</ul>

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
| :- | :- | :- |
| Nome | Válido | Inválido |
| Pós-condições| Aluno(s) encontrado(s) | Nenhum aluno encontrado |

### 3.3 Roteiro de Teste
Dado que o seguinte Aluno foi registrado:
<ul>
   <li>Registro FPIJ: 1</li>
   <li>Nome: John Doe</li>
   <li>Registro CBJ: 12345</li>
   <li>Data de Nascimento: 01/01/2001</li>
   <li>Endereço: Rua Deputado Benoni Portela, Número 877,  Bairro Gurupi, Teresina, Piauí</li>
   <li>Telefone 1: (11) 25145-9460</li>
   <li>Telefone 2: " "</li>
   <li>Email: johndoe@mail.com</li>
   <li>RG: 46.363.893-1</li>
   <li>Orgão Expedidor: SSP</li>
   <li>CPF: 861.516.060-00</li>
   <li>Faixas: N.A.</li>
   <li>Observações: N.A.</li>
   <li>Professor: Digory</li>
   <li>Entidade: JudoPlus</li>
</ul>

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


<!--------------------------------------------------->
<!--------------------------------------------------->
<!--------------------------------------------------->


## 4. E4 - Adicionar Professor

### 4.1 Tabela de Cenários

| Cenário 01| Fluxo Principal 4 | |
| - | - | - |
| Cenário 02 | Fluxo Principal 4 | Fluxo Alternativo 4.4a |
| **Cenário 03**| **Fluxo Principal 5** | |
| Cenário 04 | Fluxo Principal 5 | Fluxo Alternativo 7a |
| Cenário 05 | Fluxo Principal 5 | Fluxo Alternativo 7b |

### 4.2 Tabela de Decisão

| Condição | Cenário 01 |  Cenário 02 |  Cenário 03 | Cenário 04 | Cenário 05 |
| :- | :- | :- | :- | :- | :- |
| Tem registro como aluno na FPIJ | Sim    | Sim    | Não      | Não      | Não   |
| Nome                            | Válido |Inválido| Válido   | Válido   | Vazio |
| Registro CBJ                    | N.A.   | N.A.   | Válido   | Válido   | Vazio | 
| Data de nascimento              | N.A.   | N.A.   | Válido   | Inválido | Vazio |
| Endereço                        | N.A.   | N.A.   | Válido   | Válido   | Vazio |
| Telefone 1                      | N.A.   | N.A.   | Válido   | Inválido | Vazio |
| Telefone 2                      | N.A.   | N.A.   | Válido   | Válido   | Vazio | 
| Email                           | N.A.   | N.A.   | Válido   | Inválido | Vazio |
| RG                              | N.A.   | N.A.   | Válido   | Inválido | Vazio |
| Orgão Expedidor                 | N.A.   | N.A.   | Válido   | Válido   | Vazio |
| CPF                             | N.A.   | N.A.   | Válido   | Inválido | Vazio |
| Faixas                          | N.A.   | N.A.   | N.A.     | N.A.     | N.A.  |
| Observações                     | N.A.   | N.A.   | N.A.     | N.A.     | N.A.  |
| Pós-condições| Cadastrado, informa o número filiado | Professor não encontrado| Cadastrado, informa o número filiado | Erro: Dados inválidos, solicita o preenchimento | Erro: Dados obrigatórios não fornecidos, solicita o preenchimento |

### 4.3 Roteiro de Teste

#### 4.3.1 Cenário 01
1. Assegure que a tela atual seja a principal
2. Selecione a opção de cadastrar professor
3. Responda se o professor tem registro como aluno
   * Selecione: "Sim"
4. Busque o professor de nome "Digory"
5. Selecione o professor da lista
6. Verifique a confirmação do cadastro e número de filiado

#### 4.3.2 Cenário 02
1. Assegure que a tela atual seja a principal
2. Selecione a opção de cadastrar professor
3. Responda se o professor tem registro como aluno
   * Selecione: "Sim"
4. Busque o professor de nome "Edmundo"
5. Verifique que o professor não foi encontrado na lista
   
#### 4.3.3 Cenário 03

1. Assegure que a tela atual seja a principal
2. Selecione a opção de cadastrar professor
3. Responda se o professor tem registro como aluno
   * Selecione: "Não"
4. Insira os dados do Professor
    * Nome: Digory
    * Registro CBJ: 34561
    * Data de Nascimento: 12/12/1982
    * Endereço: Rua Sepá, Número 11,  Bairro Algum, Teresina, Piauí
    * Telefone 1: "(86) 73242-9451"
    * Telefone 2: " ".
    * Email:  digory@mail
    * RG: 12.916.519-0
    * Orgão Expedidor: SSP
    * CPF: 261.120.253-29
    * Faixas: N.A.
    * Observações: N.A.
5. Selecione a entidade "JudoPlus"
6. Verificar a mensagem de confirmação do cadastro e número de filiado.
   
#### 4.3.4 Cenário 04

1. Assegure que a tela atual seja a principal
2. Selecione a opção de cadastrar professor
3. Responda se o professor tem registro como aluno
   * Selecione: "Não"
4. Insira os dados do Professor
    * Nome: Digory
    * Registro CBJ: 34561
    * Data de Nascimento: 12/12/1000
    * Endereço: Rua Sepá, Número 11,  Bairro Algum, Teresina, Piauí
    * Telefone 1: "abvfg"
    * Telefone 2: " ".
    * Email:  @mail
    * RG: 10133
    * Orgão Expedidor: SSP
    * CPF: 158115
    * Faixas: N.A.
    * Observações: N.A.
5. Verificar a mensagem de alerta sobre os campos inválidos.

#### 4.3.5 Cenário 05

1. Assegure que a tela atual seja a principal
2. Selecione a opção de cadastrar professor
3. Responda se o professor tem registro como aluno
   * Selecione: "Não"
4. Insira os dados do Professor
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

## 5. E5 - Atualizar Professor

### 5.1 Tabela de Cenários

| Cenário 01| Fluxo Principal | |
| - | - | - |
| Cenário 02 | Fluxo Principal | Fluxo Alternativo 3a |
| Cenário 03 | Fluxo Principal | Fluxo Alternativo 6a |
| Cenário 04 | Fluxo Principal | Fluxo Alternativo 6b |
 
### 5.2 Tabela de Decisão

| Condição | Cenário 01 |  Cenário 02 |  Cenário 03 |  Cenário 04 |
| :- | :- | :- | :- | :- |
| Registro FPIJ | Válido | N.A. | Válido |  Válido |
| Nome | N.A. | Válido | N.A | Vazio | 
| Email | Válido | Válido | Inválido | Vazio |
| Pós-condições| Atualizado | Atualizado | Erro: Dados inválidos, solicita o preenchimento | Erro: Dados obrigatórios não foram fornecidos, solicita o preenchimento |

### 5.3 Roteiro de Teste
Dado que o seguinte Professor foi registrado:
<ul>
   <li>Registro FPIJ: 2</li>
   <li>Nome: Digory</li>
   <li>Registro CBJ: 34561</li>
   <li>Data de Nascimento: 12/12/1982</li>
   <li>Endereço: Rua Sepá, Número 11,  Bairro Algum, Teresina, Piauí</li>
   <li>Telefone 1: "(86) 73242-9451"</li>
   <li>Telefone 2: " ".</li>
   <li>Email:  digory@mail</li>
   <li>RG: 12.916.519-0</li>
   <li>Orgão Expedidor: SSP</li>
   <li>CPF: 261.120.253-29</li>
   <li>Entidade "JudoPlus"</li>
</ul>

#### 5.3.1 Cenário 01

1. Assegure que a tela atual seja a principal
2. Selecione a opção de atualizar professor
3. Forneça o número de registro FPIJ: "2"
4. Forneça os novos dados do professor:
   * Email: "prof_digory@judoplus.com"
5. Seleciona o botão de atualizar dados
6. Verificar a mensagem de confirmação da atualização


#### 5.3.2 Cenário 02

1. Assegure que a tela atual seja a principal
2. Selecione a opção de atualizar professor
3. Selecione a opção de procurar professor
4. Forneça os dados conhecidos do professor:
   * Nome: "Digory"
5. Selecione o professor na lista
6. Forneça os novos dados do professor:
   * Email: "prof_digory@judoplus.com"
7. Seleciona o botão de atualizar dados
8. Verificar a mensagem de confirmação da atualização 

#### 5.3.3 Cenário 03

1. Assegure que a tela atual seja a principal
2. Selecione a opção de atualizar professor
3. Forneça o número de registro FPIJ: "1"
4. Forneça os novos dados do professor:
   * Email: "@ @.com"
5. Seleciona o botão de atualizar dados
6. Verificar a mensagem de alerta sobre os campos inválidos.

#### 5.3.4 Cenário 04

1. Assegure que a tela atual seja a principal
2. Selecione a opção de atualizar professor
3. Forneça o número de registro FPIJ: "1"
4. Forneça os novos dados do professor:
   * Nome: "
   * Email: ""
5. Seleciona o botão de atualizar dados
6. Verificar a mensagem de alerta sobre os campos obrigatórios não preenchidos.


<!--------------------------------------------------->
<!--------------------------------------------------->
<!--------------------------------------------------->

## 6. E3 - Buscar Professor

### 6.1 Tabela de Cenários

| Cenário 01| Fluxo Principal | |
| :- | :- | :- |
| Cenário 02 | Fluxo Principal | Fluxo Alternativo 4a |

### 6.2 Tabela de Decisão

| Condição | Cenário 01 |  Cenário 02 | 
| :- | :- | :- |
| Nome | Válido | Inválido |
| Pós-condições| Professor(es) encontrado(s) | Nenhum professor encontrado |

### 6.3 Roteiro de Teste
Dado que o seguinte Professor foi registrado:
<ul>
   <li>Registro FPIJ: 2</li>
   <li>Nome: Digory</li>
   <li>Registro CBJ: 34561</li>
   <li>Data de Nascimento: 12/12/1982</li>
   <li>Endereço: Rua Sepá, Número 11,  Bairro Algum, Teresina, Piauí</li>
   <li>Telefone 1: "(86) 73242-9451"</li>
   <li>Telefone 2: " "</li>
   <li>Email:  digory@mail</li>
   <li>RG: 12.916.519-0</li>
   <li>Orgão Expedidor: SSP</li>
   <li>CPF: 261.120.253-29</li>
   <li>Entidade "JudoPlus"</li>
</ul>

#### 6.3.1 Cenário 01

1. Assegure que a tela atual seja a principal
2. Selecione a opção de buscar professor
3. Forneça os dados conhecidos do professor:
   * Nome: "Digory"
4. Verificar a lista de professores encontrados


#### 6.3.2 Cenário 02

1. Assegure que a tela atual seja a principal
2. Selecione a opção de buscar professor
3. Forneça os dados de um professor não presente no sistema:
   * Nome: "Bob"
4. Verificar a mensagem de professor não encontrado


<!--------------------------------------------------->
<!--------------------------------------------------->
<!--------------------------------------------------->

## 7. E7 - Adicionar Entidade

### 7.1 Tabela de Cenários

| Cenário 01| Fluxo Principal | |
| - | - | - |
| Cenário 02 | Fluxo Principal | Fluxo Alternativo 5a |
| Cenário 03 | Fluxo Principal | Fluxo Alternativo 5b |


### 7.2 Tabela de Decisão

| Condição | Cenário 01 |  Cenário 02 |  Cenário 03 |
| :- | :- | :- |  :- |
| Nome       | Válido | Válido | Vazio |
| Telefone 1 | Válido | Inválido | Vazio |
| Telefone 2 | Válido | Inválido | Vazio |
| CNPJ       | Válido | Inválido | Vazio |
| Endereço   | Válido | Válido | Vazio |
| Pós-condições| Cadastrado | Erro: Dados inválidos, solicita o preenchimento | Erro: Dados obrigatórios não fornecidos, solicita o preenchimento |

### 7.3 Roteiro de Teste

#### 7.3.1 Cenário 01

1. Assegure que a tela atual seja a principal
2. Selecione a opção de cadastrar entidade
3. Insira os dados da Entidade
    * Nome: JudoPlus
    * CNPJ: 62.055.474/0001-98
    * Endereço: Rua Deputado Benoni Portela, Número 880,  Bairro Gurupi, Teresina, Piauí
    * Telefone 1: (86) 64675-4661
    * Telefone 2: (11) 25145-9460.
4. Verificar a mensagem de confirmação do cadastro


#### 7.3.2 Cenário 02

1. Assegure que a tela atual seja a principal
2. Selecione a opção de cadastrar entidade
3. Insira os dados da Entidade
    * Nome: JudoPlus
    * CNPJ: 62055474
    * Endereço: Rua Deputado Benoni Portela, Número 880,  Bairro Gurupi, Teresina, Piauí
    * Telefone 1: "as25145"
    * Telefone 2: "bbc1afds".
4. Verificar a mensagem de alerta sobre os campos inválidos.

#### 7.3.3 Cenário 03

1. Assegure que a tela atual seja a principal
2. Selecione a opção de cadastrar entidade
3. Insira os dados do Entidade
    * Nome: " "
    * CNPJ: " "
    * Endereço: " "
    * Telefone 1: " "
    * Telefone 2: " "
4. Verificar a mensagem de alerta sobre os campos obrigatórios.


<!--------------------------------------------------->
<!--------------------------------------------------->
<!--------------------------------------------------->


## 8. E8 - Atualizar Entidade

### 8.1 Tabela de Cenários

| Cenário 01| Fluxo Principal | |
| - | - | - |
| Cenário 02 | Fluxo Principal | Fluxo Alternativo 3a |
| Cenário 03 | Fluxo Principal | Fluxo Alternativo 6a |
| Cenário 04 | Fluxo Principal | Fluxo Alternativo 6b |
 
### 8.2 Tabela de Decisão

| Condição | Cenário 01 |  Cenário 02 |  Cenário 03 |  Cenário 04 |
| :- | :- | :- | :- | :- |
| Nome       | N.A.   | Válido | N.A      | Vazio | 
| Telefone 1 | Válido | Válido | Inválido | Vazio |
| Pós-condições| Atualizado | Atualizado | Erro: Dados inválidos, solicita o preenchimento | Erro: Dados obrigatórios não foram fornecidos, solicita o preenchimento |

### 8.3 Roteiro de Teste
Dado que a seguinte entidade foi registrada:
<ul>
   <li>Nome: JudoPlus</li>
   <li>CNPJ: 62.055.474/0001-98</li>
   <li>Endereço: Rua Deputado Benoni Portela, Número 880,  Bairro Gurupi, Teresina, Piauí</li>
   <li>Telefone 1: (86) 64675-4661</li>
   <li>Telefone 2: (11) 25145-9460.</li>
</ul>

#### 8.3.1 Cenário 01

1. Assegure que a tela atual seja a principal
2. Selecione a opção de atualizar entidade
3. Forneça o número de registro FPIJ: "1"
4. Forneça os novos dados do entidade:
   * Telefone 1: (86) 76759-1488
5. Seleciona o botão de atualizar dados
6. Verificar a mensagem de confirmação da atualização


#### 8.3.2 Cenário 02

1. Assegure que a tela atual seja a principal
2. Selecione a opção de atualizar entidade
3. Selecione a opção de procurar entidade
4. Forneça os dados conhecidos do entidade:
   * Nome: "JudoPlus"
5. Selecione o entidade na lista
6. Forneça os novos dados do entidade:
   * Telefone 1: (86) 76759-1488
7. Seleciona o botão de atualizar dados
8. Verificar a mensagem de confirmação da atualização 

#### 8.3.3 Cenário 03

1. Assegure que a tela atual seja a principal
2. Selecione a opção de atualizar entidade
3. Forneça o número de registro FPIJ: "1"
4. Forneça os novos dados do entidade:
   * Telefone 1: "as25145"
5. Seleciona o botão de atualizar dados
6. Verificar a mensagem de alerta sobre os campos inválidos.

#### 8.3.4 Cenário 04

1. Assegure que a tela atual seja a principal
2. Selecione a opção de atualizar entidade
3. Forneça o número de registro FPIJ: "1"
4. Forneça os novos dados do entidade:
   * Nome: " " 
   * Telefone 1: " "
5. Seleciona o botão de atualizar dados
6. Verificar a mensagem de alerta sobre os campos obrigatórios não preenchidos.


<!--------------------------------------------------->
<!--------------------------------------------------->
<!--------------------------------------------------->


## 9. E9 - Buscar Entidade

### 9.1 Tabela de Cenários

| Cenário 01| Fluxo Principal | |
| :- | :- | :- |
| Cenário 02 | Fluxo Principal | Fluxo Alternativo 4a |

### 9.2 Tabela de Decisão

| Condição | Cenário 01 |  Cenário 02 | 
| :- | :- | :- |
| Nome | Válido | Inválido |
| Pós-condições| Entidade(s) encontrada(s) | Nenhuma entidade encontrado |

### 9.3 Roteiro de Teste
Dado que a seguinte entidade foi registrada:
<ul>
   <li>Nome: JudoPlus</li>
   <li>CNPJ: 62.055.474/0001-98</li>
   <li>Endereço: Rua Deputado Benoni Portela, Número 880,  Bairro Gurupi, Teresina, Piauí</li>
   <li>Telefone 1: (86) 64675-4661</li>
   <li>Telefone 2: (11) 25145-9460.</li>
</ul>

#### 9.3.1 Cenário 01

1. Assegure que a tela atual seja a principal
2. Selecione a opção de buscar entidade
3. Forneça os dados conhecidos do entidade:
   * Nome: "JudoPlus"
4. Verificar a lista de entidades encontrados


#### 9.3.2 Cenário 02

1. Assegure que a tela atual seja a principal
2. Selecione a opção de buscar entidade
3. Forneça os dados de um entidade não presente no sistema:
   * Nome: "Cobra Kai"
4. Verificar a mensagem de entidade não encontrado