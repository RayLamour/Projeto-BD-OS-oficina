# Oficina Mecânica – Modelo Conceitual (ERD) e Estrutura Lógica

## Descrição
Projeto de **modelagem conceitual** para um sistema de **controle e execução de Ordens de Serviço (OS)** em uma oficina mecânica.  
O fluxo principal: clientes levam veículos → equipe avalia → cliente autoriza → serviços/peças são executados/aplicados → OS é concluída.

## Requisitos da narrativa (implementados)
- Cada veículo é **designado a uma equipe** de mecânicos que identifica os serviços e define **data de entrega**.
- O valor de cada serviço é obtido de uma **tabela de referência de mão-de-obra**.
- O valor das **peças** também compõe a OS.
- O **cliente autoriza** a execução dos serviços.
- A **mesma equipe** avalia e executa os serviços.
- Cada **OS** possui **número**, **data de emissão**, **status**, **valor** e **data prevista de conclusão**.

## Entidades principais
- **cliente**: dados do cliente.
- **veiculo**: pertence a um cliente (1:N).
- **equipe**: grupo responsável pela OS.
- **mecanico**: pertence a uma equipe.
- **ordem_servico (OS)**: amarra veículo, equipe, datas, status e valor.
- **servico_ref**: catálogo de serviços com valor de referência.
- **os_servico**: itens de mão-de-obra da OS (N:N).
- **peca**: catálogo de peças com preço de referência.
- **os_peca**: itens de peças da OS (N:N).

## Relacionamentos (cardinalidades)
- Cliente **1:N** Veículo  
- Veículo **1:N** OS  
- Equipe **1:N** OS  
- Equipe **1:N** Mecânico  
- OS **N:N** Serviço (via **os_servico**)  
- OS **N:N** Peça (via **os_peca**)

## Status sugeridos da OS
`aberto` → `autorizado` → `em_execucao` → `concluido` (ou `cancelado`)

## Diagrama
Arquivo: `diagram.png`
