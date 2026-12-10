# Arquitetura de Software — Semana 04

Usei como cenário um app de delivery inspirado no iFood, dando continuidade à Semana 01. O projeto cobre a confirmação do pedido, a cobrança, o preparo e o acompanhamento da entrega. Considerei uma equipe pequena, orçamento limitado e picos nos horários de refeição.

## Atributos de qualidade

| Prioridade | Atributo | Meta do projeto | Por que importa |
| --- | --- | --- | --- |
| 1 | Confiabilidade e disponibilidade | API de pedidos disponível em 99,9% do mês. No teste de perda de uma zona, recuperar a gravação em até 5 minutos e preservar os pedidos já confirmados. | Uma interrupção impede novas vendas e atrasa o acompanhamento das entregas. |
| 2 | Segurança | Usar HTTPS no tráfego externo, restringir o acesso de cada perfil aos pedidos vinculados e operar com tokens de pagamento. | A plataforma lida com dados de clientes e cobranças. |
| 3 | Eficiência de desempenho | Responder a 95% das consultas de status em até 300 ms no pico previsto. | O cliente consulta o status várias vezes durante o pedido. |
| 4 | Flexibilidade e escalabilidade | Passar de 100 para 300 requisições por segundo em um teste de carga mantendo a meta da consulta de status. | As consultas crescem nos horários de pico, e algumas funções precisam de mais capacidade que outras. |

As metas são critérios de validação da proposta. [Modelo de qualidade ISO/IEC 25010:2023](https://www.iso.org/standard/78176.html)

## Componentes

![Aplicativos, balanceador, gateway, serviços e banco de pedidos](diagramas/componentes.png)

O cliente confirma o pedido no app e a chamada passa pelo balanceador e pelo API Gateway. O Serviço de Pedidos registra a compra e solicita a cobrança ao Serviço de Pagamentos, que chama o provedor. Depois do preparo, Pedidos aciona o Serviço de Entregas. O entregador atualiza a corrida e o cliente acompanha o status pelo app.

## Implantação

![Implantação UML com duas zonas, contêineres ECS Fargate, RDS Multi-AZ e provedor de cobrança](diagramas/implantacao.png)

O Application Load Balancer recebe as chamadas HTTPS e as encaminha para as réplicas do gateway. As tarefas do ECS Fargate rodam em sub-redes privadas em duas zonas. O gateway e os serviços se encontram pelo nome interno, e cada serviço pode crescer conforme a carga. [Comunicação entre serviços no Amazon ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/service-connect.html)

O Serviço de Pedidos nas duas zonas usa o mesmo endpoint do PostgreSQL no RDS. O banco principal replica os dados de forma síncrona para a instância em espera e o RDS gerencia a troca quando necessário. Esse desenho reduz a dependência de uma única zona. Manter tarefas e banco em duas zonas aumenta o custo e a réplica síncrona pode acrescentar tempo à gravação. [RDS Multi-AZ com uma réplica em espera](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Concepts.MultiAZSingleStandby.html)

O Serviço de Pagamentos acessa o provedor externo por HTTPS pelo NAT da própria zona. Se o provedor ficar indisponível, o pedido fica com pagamento pendente e o cliente ainda pode consultar o status. O serviço concilia a cobrança pelo mesmo identificador antes de repetir a operação.

[Rubrica de revisão entre pares](docs/rubrica-peer-review.md) · [Componentes editáveis](diagramas/componentes.drawio) · [Implantação editável](diagramas/implantacao.drawio)
