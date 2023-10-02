# Requisitos Funcionais:
| Código do Requisito | Nome do Requisito | Descrição do Requisito |
|---------------------|-------------------|------------------------|
| RF01                | Recebimento de Dados das Câmeras | O sistema deve ser capaz de receber de forma contínua dados provenientes das câmeras de monitoramento distribuídas pela cidade, por meio do Apache Kafka. |
| RF02                | Modularização em Serviços | O sistema deve ser dividido em três serviços distintos: Acidentes, Trânsito e Infração, cada um com funções e responsabilidades bem definidas. |
| RF03                | Detecção de Acidentes | O serviço de Acidentes deve ser capaz de detectar automaticamente acidentes de trânsito com base nas informações recebidas do Kafka. |
| RF04                | Registro de Detalhes de Acidentes | O serviço de Acidentes deve registrar detalhes completos dos acidentes, incluindo data, hora, local, motivo e descrição. |
| RF05                | Monitoramento do Tráfego | O serviço de Trânsito deve monitorar continuamente o fluxo de tráfego nas vias. |
| RF06                | Registro de Infrações de Trânsito | O serviço de Trânsito deve registrar infrações de trânsito, gerar multas automaticamente e atribuir multa aos dados do motorista. |
| RF07                | Recebimento de Dados de Infrações | O serviço de Infração deve receber e processar dados relacionados a infrações de trânsito provenientes do Apache Kafka. |
| RF08                | Registro de Infrações para Análise Estatística | O serviço de Infração deve registrar todas as infrações para fins de análise estatística e monitoramento. |
| RF09                | Comunicação entre Serviços | Os três serviços (Acidentes, Trânsito e Infração) devem ser capazes de se comunicar de maneira eficaz e confiável através do Apache Kafka, compartilhando informações relevantes conforme necessário. |
| RF10                | Manutenção de Registros de Ocorrências | O sistema deve manter registros detalhados de todas as ocorrências, incluindo acidentes, infrações de trânsito e multas. |
| RF11                | Geração de Relatórios Estatísticos | O sistema deve ser capaz de gerar relatórios estatísticos sobre o tráfego, acidentes e infrações para análise e melhoria contínua do trânsito. |

# Requisitos não Funcionais:

| Código do Requisito | Nome do Requisito | Descrição do Requisito |
|---------------------|-------------------|------------------------|
| RNF01               | Escalabilidade | O sistema deve ser escalável para lidar com um grande volume de dados provenientes das câmeras de monitoramento. |
| RNF02               | Desempenho | O sistema deve operar em tempo real, garantindo detecção e resposta imediata a eventos de trânsito. |
| RNF03               | Segurança | Deve garantir a autenticação adequada e autorização de acesso aos sistemas envolvidos. |
| RNF04               | Facilidade de Manutenção | Deve ser de fácil manutenção e atualização, permitindo a incorporação de novas funcionalidades e correções de erros de maneira eficiente. |
