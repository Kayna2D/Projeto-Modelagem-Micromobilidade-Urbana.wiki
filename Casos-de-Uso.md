<img width="1423" height="922" alt="ucs drawio" src="https://github.com/user-attachments/assets/a47b7caf-8d3b-4815-8a89-467b388a1950" />

**Descrição dos casos de usos**

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC01 - Visualizar veículos</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>Consultar no mapa os veículos disponíveis próximos </td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Usuário</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td>1. Usuário acessa a tela de mapa no aplicativo.<br />
2. Sistema solicita dados de localização e veículos disponíveis ao GPS.<br />
3. Sistema exibe os veículos disponíveis no mapa com ícone, tipo e nível de bateria.<br />
4. Usuário visualiza os veículos e pode selecionar um para ver detalhes.</td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC02 - Reservar veículo</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>Reservar um veículo disponível por até 5 minutos ou desbloqueá-lo imediatamente via QR Code.</td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Usuário</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td>1. Usuário seleciona um veículo disponível no mapa.<br />
2. Sistema executa autenticação do usuário.<br />
3. Usuário confirma a reserva.<br />
4. Sistema altera o estado do veículo para Reservado e inicia contagem de 5 minutos. [FS002]<br />
5. Usuário se desloca até o veículo e realiza o desbloqueio.<br />
6. Sistema altera o estado do veículo para Em Uso e inicia registro de posição GPS a cada minuto.</td>
</tr>
<tr>
<td><strong>Fluxo Secundário [FS001]</strong></td>
<td>Desbloqueio imediato via QR Code<br />
1. Usuário escaneia o QR Code fixado no veículo.<br />
2. Sistema executa autenticação do usuário.<br />
3. Sistema desbloqueia o veículo imediatamente e altera estado para Em Uso.</td>
</tr>
<tr>
<td><strong>Fluxo Secundário [FS002]</strong></td>
<td>Tempo de reserva expirado<br />
1. Usuário não comparece ao veículo em 5 minutos.<br />
2. Sistema cancela a reserva e retorna o veículo ao estado Disponível.</td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC03 - Encerrar viagem</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>Finalizar a viagem, com validação da área de estacionamento e processamento do pagamento.</td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Usuário</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td>1. Usuário solicita encerramento da viagem no aplicativo.<br />
2. Sistema verifica via GPS se o veículo está em área de estacionamento permitida.<br />
3. Sistema calcula o valor total da corrida (taxa fixa + tempo * tarifa, aplicando desconto do pacote e/ou acadêmico).<br />
4. Sistema processa o pagamento via gateway integrado. [UC06]<br />
5. Sistema altera o estado do veículo para Disponível.<br />
6. Sistema verifica se a devolução foi em estação de alta demanda, em caso positivo, concede créditos ao usuário.</td>
</tr>
<tr>
<td><strong>Fluxo Secundário [FS001]</strong></td>
<td>Área não permitida<br />
1. Usuário escaneia o QR Code fixado no veículo.<br />
2. Sistema executa autenticação do usuário.<br />
3. Sistema desbloqueia o veículo imediatamente e altera estado para Em Uso.</td>
</tr>
<tr>
<td><strong>Fluxo Secundário [FS002]</strong></td>
<td>Tempo de reserva expirado<br />
1. GPS indica que o veículo está fora de zona permitida.<br />
2. Sistema notifica o usuário e impede o encerramento.<br />
3. Usuário move o veículo para área permitida e tenta novamente.</td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC04 - Autenticar usuário</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>Validar a identidade do usuário antes de operações que exigem conta ativa. Aplica desconto acadêmico quando comprovado vínculo.</td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Usuário</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td>1. Sistema verifica se há sessão ativa do usuário.<br />
2. Se não houver, solicita credenciais (e-mail e senha).<br />
3. Sistema valida as credenciais e carrega o perfil do usuário, incluindo pacote contratado.</td>
</tr>
<tr>
<td><strong>Fluxo Secundário [FS001]</strong></td>
<td>Comprovação de vínculo acadêmico<br />
1. Sistema identifica que o usuário não possui vínculo acadêmico confirmado.<br />
2. Usuário submete documento comprobatório<br />
3. Sistema valida e registra o desconto de 20% no valor por minuto para o perfil.</td>
</tr>
<tr>
<td><strong>Fluxo Secundário [FS002]</strong></td>
<td>Contrato de pacote<br />
1. Usuário seleciona "Contratar pacote"<br />
2. Escolhe categoria (bronze, prata ou ouro)<br />
3. Se optar pelo pacote ouro, seleciona o tipo de desconto desejado.<br />
4. Sistema valida e registra o desconto correspondente ao pacote no valor das reservas.</td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC05 - Gerar mapa de veículos</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>Fornecer dados de localização dos veículos e exibi-los no mapa para usuários e administradores.</td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Usuário</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td>1. Sistema solicita ao GPS as coordenadas dos veículos ativos.<br />
2. GPS retorna posições atualizadas.<br />
3. Sistema compõe a camada de mapa com veículos, zonas e estações.<br />
4. Mapa é disponibilizado para o UC que o incluiu (UC01, UC10, etc.).
</td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC06 - Processar pagamento</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>Cobrar o valor da corrida via cartão de crédito ou carteira digital.</td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Pagamento</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td>1. Sistema envia ao gateway o valor calculado e o método de pagamento do usuário.<br />
2. Gateway processa a transação e retorna confirmação. [FS001]<br />
3. Sistema registra o pagamento e emite comprovante ao usuário.</td>
</tr>
<td><strong>Fluxo Secundário [FS001]</strong></td>
<td>Pagamento recusado<br />
1. Gateway retorna falha na transação.<br />
2. Sistema notifica o usuário e solicita outro método de pagamento.<br />
3. Veículo permanece bloqueado até confirmação do pagamento.</td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC07 - Gerar relatório</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>Gerar relatórios de utilização por região, faturamento diário e alertas de veículos parados há mais de 24 horas.</td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Administrador</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td>1. Administrador seleciona o tipo de relatório e o período desejado.<br />
2. Sistema consolida os dados de viagens, faturamento e estados de veículos.<br />
3. Sistema exibe o relatório na tela com opção de exportação.</td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC08 - Gerenciar veículo</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>Cadastrar novos veículos, definir modelo (bicicleta ou patinete), alterar estados manualmente e visualizar histórico de viagens.</td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Administrador</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td>1. Administrador acessa o módulo de frota e seleciona "Novo veículo".<br />
2. Preenche modelo, município de operação e dados do firmware.<br />
3. Sistema valida e registra o veículo com estado inicial Disponível.</td>
</tr>
<tr>
<td><strong>Fluxo Secundário [FS001]</strong></td>
<td>Alteração de estado manual<br />
1. Administrador seleciona um veículo no mapa.<br />
2. Altera manualmente o estado<br />
3. Sistema registra a alteração e notifica a equipe de rua se necessário (estado de manutenção).</td>
</tr>
<td><strong>Fluxo Secundário [FS002]</strong></td>
<td>Visualização do histórico de viagens<br />
1. Administrador seleciona um veículo no mapa.<br />
2. Seleciona "Histórico de viagens".<br />
3. Sistema exibe todas as viagens realizadas pelo veículo.</td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC09 - Gerenciar zona de estacionamento</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>Definir áreas permitidas, proibidas e zonas de alta demanda no mapa.</td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Administrador</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td>1. Administrador acessa o módulo de zonas no painel.<br />
2. Seleciona ou desenha uma área no mapa.<br />
3. Define o tipo: permitida, proibida, alta demanda ou zona com limite de velocidade.<br />
4. Sistema persiste as configurações e as disponibiliza para validação de estacionamento e para o firmware dos veículos.</td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC10 - Monitorar frota</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>Acompanhar em tempo real a posição, estado e nível de bateria de toda a frota.</td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Administrador</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td>1. Administrador acessa o painel operacional.<br />
2. Sistema exibe mapa com todos os veículos e seus estados (Disponível, Reservado, Em Uso, Manutenção, Bateria Crítica, Recolhido). [UC05]<br />
3. Administrador aplica filtros por estado, região ou modelo.<br />
3. Sistema destaca veículos com bateria abaixo de 10% ou parados há mais de 24h.</td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC11 - Enviar regulamentações</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>Enviar ao sistema as regras de operação: áreas proibidas e limites de velocidade a serem aplicados.</td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Regulamentador municipal</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td>1. Regulamentador acessa o portal de integração do sistema.<br />
2. Submete novas regulamentações (zonas proibidas, limites de velocidade por área).<br />
3. Sistema valida e incorpora as regras ao mapa administrativo.<br />
4. Configurações ficam disponíveis para o firmware dos veículos e para a validação de estacionamento.</td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC12 - Receber pedido de retirada</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>Receber notificações de ordens de serviço para recolher veículos com bateria crítica ou defeito.</td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Equipe de Rua</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td>1. Sistema emite ordem de serviço automaticamente.<br />
2. Equipe de rua recebe a notificação com localização e motivo.<br />
3. Equipe confirma o recebimento e se dirige ao veículo.</td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC13 - Devolver veículo falho</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>Registrar no sistema o recolhimento e devolução do veículo após manutenção ou recarga.</td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Equipe de Rua</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td>1. Equipe retira o veículo do local e registra o recolhimento no app operacional.<br />
2. Sistema altera o estado para Recolhido.<br />
3. Após manutenção ou recarga, equipe registra a devolução.<br />
4. Sistema altera o estado para Disponível e atualiza a posição no mapa</td>
</tr>
</tbody>
</table>

<table>
<colgroup>
<col style="width: 50%" />
<col style="width: 50%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><strong>Campo</strong></th>
<th style="text-align: center;"><strong>Descrição</strong></th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Identificação</strong></td>
<td>UC14 - Aplicar limite de velocidade</td>
</tr>
<tr>
<td><strong>Descrição breve</strong></td>
<td>Receber do sistema as configurações de zonas e aplicar eletronicamente os limites de velocidade nas áreas definidas.</td>
</tr>
<tr>
<td><strong>Ator</strong></td>
<td>Firmware do veículo</td>
</tr>
<tr>
<td><strong>Fluxo principal</strong></td>
<td>1. Sistema detecta, via GPS, que o veículo em uso entrou em uma zona silenciosa ou parque.<br />
2. Sistema envia sinal ao firmware com o limite de velocidade aplicável.<br />
3. Firmware limita eletronicamente a velocidade máxima do veículo.<br />
4. Ao sair da zona, sistema envia sinal de restauração e firmware retorna ao modo normal.</td>
</tr>
</tbody>
</table>