# Quadrito

O Quadrito é um projeto de portfólio que percorre o ciclo de dados: da captura de eventos em uma aplicação de rotina à validação, transformação e disponibilização de dados para análise.

## Aplicação mínima

O escopo do app mínimo é registrar sessões de foco associadas a uma tarefa e, opcionalmente, a uma tag. O cronômetro pode ser pausado, retomado, finalizado ou cancelado.

A aplicação também pode apresentar o histórico e gráficos derivados das sessões e exportar os eventos para processamento pela pipeline.

**Status:** o desenvolvimento da aplicação está pausado. O foco atual do projeto é especificar e desenvolver a pipeline localmente. A pausa não significa que todos os itens deste escopo estejam implementados; o estado do app deve ser conferido no código do repositório.

## Contrato de dados

O contrato de dados do Quadrito está documentado em [`docs/contrato-de-dados.md`](docs/contrato-de-dados.md).

O contrato v3 em elaboração descreve eventos de:

- criação, edição e arquivamento de tarefas;
- criação, edição e arquivamento de tags;
- início, pausa, retomada, finalização, cancelamento e correção de sessões.

Os eventos compartilham um envelope com `evento_id`, `tipo`, `timestamp_utc`, `fuso` e `versao_esquema`. IDs de entidades e eventos são UUIDs gerados pelo app. Os horários são registrados em UTC; o fuso IANA fornece o contexto local.

A duração das sessões é derivada da reconstrução dos eventos. Os eventos brutos são preservados; correções são registradas como novos eventos, sem alterar o histórico original. A ingestão deve ser idempotente, e registros inválidos devem ser encaminhados à quarentena, não descartados silenciosamente.

O contrato é uma **especificação em revisão**. Não se deve presumir que todas as regras já estejam implementadas no app ou na pipeline.

## Teste básico da validação

O container instala as dependências e executa os testes Pytest. Atualmente, os testes verificam a validação dos eventos do exemplo e a rejeição de um tipo desconhecido.

```bash
docker build -t quadrito-pipeline .
docker run --rm quadrito-pipeline
```

## Desafios técnicos encontrados
- A arquitetura escolhida inicialmente, React + Vite, se provou equivocada, pois a aplicação será utilizada principalmente na versão mobile. Futuramente, a aplicação será redesenhada para atender essa necessidade: provavelmente utilizando React Expo.
- A pipeline de dados acabou se tornando um produto secundário da aplicação. Ela não é necessária para a aplicação funcionar, mas é uma feature interessante.

## Foco atual: pipeline de dados

O próximo ciclo de desenvolvimento será local e orientado por testes:

1. consolidar o contrato e criar arquivos JSON de exemplo;
2. validar o envelope, os tipos de evento, UUIDs, timestamps e fusos;
3. validar referências e transições de tarefas, tags e sessões;
4. preservar os dados brutos e implementar deduplicação por
   `evento_id`;
5. encaminhar registros inválidos à quarentena com o motivo da falha;
6. reconstruir sessões e derivar durações, incluindo pausas e divisão
   por dia local;
7. testar reprocessamento e eventos recebidos fora de ordem.

## Tecnologias

Tecnologias previstas para as próximas etapas:

- Python e `pytest` para a pipeline e os testes;
- Docker para facilitar a execução local, depois que o fluxo básico estiver definido e testado;
- ferramentas de orquestração, processamento distribuído, armazenamento analítico e nuvem poderão ser avaliadas posteriormente.

A stack final da pipeline ainda será definida. Ferramentas como Airflow, PySpark, Delta Lake e serviços AWS não são requisitos para a primeira versão local.

## Como executar

As instruções de execução serão adicionadas após conferirmos os arquivos atuais do repositório e definirmos a primeira etapa executável da pipeline.
