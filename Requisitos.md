# Requisitos Funcionais:
| Código do Requisito | Nome do Requisito | Descrição do Requisito |
|---------------------|-------------------|------------------------|
| RF01                | Recebimento de Dados das Câmeras | O sistema deve ser capaz de receber de forma contínua dados provenientes das câmeras de monitoramento distribuídas pela cidade, por meio do Apache Kafka. |
| RF02                | Detecção de Infrações | O serviço de Infrações deve ser capaz de detectar automaticamente acidentes de trânsito com base nas informações recebidas do Kafka. |
| RF03                | Detecção de Acidentes | O serviço de Acidentes deve ser capaz de detectar automaticamente acidentes de trânsito com base nas informações recebidas do Kafka. |
| RF04                | Login de usuários | O sistema deve possibilitar login e criação de contas para os usuários. |
| RF05                | Verificação multas (Usuário) | Pagina onde os usuários podem buscar e verificar suas multas |
| RF06                | Usuarios com papéis diferentes | O sistema deve possibilitar que diferentes papeis sejam atribuidos aos usuarios. Os papeis devem ser o de Policial, Bombeiro e Administrador. |
| RF07                | Gráficos com os  registros | O sistema deve apresentar gráficos com relevância para cada tipo de usuário. |
| RF08                | Gerenciar usuários | O administrador do sistema deve ser capaz de gerenciar os usuários já criados podendo editar seu papel e excluir sua conta.  |
| RF09                | Emitir multas | O sistema deve registar as multas que acontencem em decorrência das infrações. |
| RF10                | Controle dos semáforos | O sistema deve controlar os semáforos da cidade para controlar o transito das vias com mais movimento para as com menos fluxo.  |
| RF11                | Visualizar multas |  Os usuários devem poder pesquisar e visualizar as multas que foram geradas pelo sistema.   |
| RF12                | Sistema de calculo de poluição | Sistema que calcula a poluição gerada pelos veículos que passam pela via |
| RF13                | Multa por paradas sobre a faixa |  O sistema deve gerar multas ao detectar um veículo parado sobre uma faixa de pedestre.   |
| RF14                | Controle da direção errática |  O sistema deve detectar motoristas com dirigindo de forma errática e acionar as autoridades competentes.  |

# Requisitos não Funcionais:

| Código do Requisito | Nome do Requisito | Descrição do Requisito |
|---------------------|-------------------|------------------------|
| RNF01               | Escalabilidade | O sistema deve ser escalável para lidar com um grande volume de dados provenientes das câmeras de monitoramento. |
| RNF02               | Desempenho | O sistema deve operar em tempo real, garantindo detecção e resposta imediata a eventos de trânsito. |
| RNF03               | Segurança | Deve garantir a autenticação adequada e autorização de acesso aos sistemas envolvidos. |
| RNF04               | Facilidade de Manutenção | Deve ser de fácil manutenção e atualização, permitindo a incorporação de novas funcionalidades e correções de erros de maneira eficiente. |
