# Lista de verificação de controles e conformidade: Botium Toys

Pergunta de cada seção: *a Botium Toys tem este controle (ou segue esta boa prática) hoje?* Cada resposta se baseia no relatório de avaliação de risco.

## Avaliação de controles

| Controle | Sim | Não | Explicação |
|---|:---:|:---:|---|
| Mínimo privilégio (*Least privilege*) | ☐ | ☑ | Todos os funcionários acessam os dados dos clientes. É preciso limitar os privilégios para reduzir o risco de violação. |
| Planos de recuperação de desastres | ☐ | ☑ | Não há plano de recuperação. É preciso implementar um para garantir a continuidade dos negócios. |
| Políticas de senha | ☐ | ☑ | Existe uma política, mas os requisitos são mínimos e abaixo do padrão atual, o que facilita o acesso de um atacante. |
| Separação de funções (*Separation of duties*) | ☐ | ☑ | Não foi implementada. Reduz o risco de fraude e de acesso a dados críticos. |
| Firewall | ☑ | ☐ | O firewall existente bloqueia o tráfego com base em regras de segurança definidas adequadamente. |
| Sistema de detecção de intrusão (IDS) | ☐ | ☑ | A TI não instalou um IDS. Ele ajudaria a identificar possíveis intrusões. |
| Backups | ☐ | ☑ | A empresa não tem backups de dados críticos. São necessários para a continuidade dos negócios em caso de violação. |
| Software antivírus | ☑ | ☐ | O antivírus está instalado e é monitorado regularmente pela TI. |
| Monitoramento, manutenção e intervenção manuais para sistemas legados | ☐ | ☑ | Os sistemas legados são monitorados, mas não há cronograma regular e os procedimentos de intervenção não são claros. |
| Criptografia | ☐ | ☑ | Não é usada. Implementá-la daria mais confidencialidade às informações sensíveis, como cartões de crédito. |
| Sistema de gerenciamento de senhas | ☐ | ☑ | Não há sistema centralizado. Implementá-lo reduziria os chamados de redefinição de senha e melhoraria a produtividade. |
| Fechaduras (escritórios, vitrine, depósito) | ☑ | ☐ | O local físico tem fechaduras suficientes. |
| Vigilância por circuito fechado de TV (CCTV) | ☑ | ☐ | O CCTV está instalado, atualizado e funcionando no local físico. |
| Detecção/prevenção de incêndio (alarme, sprinklers etc.) | ☑ | ☐ | O local físico tem sistema de detecção e prevenção de incêndio em funcionamento. |

## Avaliação de conformidade

### PCI DSS

| Boa prática | Sim | Não | Explicação |
|---|:---:|:---:|---|
| Somente usuários autorizados têm acesso às informações de cartão de crédito dos clientes | ☐ | ☑ | Hoje todos os funcionários têm acesso aos dados internos, inclusive aos dados de cartão. |
| As informações de cartão de crédito são aceitas, processadas, transmitidas e armazenadas internamente em um ambiente seguro | ☐ | ☑ | Os dados de cartão não são criptografados e todos os funcionários têm acesso a eles. |
| Implementar procedimentos de criptografia para proteger melhor os pontos de contato e os dados das transações com cartão | ☐ | ☑ | A empresa não usa criptografia para garantir a confidencialidade das informações financeiras dos clientes. |
| Adotar políticas seguras de gerenciamento de senhas | ☐ | ☑ | A política de senhas é mínima e não há sistema de gerenciamento de senhas. |

### GDPR

| Boa prática | Sim | Não | Explicação |
|---|:---:|:---:|---|
| Os dados dos clientes da UE são mantidos privados e protegidos | ☐ | ☑ | Sem criptografia e com acesso aberto a todos os funcionários, os dados não estão adequadamente protegidos. |
| Existe um plano para notificar os clientes da UE em até 72 horas se os dados forem comprometidos ou houver uma violação | ☑ | ☐ | Há um plano para notificar os clientes da UE em até 72 horas após uma violação. |
| Garantir que os dados sejam classificados e inventariados adequadamente | ☐ | ☑ | Os ativos estão listados (inventariados), mas ainda não foram classificados. |
| Aplicar políticas, procedimentos e processos de privacidade para documentar e manter os dados corretamente | ☑ | ☐ | As políticas, procedimentos e processos de privacidade foram desenvolvidos e são aplicados entre a equipe de TI e os demais funcionários, conforme necessário. |

### SOC (tipos 1 e 2)

| Boa prática | Sim | Não | Explicação |
|---|:---:|:---:|---|
| Existem políticas de acesso de usuários | ☐ | ☑ | Mínimo privilégio e separação de funções não estão implementados, e todos os funcionários acessam os dados internos. |
| Dados sensíveis (PII/SPII) são confidenciais e privados | ☐ | ☑ | Não há criptografia para garantir a confidencialidade de PII/SPII. |
| A integridade dos dados garante que eles sejam consistentes, completos, precisos e validados | ☑ | ☐ | A TI integrou controles para garantir a integridade dos dados. |
| Os dados estão disponíveis para as pessoas autorizadas a acessá-los | ☑ | ☐ | Os dados estão disponíveis, mas para todos os funcionários. A autorização precisa ser limitada a quem precisa deles para o trabalho. |

## Recomendações

*(Espaço para você escrever. Opcional: diga à gerente de TI quais controles implementar primeiro para reduzir os riscos e melhorar a postura de segurança.)*

