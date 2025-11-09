# Projeto 2 Central de Elevadores

## Descrição:
Este projeto consiste em modelar, em UML, um sistema centralizado de controle de elevadores para uma rede de hotéis. A solução deverá representar, de forma clara e consistente, como a Sala de Comando configura e supervisiona os elevadores de cada unidade (zonas de andares, número de carros, políticas de despacho), como ocorre a autenticação com perfis e auditoria de ações, o acesso VIP com reconhecimento facial, a chamada por botoeira com seleção de andar, a interação com sensores e displays, e os procedimentos de emergência (incêndio e outras). O objetivo é traduzir esses requisitos em artefatos UML: Casos de Uso, Classes, Sequência, Estados, Atividades e Componentes, detalhando fluxos principais e alternativos, regras de negócio e integrações entre módulos e dispositivos.



## Casos de Uso:

### Atores:
<img width="636" height="794" alt="image" src="https://github.com/user-attachments/assets/5a0da420-b92d-4d6e-9962-162550c196b2" />

###Casos de uso:

1. Autenticar Usuário:
Permite que um usuário acesse a Sala de Comando com seu perfil e permissões.
Atores: Usuário Master, Operador, Recepcionista, Técnico de Manutenção

2. Gerenciar Usuários e Perfis
Criação, edição, desativação de contas e definição de níveis de acesso.
Atores: Usuário Master

3. Ver Último Login
Consulta da data/hora do último acesso de cada usuário para controle e segurança.
Atores: Usuário Master, Operador

4. Registrar/Consultar Logs
Registro automático de ações e consulta/filtragem para auditoria.
Atores: Usuário Master, Operador

5. Configurar Elevadores da Unidade
Definir quantidade de elevadores por hotel/unidade e parâmetros básicos (ex.: habilitar/desabilitar).
Atores: Usuário Master, Operador

6. Configurar Zonas de Andares
Criar/editar faixas de andares e alocar quais elevadores atendem cada zona.
Atores: Usuário Master, Operador

7. Configurar Andares VIP
Definir quais andares são VIP e as políticas de acesso.
Atores: Usuário Master

8. Cadastrar Hóspede VIP (Check-in)
Vincular o hóspede à biometria (face) e permissões para andares VIP.
Atores: Recepcionista

9. Chamar Elevador com Seleção de Andar (Hall)
Solicitação de viagem informando diretamente o destino no hall.
Atores: Passageiro

10. Validar Acesso VIP no Elevador
Validação facial para autorizar (ou negar) acesso a andares restritos.
Atores: Passageiro, Sistemas Externos (Reconhecimento facial)

11. Exibir Telemetria e Indicadores
Mostrar no elevador o andar atual e próximos; no hall, direção e posição.
Atores: Operador, Passageiro

12. Tratar Excesso de Carga
Ao detectar sobrecarga, emitir alerta e impedir movimento até normalizar.
Atores: Passageiro, Sistemas Externos (Sensores do elevador)

13. Atender Incêndio
Em alarme de incêndio, deslocar todos os elevadores ao térreo e manter portas abertas.
Atores: Sistemas Externos (Alarme de incêndio)

15. Atender Emergência Geral
Em outras emergências, parar no andar mais próximo, desembarcar e imobilizar o elevador.
Atores: Sistemas Externos (Sensores do elevador), Operador

16. Colocar/Retirar Elevador de Serviço
Retirar um elevador para manutenção e recolocá-lo em operação quando apto.
Atores: Técnico de Manutenção, Operador



## Diagrama de Classes:



## Diagrama de Sequência:



## Diagrama de Estados:



## Diagrama de Atividades:



## Diagrama de Componentes:

