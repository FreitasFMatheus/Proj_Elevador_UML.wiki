# Projeto 2 Central de Elevadores
## Membros:
  - Henrique Hodel Babler         Ra: 22.125.084-8
  - Matheus Ferreira de Freitas   Ra: 22.125.085-5
  - Gustavo Bertoluzzi Cardoso    Ra: 22.123.016-2
  - Isabella Vieira Silva Rosseto Ra: 22.222.036-0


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

| Identificação | UC 01 |
|---|---|
| **Função** | Autenticar o usuário na Sala de Comando e carregar seu perfil/permissões para acesso ao sistema. |
| **Atores** | Usuário Master, Operador, Recepcionista, Técnico de Manutenção |
| **Pré-condição** | 1) Sistema disponível.<br>2) Usuário cadastrado com login e senha válidos. |
| **Fluxo Principal** | 1) Usuário informa login e senha na Sala de Comando.<br>2) O sistema localiza o usuário pelo login.<br>3) O sistema compara a senha informada com o hash armazenado.<br>4) Se coincidir, o sistema identifica o perfil do usuário.<br>5) O sistema atualiza a data e hora do último login.<br>6) O sistema registra log de sucesso.<br>7) O sistema concede acesso e exibe o dashboard. |
| **Fluxo Secundário** | **A. Credenciais inválidas**: registrar log de falha e negar acesso.<br><br>**B. Usuário inexistente**: registrar log de falha e negar acesso. |



#### 2. UC 02 Gerenciar Usuários e Perfis
Criação, edição, desativação de contas e definição de níveis de acesso.
Atores: Usuário Master
##### Detalhamento:

| Identificação | UC 02 |
|---|---|
| **Função** | Criar, editar e desativar contas de usuários, bem como definir ou alterar seus perfis de acesso. |
| **Atores** | Usuário Master |
| **Pré-condição** | 1) Usuário Master autenticado.<br>2) Módulo de gestão acessível. |
| **Fluxo Principal** | 1) Usuário Master abre “Gestão de Usuários e Perfis”.<br>2) O sistema verifica permissão (MASTER).<br>3) Usuário Master seleciona a operação (Criar/Editar/Desativar).<br>4) O sistema executa a operação escolhida e registra log de sucesso.<br>5) O sistema apresenta confirmação da ação. |
| **Fluxo Secundário** | **A. Criar**: informar dados e perfil → persistir cadastro → log de sucesso.<br><br>**B. Editar**: selecionar usuário e alterações → atualizar cadastro → log de sucesso.<br><br>**C. Desativar**: selecionar usuário → marcar inativo/bloquear acesso → log de sucesso.<br><br>**D. Acesso negado**: falha de permissão → log de falha e mensagem “Operação não autorizada”.<br><br>**E. Usuário não encontrado** (para Editar/Desativar): informar erro, log de falha e retornar à listagem. |



#### 3. UC 03 Ver Último Login
Consulta da data/hora do último acesso de cada usuário para controle e segurança.
Atores: Usuário Master, Operador
##### Detalhamento:

| Identificação | UC 03 |
|---|---|
| **Função** | Consultar a data/hora do último acesso de usuários para controle e segurança. |
| **Atores** | Usuário Master, Operador |
| **Pré-condição** | 1) Ator autenticado.<br>2) Permissão de consulta (MASTER ou OPERADOR). |
| **Fluxo Principal** | 1) Abrir a tela “Último Login”.<br>2) Validar permissão do ator.<br>3) Consultar lista de usuários com campo *ultimoLogin*.<br>4) Exibir lista (nome, login, último login).<br>5) Registrar log da consulta (sucesso). |
| **Fluxo Secundário** | **A. Detalhar um usuário**: selecionar usuário → obter e exibir detalhes do *ultimoLogin*.<br><br>**B. Filtrar/ordenar**: aplicar filtros (nome/login/período) → reapresentar lista.<br><br>**C. Acesso negado**: falha na permissão → registrar log de falha e exibir “Acesso negado”. |



#### 4. UC 04 Registrar/Consultar Logs
Registro automático de ações e consulta/filtragem para auditoria.
Atores: Usuário Master, Operador
##### Detalhamento:

| Identificação | UC 04 |
|---|---|
| **Função** | Registrar automaticamente ações do sistema e permitir consulta/filtragem dos logs para auditoria. |
| **Atores** | Usuário Master, Operador |
| **Pré-condição** | 1) Ator autenticado.<br>2) Permissão de auditoria (MASTER ou OPERADOR). |
| **Fluxo Principal** | 1) Abrir “Logs / Auditoria”.<br>2) Validar permissão.<br>3) Receber filtros (período, usuário, ação, sucesso) e consultar logs.<br>4) Exibir lista (paginada).<br>5) Registrar log da consulta (sucesso). |
| **Fluxo Secundário** | **A. Ver detalhes**: selecionar item → exibir data/hora, usuário, ação, alvo, sucesso.<br><br>**B. Refinar filtros**: alterar filtros → atualizar lista.<br><br>**C. Acesso negado**: falha na permissão → registrar log de falha e exibir “Acesso negado”. |




#### 5. UC 05 Configurar Elevadores da Unidade
Definir quantidade de elevadores por hotel/unidade e parâmetros básicos (ex.: habilitar/desabilitar).
Atores: Usuário Master, Operador
##### Detalhamento:

| Identificação | UC 05 |
|---|---|
| **Função** | Definir a quantidade de elevadores por unidade e ajustar parâmetros básicos (habilitar/desabilitar/remover). |
| **Atores** | Usuário Master, Operador |
| **Pré-condição** | 1) Ator autenticado.<br>2) Permissão para configuração (MASTER ou OPERADOR).<br>3) Unidade/hotel cadastrada. |
| **Fluxo Principal** | 1) Abrir “Configurar Elevadores da Unidade”.<br>2) Validar permissão.<br>3) Listar elevadores e parâmetros atuais.<br>4) Selecionar operação (adicionar/habilitar/desabilitar/remover).<br>5) Executar operação escolhida.<br>6) Registrar log (sucesso).<br>7) Exibir confirmação. |
| **Fluxo Secundário** | **A. Adicionar**: confirmar → criar registro e associar à unidade → log “adicionar_elevador”.<br><br>**B. Habilitar/Desabilitar**: escolher elevador e status → atualizar → log “alterar_status_elevador”.<br><br>**C. Remover**: selecionar elevador → desassociar/remover → log “remover_elevador”.<br><br>**D. Acesso negado**: falha na permissão → log de falha e mensagem “Operação não autorizada”.<br><br>**E. Inconsistências**: item não encontrado/oper. inválida → informar erro, log de falha e retornar à listagem. |




#### 6. UC 06 Configurar Zonas de Andares
Criar/editar faixas de andares e alocar quais elevadores atendem cada zona.
Atores: Usuário Master, Operador
##### Detalhamento:

| Identificação | UC 06 |
|---|---|
| **Função** | Criar/editar faixas (zonas) de andares e definir quais elevadores atendem cada zona. |
| **Atores** | Usuário Master, Operador |
| **Pré-condição** | 1) Ator autenticado.<br>2) Permissão para configuração (MASTER ou OPERADOR).<br>3) Unidade, andares e elevadores cadastrados. |
| **Fluxo Principal** | 1) Abrir “Configurar Zonas de Andares”.<br>2) Validar permissão.<br>3) Listar zonas existentes, andares e elevadores disponíveis.<br>4) Selecionar operação (criar/editar/remover).<br>5) Executar operação escolhida.<br>6) Registrar log (sucesso).<br>7) Exibir confirmação. |
| **Fluxo Secundário** | **A. Criar**: informar nome/parametrização → incluir andares → associar elevadores → log “criar_zona”.<br><br>**B. Editar**: selecionar zona → incluir/remover andares → reatribuir elevadores → log “editar_zona”.<br><br>**C. Remover**: selecionar zona → desassociar andares/elevadores → excluir → log “remover_zona”.<br><br>**D. Acesso negado**: falha na permissão → log de falha e mensagem “Operação não autorizada”.<br><br>**E. Inconsistências**: zona/andar/elevador não encontrado ou inválido → informar erro, log de falha e retornar à listagem. |




#### 7. UC 07 Configurar Andares VIP
Definir quais andares são VIP e as políticas de acesso.
Atores: Usuário Master
##### Detalhamento:

| Identificação | UC 07 |
|---|---|
| **Função** | Definir quais andares são VIP e ajustar as políticas de acesso associadas (perfis/condições). |
| **Atores** | Usuário Master |
| **Pré-condição** | 1) Usuário Master autenticado.<br>2) Unidade e andares cadastrados. |
| **Fluxo Principal** | 1) Abrir “Configurar Andares VIP”.<br>2) Validar permissão (MASTER).<br>3) Listar andares e marcar os já VIP.<br>4) Selecionar operação (marcar VIP / desmarcar VIP / ajustar políticas).<br>5) Aplicar alteração.<br>6) Registrar log (sucesso).<br>7) Exibir confirmação. |
| **Fluxo Secundário** | **A. Marcar VIP**: escolher andar + política → `ehVIP=true` → log sucesso.<br><br>**B. Desmarcar VIP**: escolher andar → `ehVIP=false` → log sucesso.<br><br>**C. Ajustar políticas**: selecionar andar VIP → atualizar regras → log sucesso.<br><br>**D. Acesso negado**: falha de permissão → log falha + “Operação não autorizada”.<br><br>**E. Inconsistências**: andar inexistente → erro + log falha + retornar à listagem. |




#### 8. UC 08 Cadastrar Hóspede VIP (Check-in)
Vincular o hóspede à biometria (face) e permissões para andares VIP.
Atores: Recepcionista
##### Detalhamento:

| Identificação | UC 08 |
|---|---|
| **Função** | Cadastrar um hóspede como VIP, vinculando sua biometria facial às permissões de acesso a andares VIP. |
| **Atores** | Recepcionista |
| **Pré-condição** | 1) Recepcionista autenticado.<br>2) Andares VIP definidos.<br>3) Câmera e serviço de reconhecimento facial disponíveis. |
| **Fluxo Principal** | 1) Abrir “Cadastrar Hóspede VIP”.<br>2) Listar andares VIP disponíveis.<br>3) Informar dados do hóspede e selecionar andares autorizados.<br>4) Solicitar captura facial.<br>5) Câmera captura face → *faceToken*.<br>6) Associar *faceToken* aos andares selecionados (persistir).<br>7) Registrar log (sucesso).<br>8) Exibir confirmação do cadastro. |
| **Fluxo Secundário** | **A. Falha na captura**: erro/sem rosto → informar e permitir nova tentativa (log falha).<br><br>**B. Teste rápido** (opcional): validar *faceToken* com um andar → se falhar, permitir nova captura/seleção (log falha).<br><br>**C. Hóspede já VIP**: detectar cadastro → oferecer atualizar permissões (log).<br><br>**D. Sem andares VIP**: informar e encerrar (log).<br><br>**E. Serviço indisponível**: câmera/reconhecimento/BD fora → informar e log falha.<br><br>**F. Cancelamento**: atendente cancela → descartar alterações e log cancelamento. |




#### 9. UC 09 Chamar Elevador com Seleção de Andar (Hall)
Solicitação de viagem informando diretamente o destino no hall.
Atores: Passageiro
##### Detalhamento:

| Identificação | UC 09 |
|---|---|
| **Função** | Permitir ao passageiro, no hall, selecionar diretamente o destino e receber um elevador adequado para a viagem. |
| **Atores** | Passageiro |
| **Pré-condição** | 1) Painel do hall operacional.<br>2) Unidade/elevadores cadastrados e ao menos um disponível. |
| **Fluxo Principal** | 1) Passageiro seleciona o **destino** no painel do hall.<br>2) Sistema identifica o **andar de origem** e cria a **chamada** (origem→destino).<br>3) Consultar candidatos e estado dos elevadores.<br>4) Aplicar política de despacho e **selecionar elevador**.<br>5) **Sinalizar** no Indicador Externo e **comandar** o elevador ao hall (se necessário).<br>6) Ao chegar/estar no hall, **abrir portas**; passageiro **embarca**.<br>7) **Fechar portas** e **moverPara(destino)**; Display Interno atualiza (andar atual/próximos).<br>8) No destino, **abrir portas** e registrar **log (sucesso)**. |
| **Fluxo Secundário** | **A. Elevador já no hall**: passo 5 vira apenas **abrir portas** → seguir embarque.<br><br>**B. Nenhum elevador disponível**: informar indisponibilidade + log falha; tentar novamente.<br><br>**C. Falha no despacho/telemetria**: erro ao obter candidatos/acionar → log falha e nova tentativa.<br><br>**D. Cancelamento**: usuário cancela antes do embarque → descartar chamada e log cancelamento.<br><br>**E. Eventos de segurança**: **Sobrecarga** → UC 12; **Incêndio** → UC 13; **Emergência geral** → UC 14. |




#### 10. UC 10 Validar Acesso VIP no Elevador
Validação facial para autorizar (ou negar) acesso a andares restritos.
Atores: Passageiro, Sistemas Externos (Reconhecimento facial)
##### Detalhamento:

| Identificação | UC 10 |
|---|---|
| **Função** | Validar a biometria facial do passageiro para autorizar ou negar o acesso a andares VIP a partir do painel da cabine. |
| **Atores** | Passageiro, Sistemas Externos (Reconhecimento Facial) |
| **Pré-condição** | 1) Painel da cabine e câmera operacionais.<br>2) Serviço de reconhecimento facial disponível.<br>3) Passageiro previamente cadastrado como VIP com *faceToken* vinculado.<br>4) Andar de destino marcado como VIP. |
| **Fluxo Principal** | 1) Passageiro seleciona o destino VIP no painel da cabine.<br>2) Sistema solicita captura facial.<br>3) Câmera captura a face e retorna *faceToken*.<br>4) Sistema envia *faceToken* + destino ao serviço de reconhecimento facial.<br>5) Serviço responde Autorizado.<br>6) Sistema comanda o elevador a mover-se ao destino e atualiza o Display Interno.<br>7) Ao chegar, elevador abre portas e sistema registra log de sucesso. |
| **Fluxo Secundário** | **A. Acesso negado**: resposta Negado → log de falha e mensagem “Acesso negado (andar restrito)”.<br><br>**B. Falha de captura**: erro/sem rosto → informar e permitir nova tentativa.<br><br>**C. Serviço indisponível/timeout**: erro na validação → log de falha, informar indisponibilidade e permitir tentar novamente ou escolher andar não VIP.<br><br>**D. Destino não é VIP**: não aciona reconhecimento, segue fluxo padrão (UC 09).<br><br>**E. Cancelamento**: usuário cancela antes do movimento → descartar operação e registrar log de cancelamento. |




#### 11. UC 11 Exibir Telemetria e Indicadores
Mostrar no elevador o andar atual e próximos; no hall, direção e posição.
Atores: Operador, Passageiro
##### Detalhamento:

| Identificação | UC 11 |
|---|---|
| **Função** | Exibir em tempo real o andar atual e próximas paradas no Display Interno da cabine, e posição/direção no Indicador Externo do hall; disponibilizar painel de telemetria para o Operador. |
| **Atores** | Operador, Passageiro |
| **Pré-condição** | 1) Sistema e elevadores em operação.<br>2) Sensores/telemetria ativos.<br>3) Operador autenticado para consultar painel. |
| **Fluxo Principal** | 1) Operador abre o painel “Telemetria”.<br>2) Sistema valida permissão (OPERADOR).<br>3) Sistema obtém do elevador o andarAtual, estado e listaDeParadas (quando houver).<br>4) Sistema exibe telemetria ao Operador.<br>5) Em paralelo, o elevador atualiza continuamente: 5.1) Display Interno com mostrarAndarAtual e mostrarProximos; 5.2) Indicador Externo com mostrarAndar (direção inferida).<br>6) Sistema registra log da consulta/atualização. |
| **Fluxo Secundário** | **A. Sem permissão**: falha na validação → log de falha e “Acesso negado”.<br><br>**B. Telemetria indisponível**: leitura falha → indicar indisponibilidade, tentar novamente e registrar log.<br><br>**C. Sem próximas paradas**: lista vazia → Display Interno mostra apenas andarAtual (PARADO).<br><br>**D. Múltiplos elevadores**: Operador seleciona outro → repetir leitura e exibição. |




#### 12. UC 12 Tratar Excesso de Carga
Ao detectar sobrecarga, emitir alerta e impedir movimento até normalizar.
Atores: Passageiro, Sistemas Externos (Sensores do elevador)
##### Detalhamento:

| Identificação | UC 12 |
|---|---|
| **Função** | Detectar sobrecarga na cabine, impedir movimento, manter ou abrir portas e só permitir a viagem quando o peso voltar ao limite. |
| **Atores** | Passageiro, Sistemas Externos (Sensores do elevador) |
| **Pré-condição** | 1) Elevador operacional e sensores de carga ativos.<br>2) Passageiros embarcando e/ou portas prestes a fechar. |
| **Fluxo Principal** | 1) Passageiro inicia viagem (seleção de destino/fechamento de portas).<br>2) Sistema consulta sensor de carga.<br>3) Se sobrecarga, abrir/manter portas abertas.<br>4) Bloquear movimento do elevador.<br>5) Display interno mostra andar atual/aviso de sobrecarga.<br>6) Monitorar continuamente o peso.<br>7) Ao normalizar, registrar log de normalização.<br>8) Fechar portas e permitir retomada via fluxo padrão (UC 09/UC 10). |
| **Fluxo Secundário** | **A. Leituras instáveis**: alternância entre sobrecarga e normal → manter bloqueio até estabilizar; log técnico.<br><br>**B. Falha do sensor**: leitura indisponível → sinalizar, registrar log de falha e impedir movimento por segurança; acionar manutenção.<br><br>**C. Cancelamento**: usuário cancela antes de normalizar → descartar chamada e log de cancelamento.<br><br>**D. Intercorrências de segurança**: Incêndio → UC 13; Emergência geral → UC 14.<br><br>**E. Tempo excedido**: porta aberta por muito tempo → aviso sonoro/visual, manter bloqueio ou permitir cancelar; registrar log. |




#### 13. UC 13 Atender Incêndio
Em alarme de incêndio, deslocar todos os elevadores ao térreo e manter portas abertas.
Atores: Sistemas Externos (Alarme de incêndio)
##### Detalhamento:

| Identificação | UC 13 |
|---|---|
| **Função** | Ao receber alarme de incêndio, comandar todos os elevadores ao térreo (andar 0), abrir portas e mantê-los imobilizados/abertos até liberação. |
| **Atores** | Sistemas Externos (Alarme de incêndio) |
| **Pré-condição** | 1) Sistema em operação.<br>2) Sinal de alarme recebido da central/sensores. |
| **Fluxo Principal** | 1) Sistema recebe evento de incêndio.<br>2) Registra log e bloqueia novas chamadas/viagens.<br>3) Obtém lista de elevadores da unidade.<br>4) Para cada elevador: moverPara(0) → abrirPortas() → manter imobilizado/aberto.<br>5) Atualiza indicadores/displays.<br>6) Registra log de atendimento (sucesso). |
| **Fluxo Secundário** | **A. Já no térreo**: pular movimento, abrirPortas() e manter imobilizado.<br><br>**B. Falha ao mover/abrir**: registrar log de falha, tentar novamente/acionar modo seguro (parar onde está e abrir se possível).<br><br>**C. Conflitos**: sobrecarga/condições locais não impedem recolhimento (prioridade do incêndio).<br><br>**D. Perda de energia/telemetria**: registrar falha e acionar contingência da unidade.<br><br>**E. Falso alarme/cancelamento**: registrar cancelamento e iniciar retorno à operação conforme política. |




#### 14. UC 14 Atender Emergência Geral
Em outras emergências, parar no andar mais próximo, desembarcar e imobilizar o elevador.
Atores: Sistemas Externos (Sensores do elevador), Operador
##### Detalhamento:

| Identificação | UC 14 |
|---|---|
| **Função** | Em emergências gerais (não-incêndio), parar no andar mais próximo seguro, abrir portas para desembarque e imobilizar o elevador até liberação. |
| **Atores** | Sistemas Externos (Sensores do elevador), Operador |
| **Pré-condição** | 1) Sistema em operação.<br>2) Evento de emergência geral sinalizado por sensor/central. |
| **Fluxo Principal** | 1) Sistema recebe evento de emergência geral.<br>2) Notifica Operador e registra log.<br>3) Calcula andar mais próximo seguro.<br>4) Se em movimento, moverPara(andarMaisProximo); caso contrário, manter posição.<br>5) abrirPortas() para desembarque.<br>6) Imobilizar elevador (FORA_DE_SERVICO); bloquear novas viagens.<br>7) Atualizar indicadores e registrar log de atendimento. |
| **Fluxo Secundário** | **A. Orientação do Operador**: confirmar recebimento e orientar evacuação; manter portas abertas até esvaziar cabine.<br><br>**B. Obstáculo/porta não abre**: registrar falha, tentar novamente/acionar procedimento seguro (manual/assistência).<br><br>**C. Falha de posicionamento**: se não nivelar, parar com segurança e sinalizar; registrar log técnico.<br><br>**D. Conflitos**: se incêndio também detectado → priorizar UC 13; se sobrecarga ativa → manter portas abertas até normalizar (UC 12).<br><br>**E. Liberação pós-emergência**: após autorização, retirar/retornar de serviço conforme política (pode envolver UC 15).<br><br>**F. Falso alarme/erro de sensor**: registrar cancelamento e liberar gradualmente. |




#### 15. UC 15 Colocar/Retirar Elevador de Serviço
Retirar um elevador para manutenção e recolocá-lo em operação quando apto.
Atores: Técnico de Manutenção, Operador
##### Detalhamento:

| Identificação | UC 15 |
|---|---|
| **Função** | Colocar um elevador fora de serviço para manutenção (imobilizado, portas abertas no térreo) e retirá-lo de serviço quando apto, retornando à operação. |
| **Atores** | Técnico de Manutenção, Operador |
| **Pré-condição** | 1) Ator autenticado com permissão (OPERADOR/TÉCNICO).<br>2) Elevador cadastrado e com telemetria disponível. |
| **Fluxo Principal** | 1) Abrir “Manutenção (Colocar/Retirar de Serviço)”.<br>2) Validar permissão.<br>3) Selecionar elevador e operação (Colocar fora de serviço / Retirar de serviço).<br>4) Executar operação escolhida.<br>5) Registrar log (sucesso) e exibir confirmação. |
| **Fluxo Secundário** | **A. Colocar FORA DE SERVIÇO**: moverPara(0) se necessário → abrirPortas() → marcar estado FORA_DE_SERVICO → log “colocar_fora_de_servico”.<br><br>**B. Retirar DE SERVIÇO**: marcar estado PARADO/EM_OPERAÇÃO → fecharPortas() (se apropriado) → liberar para despacho → log “retirar_de_servico”.<br><br>**C. Acesso negado**: falha na permissão → log de falha e mensagem “Operação não autorizada”.<br><br>**D. Conflitos de segurança**: incêndio (UC 13) bloqueia comando; emergência geral (UC 14) mantém imobilização até liberação.<br><br>**E. Falha operacional**: não mover/porta não abre → log de falha, tentar novamente/acionar procedimento seguro.<br><br>**F. Cancelamento**: antes da confirmação, descartar alterações e registrar log de cancelamento. |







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

