# Projeto 2 Central de Elevadores

## Descrição:
Este projeto consiste em modelar, em UML, um sistema centralizado de controle de elevadores para uma rede de hotéis. A solução deverá representar, de forma clara e consistente, como a Sala de Comando configura e supervisiona os elevadores de cada unidade (zonas de andares, número de carros, políticas de despacho), como ocorre a autenticação com perfis e auditoria de ações, o acesso VIP com reconhecimento facial, a chamada por botoeira com seleção de andar, a interação com sensores e displays, e os procedimentos de emergência (incêndio e outras). O objetivo é traduzir esses requisitos em artefatos UML: Casos de Uso, Classes, Sequência, Estados, Atividades e Componentes, detalhando fluxos principais e alternativos, regras de negócio e integrações entre módulos e dispositivos.



## Casos de Uso:


### Diagramas:

#### Admin e Segurança
##### Diagrama:
<img width="498" height="553" alt="image" src="https://github.com/user-attachments/assets/0ae4c203-0eae-483c-aed6-d384e5414a4b" />

##### Atores:
1. Usuário Master  
2. Operador da Sala de Comando  
3. Recepcionista (Check-in)  
4. Técnico de Manutenção

##### Casos de Uso:
1. UC01 Autenticar Usuário  
2. UC02 Gerenciar Usuários e Perfis  
3. UC03 Ver Último Login  
4. UC04 Registrar/Consultar Logs

---

#### Configurações Operacionais
##### Diagrama:
<img width="546" height="316" alt="image" src="https://github.com/user-attachments/assets/35251fe8-31e9-424f-87f1-449d68de038f" />

##### Atores:
1. Usuário Master  
2. Operador da Sala de Comando

##### Casos de Uso:
1. UC05 Configurar Elevadores da Unidade  
2. UC06 Configurar Zonas de Andares  
3. UC07 Configurar Andares VIP

---

#### Fluxos de Passageiros
##### Diagrama:
<img width="543" height="460" alt="image" src="https://github.com/user-attachments/assets/37a51efd-10fe-43ef-a362-3578e3a7ddfb" />

##### Atores:
1. Recepcionista (Check-in)  
2. Passageiro  
3. Operador da Sala de Comando  
4. Sistemas Externos

##### Casos de Uso:
1. UC08 Cadastrar Hóspede VIP (Check-in)  
2. UC09 Chamar Elevador com Seleção de Andar (Hall)  
3. UC10 Validar Acesso VIP no Elevador  
4. UC11 Exibir Telemetria e Indicadores

---

#### Segurança e Eventos
##### Diagrama:
<img width="494" height="331" alt="image" src="https://github.com/user-attachments/assets/fb1aef46-4434-4cd1-bbd4-bca784152bf9" />

##### Atores:
1. Passageiro  
2. Operador da Sala de Comando  
3. Sistemas Externos

##### Casos de Uso:
1. UC12 Tratar Excesso de Carga  
2. UC13 Atender Incêndio  
3. UC14 Atender Emergência Geral

---

#### Manutenção
##### Diagrama:
<img width="454" height="230" alt="image" src="https://github.com/user-attachments/assets/066446f0-6b99-473e-a3d2-b62dcdbced2e" />

##### Atores:
1. Técnico de Manutenção  
2. Operador da Sala de Comando

##### Casos de Uso:
1. UC15 Colocar/Retirar Elevador de Serviço



---

### Lista de Casos de Uso:

#### 1. UC 01 Autenticar Usuário:
Permite que um usuário acesse a Sala de Comando com seu perfil e permissões.
Atores: Usuário Master, Operador, Recepcionista, Técnico de Manutenção
##### Detalhamento:



#### 2. UC 02 Gerenciar Usuários e Perfis
Criação, edição, desativação de contas e definição de níveis de acesso.
Atores: Usuário Master
##### Detalhamento:



#### 3. UC 03 Ver Último Login
Consulta da data/hora do último acesso de cada usuário para controle e segurança.
Atores: Usuário Master, Operador
##### Detalhamento:



#### 4. UC 04 Registrar/Consultar Logs
Registro automático de ações e consulta/filtragem para auditoria.
Atores: Usuário Master, Operador
##### Detalhamento:



#### 5. UC 05 Configurar Elevadores da Unidade
Definir quantidade de elevadores por hotel/unidade e parâmetros básicos (ex.: habilitar/desabilitar).
Atores: Usuário Master, Operador
##### Detalhamento:



#### 6. UC 06 Configurar Zonas de Andares
Criar/editar faixas de andares e alocar quais elevadores atendem cada zona.
Atores: Usuário Master, Operador
##### Detalhamento:



#### 7. UC 07 Configurar Andares VIP
Definir quais andares são VIP e as políticas de acesso.
Atores: Usuário Master
##### Detalhamento:



#### 8. UC 08 Cadastrar Hóspede VIP (Check-in)
Vincular o hóspede à biometria (face) e permissões para andares VIP.
Atores: Recepcionista
##### Detalhamento:



#### 9. UC 09 Chamar Elevador com Seleção de Andar (Hall)
Solicitação de viagem informando diretamente o destino no hall.
Atores: Passageiro
##### Detalhamento:



#### 10. UC 10 Validar Acesso VIP no Elevador
Validação facial para autorizar (ou negar) acesso a andares restritos.
Atores: Passageiro, Sistemas Externos (Reconhecimento facial)
##### Detalhamento:



#### 11. UC 11 Exibir Telemetria e Indicadores
Mostrar no elevador o andar atual e próximos; no hall, direção e posição.
Atores: Operador, Passageiro
##### Detalhamento:



#### 12. UC 12 Tratar Excesso de Carga
Ao detectar sobrecarga, emitir alerta e impedir movimento até normalizar.
Atores: Passageiro, Sistemas Externos (Sensores do elevador)
##### Detalhamento:



#### 13. UC 13 Atender Incêndio
Em alarme de incêndio, deslocar todos os elevadores ao térreo e manter portas abertas.
Atores: Sistemas Externos (Alarme de incêndio)
##### Detalhamento:



#### 14. UC 14 Atender Emergência Geral
Em outras emergências, parar no andar mais próximo, desembarcar e imobilizar o elevador.
Atores: Sistemas Externos (Sensores do elevador), Operador
##### Detalhamento:



#### 15. UC 15 Colocar/Retirar Elevador de Serviço
Retirar um elevador para manutenção e recolocá-lo em operação quando apto.
Atores: Técnico de Manutenção, Operador
##### Detalhamento:






## Diagrama de Classes:
*interprete as duas metades abaixo como parte da mesma imagem*

### Metade 1:
<img width="1288" height="715" alt="image" src="https://github.com/user-attachments/assets/aa5f8ccd-933f-4396-b846-012ed89adeb4" />
### Metade 2:
<img width="595" height="713" alt="image" src="https://github.com/user-attachments/assets/aa012fd6-6231-4a11-8aaf-3cbd1f0fc3f4" />


## Diagrama de Sequência:

### 1. UC 01 Autenticar Usuário:
Permite que um usuário acesse a Sala de Comando com seu perfil e permissões.
Atores: Usuário Master, Operador, Recepcionista, Técnico de Manutenção

<img width="983" height="657" alt="image" src="https://github.com/user-attachments/assets/b13dd2c4-81ff-4561-ad79-48a76a94f81e" />



### 2. UC 02 Gerenciar Usuários e Perfis
Criação, edição, desativação de contas e definição de níveis de acesso.
Atores: Usuário Master

<img width="920" height="883" alt="image" src="https://github.com/user-attachments/assets/5d8f8f0e-f90c-43e5-809b-8352d1a0bca8" />



### 3. UC 03 Ver Último Login
Consulta da data/hora do último acesso de cada usuário para controle e segurança.
Atores: Usuário Master, Operador

<img width="821" height="523" alt="image" src="https://github.com/user-attachments/assets/caef3a1b-457b-4b4c-a7e5-1ed9ac903502" />



### 4. UC 04 Registrar/Consultar Logs
Registro automático de ações e consulta/filtragem para auditoria.
Atores: Usuário Master, Operador

<img width="1186" height="611" alt="image" src="https://github.com/user-attachments/assets/7fe3f757-c16d-4cdf-b01f-3924c3f55dfb" />


### 5. UC 05 Configurar Elevadores da Unidade
Definir quantidade de elevadores por hotel/unidade e parâmetros básicos (ex.: habilitar/desabilitar).
Atores: Usuário Master, Operador

<img width="1176" height="883" alt="image" src="https://github.com/user-attachments/assets/5b181177-e2ca-4da8-b8dd-ff9061d12815" />



### 6. UC 06 Configurar Zonas de Andares
Criar/editar faixas de andares e alocar quais elevadores atendem cada zona.
Atores: Usuário Master, Operador

<img width="1433" height="1256" alt="image" src="https://github.com/user-attachments/assets/912beb76-a102-4bff-9446-6e526e25f2fa" />



### 7. UC 07 Configurar Andares VIP
Definir quais andares são VIP e as políticas de acesso.
Atores: Usuário Master


<img width="1088" height="910" alt="image" src="https://github.com/user-attachments/assets/a679eb58-92bc-4f86-9d71-4887f33d3d82" />


### 8. UC 08 Cadastrar Hóspede VIP (Check-in)
Vincular o hóspede à biometria (face) e permissões para andares VIP.
Atores: Recepcionista

<img width="1206" height="639" alt="image" src="https://github.com/user-attachments/assets/0e9e1a66-98d7-4784-aa96-e382e8dc4e76" />



### 9. UC 09 Chamar Elevador com Seleção de Andar (Hall)
Solicitação de viagem informando diretamente o destino no hall.
Atores: Passageiro

<img width="1700" height="705" alt="image" src="https://github.com/user-attachments/assets/6e4e1a54-d9ed-4b2b-b2ee-d34f39619485" />



### 10. UC 10 Validar Acesso VIP no Elevador
Validação facial para autorizar (ou negar) acesso a andares restritos.
Atores: Passageiro, Sistemas Externos (Reconhecimento facial)

<img width="1374" height="637" alt="image" src="https://github.com/user-attachments/assets/6f8dc4a2-c772-46b0-b504-4cd419ad4a25" />



### 11. UC 11 Exibir Telemetria e Indicadores
Mostrar no elevador o andar atual e próximos; no hall, direção e posição.
Atores: Operador, Passageiro

<img width="1261" height="559" alt="image" src="https://github.com/user-attachments/assets/1356ba08-e553-4950-b894-10ef127a679c" />



### 12. UC 12 Tratar Excesso de Carga
Ao detectar sobrecarga, emitir alerta e impedir movimento até normalizar.
Atores: Passageiro, Sistemas Externos (Sensores do elevador)

<img width="915" height="769" alt="image" src="https://github.com/user-attachments/assets/7a6e9033-bf46-47bf-9783-1c71adb92a15" />



### 13. UC 13 Atender Incêndio
Em alarme de incêndio, deslocar todos os elevadores ao térreo e manter portas abertas.
Atores: Sistemas Externos (Alarme de incêndio)

<img width="1088" height="523" alt="image" src="https://github.com/user-attachments/assets/e3c33dbd-a811-4737-b034-cf5238a042f5" />



### 14. UC 14 Atender Emergência Geral
Em outras emergências, parar no andar mais próximo, desembarcar e imobilizar o elevador.
Atores: Sistemas Externos (Sensores do elevador), Operador

<img width="1372" height="686" alt="image" src="https://github.com/user-attachments/assets/48a1ca95-23e6-4db0-b1a0-0bd591ec2385" />



### 15. UC 15 Colocar/Retirar Elevador de Serviço
Retirar um elevador para manutenção e recolocá-lo em operação quando apto.
Atores: Técnico de Manutenção, Operador

<img width="1229" height="725" alt="image" src="https://github.com/user-attachments/assets/14b3d4f9-99b8-4901-81bc-257bcc3f3f02" />


## Diagrama de Estados:
*nota: abrir imagem em uma nova guia para melhorar a visibilidade*
<img width="1566" height="897" alt="image" src="https://github.com/user-attachments/assets/eb54c299-8b31-4c66-86eb-4fc8b6ace6df" />


## Diagrama de Atividades:
### 1. UC 01 Autenticar Usuário:
*nota: abrir imagem em uma nova guia para melhorar a visibilidade*
<img width="2048" height="695" alt="image" src="https://github.com/user-attachments/assets/02ee140d-0231-4103-8f0e-a1b5fd107ec3" />





### 2. UC 02 Gerenciar Usuários e Perfis
*nota: abrir imagem em uma nova guia para melhorar a visibilidade*
<img width="2531" height="786" alt="image" src="https://github.com/user-attachments/assets/394fb951-c6e6-4563-a692-de9a8d3ae824" />





### 3. UC 03 Ver Último Login
*nota: abrir imagem em uma nova guia para melhorar a visibilidade*
<img width="1392" height="671" alt="image" src="https://github.com/user-attachments/assets/cec62d61-6553-4c7e-a474-9a609674b8ba" />





### 4. UC 04 Registrar/Consultar Logs
*nota: abrir imagem em uma nova guia para melhorar a visibilidade*
<img width="1469" height="725" alt="image" src="https://github.com/user-attachments/assets/6c470b10-06ca-4434-b2d4-58f5407a94ee" />





### 5. UC 05 Configurar Elevadores da Unidade
*nota: abrir imagem em uma nova guia para melhorar a visibilidade*
<img width="2609" height="782" alt="image" src="https://github.com/user-attachments/assets/91311c1f-0763-4cde-b800-a9dbde7f59c7" />





### 6. UC 06 Configurar Zonas de Andares
*nota: abrir imagem em uma nova guia para melhorar a visibilidade*
<img width="2431" height="1304" alt="image" src="https://github.com/user-attachments/assets/1ce58919-bb11-4e0a-9556-3d696c16d2be" />





### 7. UC 07 Configurar Andares VIP
*nota: abrir imagem em uma nova guia para melhorar a visibilidade*
<img width="2616" height="915" alt="image" src="https://github.com/user-attachments/assets/2e2c8833-281c-4c9e-9f23-3d6c827d6fbe" />





### 8. UC 08 Cadastrar Hóspede VIP (Check-in)
*nota: abrir imagem em uma nova guia para melhorar a visibilidade*
<img width="1815" height="986" alt="image" src="https://github.com/user-attachments/assets/e294d174-60e3-449e-b45d-b6dfafd05dda" />





### 9. UC 09 Chamar Elevador com Seleção de Andar (Hall)
*nota: abrir imagem em uma nova guia para melhorar a visibilidade*
<img width="2061" height="1262" alt="image" src="https://github.com/user-attachments/assets/6ece78ea-7291-4fba-8a61-81b357790515" />





### 10. UC 10 Validar Acesso VIP no Elevador
*nota: abrir imagem em uma nova guia para melhorar a visibilidade*
<img width="2008" height="809" alt="image" src="https://github.com/user-attachments/assets/cea7b02d-2bb4-4ea3-9d22-8c200f4a4abb" />





### 11. UC 11 Exibir Telemetria e Indicadores
*nota: abrir imagem em uma nova guia para melhorar a visibilidade*
<img width="2019" height="729" alt="image" src="https://github.com/user-attachments/assets/0f59cba6-22e4-49c6-800e-ae701835b582" />





### 12. UC 12 Tratar Excesso de Carga
*nota: abrir imagem em uma nova guia para melhorar a visibilidade*
<img width="1990" height="843" alt="image" src="https://github.com/user-attachments/assets/83bc91ba-9417-4ac8-91f6-24b38c6ca957" />





### 13. UC 13 Atender Incêndio
*nota: abrir imagem em uma nova guia para melhorar a visibilidade*
<img width="2240" height="675" alt="image" src="https://github.com/user-attachments/assets/81656168-e763-4197-9450-c29525b47f8e" />





### 14. UC 14 Atender Emergência Geral
*nota: abrir imagem em uma nova guia para melhorar a visibilidade*
<img width="1616" height="827" alt="image" src="https://github.com/user-attachments/assets/e5ddc2d3-6ae1-4d1f-ae07-9960552fdf3b" />





### 15. UC 15 Colocar/Retirar Elevador de Serviço
*nota: abrir imagem em uma nova guia para melhorar a visibilidade*
<img width="2686" height="815" alt="image" src="https://github.com/user-attachments/assets/ad5219ff-138d-40b4-ad94-8a1f3dab1149" />




## Diagrama de Componentes:
*nota: abrir imagem em uma nova guia para melhorar a visibilidade*
<img width="3041" height="361" alt="image" src="https://github.com/user-attachments/assets/14f8593e-19a5-4480-87d2-ab741ba28f57" />

