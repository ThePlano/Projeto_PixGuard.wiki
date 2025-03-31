### HU01: Como cliente correntista, quero acessar e cadastrar um gesto personalizável

#### Cenário Principal
- **Dado**: que o cliente está logado como correntista e possui um dispositivo móvel com câmera  
- **Quando**: ao clicar na sessão de gestos personalizáveis  
- **Então**: o cliente será levado para a sessão de gestos personalizáveis  
- **E**: ao clicar em "Cadastrar", a câmera do usuário abrirá, haverá um tempo para gravar seu gesto (repetido duas vezes), e este será gravado no sistema   

#### Exceções

1. **Sem Dispositivo com Câmera**  
   - **Dado**: que o cliente está logado como correntista e sem um dispositivo móvel com câmera  
   - **Quando**: ao clicar na sessão de gestos personalizáveis  
   - **Então**: o cliente será levado para a sessão de gestos personalizáveis com uma mensagem na tela informando que a sessão não está disponível   

2. **Gestos Diferentes**  
   - **Dado**: que o cliente está logado como correntista e possui um dispositivo móvel com câmera  
   - **Quando**: ao estar dentro da sessão de gestos personalizáveis, após clicar em "Cadastrar", e a câmera do usuário gravar dois gestos diferentes  
   - **Então**: o sistema retornará uma mensagem informando que os gestos são diferentes e voltará para o ambiente de gravação  

3. **Ambiente com Pouca Luz**  
   - **Dado**: que o cliente está logado como correntista e possui um dispositivo móvel com câmera  
   - **Quando**: ao estar dentro da sessão de gestos personalizáveis, após clicar em "Cadastrar", e a câmera identificar um ambiente com pouca luz  
   - **Então**: o sistema retornará uma mensagem informando sobre a baixa iluminação e voltará para o ambiente de gravação  

4. **Rosto Fora de Enquadramento**  
   - **Dado**: que o cliente está logado como correntista e possui um dispositivo móvel com câmera  
   - **Quando**: ao estar dentro da sessão de gestos personalizáveis, após clicar em "Cadastrar", e a câmera gravar sem detectar o rosto ou sem estar dentro do círculo indicado  
   - **Então**: o sistema retornará uma mensagem orientando a reenquadrar o rosto e voltará para o ambiente de gravação  

### HU02: Como cliente correntista, quero cadastrar uma localização segura

#### Cenário Principal
- **Dado**: que o cliente está logado como correntista e com um dispositivo com GPS  
- **Quando**: ao estar dentro da sessão de gestos personalizáveis, depois de ter criado um gesto personalizável, aceitado adicionar uma localização e colocado uma localização válida no mapa, a partir de um ponto e um raio em quilômetros definidos ao clicar  
- **Então**: o usuário será informado que a localização foi salva com sucesso  

#### Exceções

1. **Dispositivo sem GPS**:
   - **Dado**: que o cliente está logado como correntista e com um dispositivo sem GPS ou com o GPS desligado  
   - **Quando**: ao estar dentro da sessão de gestos personalizáveis, depois de ter criado um gesto personalizável e aceitado adicionar uma localização  
   - **Então**: o sistema retornará uma mensagem informando que a localização segura não está disponível, solicitando que o cliente verifique o GPS no dispositivo  

2. **Negação de Cadastro de Localização**:
   - **Dado**: que o cliente está logado como correntista e com um dispositivo sem GPS ou com o GPS desligado  
   - **Quando**: ao estar dentro da sessão de gestos personalizáveis, depois de ter criado um gesto personalizável e não aceitado adicionar uma localização  
   - **Então**: o usuário retornará para a sessão anterior, finalizando o processo de cadastro de uma localização  

---

### HU03: Como uma instituição financeira, quero aceitar uma transação Pix

#### Cenário Principal
- **Dado**: que o cliente está logado como correntista e cadastrado no PixGuard, com gesto cadastrado e localização considerada segura no momento da transação, ou localização não cadastrada e senha correta digitada  
- **Quando**: o cliente clicar em confirmar a transação, o sistema PixGuard será acionado, o gesto será enviado pelo cliente e a senha será digitada  
- **Então**: o sistema deve realizar a transação normalmente  

#### Exceções

1. **Localização Não Segura ou Gesto Não Seguro**:
   - **Dado**: que o cliente está logado como correntista e cadastrado no PixGuard, com gesto cadastrado e localização não considerada segura no momento da transação, ou gesto inseguro, e senha correta ou incorreta digitada  
   - **Quando**: o cliente clicar em confirmar a transação, o sistema PixGuard será acionado, o gesto será enviado pelo cliente e a senha será digitada  
   - **Então**: o sistema não deve realizar a transação e será exibida uma mensagem de indisponibilidade  

2. **Sistema PixGuard Não Cadastrado com Senha Válida**:
   - **Dado**: que o cliente está logado como correntista e não cadastrado no PixGuard, mas com senha correta digitada  
   - **Quando**: o cliente clicar em confirmar a transação, o sistema PixGuard não será acionado e a senha será digitada pelo cliente  
   - **Então**: o sistema deve realizar a transação e será exibida uma mensagem de confirmação da transação  

3. **Sistema PixGuard Não Cadastrado com Senha Não Válida**:
   - **Dado**: que o cliente está logado como correntista e não cadastrado no PixGuard, com senha incorreta digitada  
   - **Quando**: o cliente clicar em confirmar a transação, o sistema PixGuard não será acionado e a senha será digitada pelo cliente  
   - **Então**: o sistema não deve realizar a transação e será exibida uma mensagem de erro  

---
| **ID**  | **História**                                                        | **Prioridade** |
|---------|----------------------------------------------------------------------|----------------|
| HU01    | Como cliente correntista, quero acessar e cadastrar um gesto personalizável | Alta           |
| HU02    | Como cliente correntista, quero cadastrar uma localização segura     | Média          |
| HU03    | Como instituição financeira, quero aceitar uma transação Pix         | Alta           |

