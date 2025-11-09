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



## Diagrama de Sequência:



## Diagrama de Estados:



## Diagrama de Atividades:



## Diagrama de Componentes:

