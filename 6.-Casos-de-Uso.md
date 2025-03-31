# Diagrama de Casos de Uso
![](https://raw.githubusercontent.com/ThePlano/Projeto_PixGuard/refs/heads/main/Casos_de_uso.png)




# Especificação dos Casos de Uso

## UC-01 Inserir Gesto

| Identificação                                      | UC-01 Inserir Gesto                                                                                                               |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Descrição** <br>                                  | Inserir gesto personalizável                                                                                             |
| **Ator** <br>                                       | Correntista                                                                                                              |
| **Pré-condição** <br>                               | Estar logado na conta                                                                                                     |
| **Pós-condição** <br>                               | Gesto personalizado pelo correntista enviado para o banco                                                                |
| **Fluxo Principal** <br>                            | 1. O Correntista acessa a seção de cadastramento de gestos<br>2. O Pixguard irá requisitar a gravação de um gesto<br>3. A câmera do Correntista irá abrir para gravar o gesto<br>4. O Correntista grava o gesto<br>5. O PixGuard recebe o gesto e valida<br>6. O Correntista recebe a mensagem de gesto válido |
| **Fluxo Alternativo** <br>                          | 5a1.1. O Correntista recebe a mensagem "gesto inválido"<br>5a1.2. Retorno para o fluxo principal no passo 2                          |


## UC-02 Registrar Gesto

| Identificação                                      | UC-02 Registrar Gesto                                                                                                               |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Descrição** <br>                                  | Registrar gesto feito pelo correntista                                                                                             |
| **Ator** <br>                                       | Banco                                                                                                              |
| **Pré-condição** <br>                               | Ter o gesto enviado pelo correntista                                                                                                     |
| **Pós-condição** <br>                               | Gesto registrado no banco de dados                                                                |
| **Fluxo Principal** <br>                            | 1. O Banco recebe os dados de localização<br>2. O Banco persiste os dados no banco de dados<br>3. O Banco retorna uma mensagem "dados registrados" |
| **Fluxo Alternativo** <br>                          | Não tem                          |


## UC-03 Inserir Localização

| Identificação                                      | UC-03 Inserir Localização                                                                                                               |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Descrição** <br>                                  | Inserir localização personalizável                                                                                             |
| **Ator** <br>                                       | Correntista                                                                                                              |
| **Pré-condição** <br>                               | Estar logado na conta                                                                                                     |
| **Pós-condição** <br>                               | Localização personalizada pelo correntista enviada para o banco                                                                |
| **Fluxo Principal** <br>                            | 1. O Correntista acessa a seção de cadastramento de localização<br>2. O Pixguard irá requisitar a seleção de uma localização<br>3. O Correntista grava a localização<br>4. O Pixguard recebe a localização e valida<br>5. O Correntista recebe a mensagem de localização salva |
| **Fluxo Alternativo** <br>                          | Não tem                          |


## UC-04 Registrar Localização

| Identificação                                      | UC-04 Registrar Localização                                                                                                               |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Descrição** <br>                                  | Registrar localização definida pelo correntista                                                                                             |
| **Ator** <br>                                       | Banco                                                                                                              |
| **Pré-condição** <br>                               | Ter a localização enviada pelo correntista                                                                                                     |
| **Pós-condição** <br>                               | Localização registrada no banco de dados                                                                |
| **Fluxo Principal** <br>                            | 1. O Banco recebe os dados de localização<br>2. O Banco persiste os dados no banco de dados<br>3. O Banco retorna uma mensagem "dados registrados" |
| **Fluxo Alternativo** <br>                          | Não tem                          |


## UC-05 Realizar Gesto

| Identificação                                      | UC-05 Realizar Gesto                                                                                                               |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Descrição** <br>                                  | Realizar gesto para verificação de segurança                                                                                             |
| **Ator** <br>                                       | Correntista                                                                                                              |
| **Pré-condição** <br>                               | Estar utilizando a transação Pix                                                                                                     |
| **Pós-condição** <br>                               | Transação bloqueada                                                                |
| **Fluxo Principal** <br>                            | 1. O Correntista realiza o gesto<br>2. O sistema envia o gesto para o Banco<br>3. O Banco envia os dados salvos para o sistema<br>4. O sistema valida a compatibilidade do gesto enviado pelo Banco<br>5. O sistema simula a solicitação de senha<br>6. O sistema bloqueia a transação |
| **Fluxo Alternativo** <br>                          | 4a1.1. O gesto não é compatível com o gesto enviado pelo Banco<br>4a1.2. O sistema solicita a senha<br>4a1.3. A senha é válida<br>4a1.3.1. A senha não é válida<br>4a1.3.2. A senha é solicitada novamente<br>4a1.4. O sistema realiza a transação Pix |


## UC-06 Listar Transferência

| Identificação                                      | UC-06 Listar Transferência                                                                                                               |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Descrição** <br>                                  | Listar o resumo da transferência                                                                                             |
| **Ator** <br>                                       | Banco                                                                                                              |
| **Pré-condição** <br>                               | Estar logado                                                                                                     |
| **Pós-condição** <br>                               | Informação da transferência informada na tela                                                                |
| **Fluxo Principal** <br>                            | 1. O Correntista vai digitar os dados da transferência<br>2. O Pixguard vai receber estes dados<br>3. O Pixguard vai formatar os dados e enviar para o Correntista |
| **Fluxo Alternativo** <br>                          | Não tem                          |


## UC-07 Enviar Dados

| Identificação                                      | UC-07 Enviar Dados                                                                                                               |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| **Descrição** <br>                                  | Enviar dados para o PixGuard                                                                                             |
| **Ator** <br>                                       | Banco                                                                                                              |
| **Pré-condição** <br>                               | Ter o gesto registrado no Banco                                                                                                     |
| **Pós-condição** <br>                               | Gesto enviado para o PixGuard                                                                |
| **Fluxo Principal** <br>                            | 1. Banco recebe requisição do PixGuard<br>2. Banco procura o gesto no banco de dados<br>3. O gesto existe no banco de dados<br>4. O Banco envia o gesto para o PixGuard |
| **Fluxo Alternativo** <br>                          | 3a1.1. O gesto não existe no banco de dados<br>3a1.2. O Banco retorna mensagem de "dado não existente"                          |
