# Contrato de dados — Quadrito

**Versão do esquema:** 3
**Escopo:** MVP (tarefas, tags e sessões) e Fase 2 (hábitos)

Este documento define a estrutura, o significado e as validações dos dados gerados pelo aplicativo Quadrito.

O contrato é compartilhado entre a aplicação, a API, o banco de dados operacional e o pipeline de dados, independentemente do ambiente de execução (local ou nuvem).

As regras de negócio estão documentadas em
[regras-de-negocio.md](regras-de-negocio.md).
---

## 1. Princípios

1. **Imutabilidade**: os eventos nunca são alterados nem apagados. Correções são realizadas por meio de novos eventos.
2. **Identificadores únicos** Todo `evento_id`, `tarefa_id`, `sessao_id` e `tag_id` é um UUID gerado pelo app. A geração pelo próprio app possibilita a independência de um banco de dados específico.
3. **Tempo em UTC, com o fuso junto** O horário é guardado em UTC (ISO 8601), acompanhados pelo contexto temporal do fuso IANA do dispositivo ('America/Sao_Paulo', por exemplo)
4. **Idempotência** Um mesmo evento pode ser recebido mais de uma vez sem gerar registros duplicados, utilizando o `evento_id`.
5. **Durações derivadas.** Os eventos brutos registram ações realizadas. As durações são calculadas a partir da reconstrução das sessões.
6. **Integridade referencial** Os identificadores referenciados devem corresponder às entidades existentes. Mesmo que uma tarefa ou tag tenha sido excluída, sessões e eventos só fazem referência a IDs que existiram.
7. **Versionamento**: a versão do contrato de dados muda cada vez que o contrato é alterado. Isso permite interpretar dados históricos.
8. **Independência de infraestrutura**: a esterutura lógica e o registro dos eventos devem ser independentes da tecnologia de armazenamento e processamento, tanto em ambientes locais quanto em nuvem.

---

## 2. Transporte e exportação de dados

### 2.1 Formato da exportação

- Nome: `rotina_AAAA-MM-DD-HH-mm-ss.json` (nome e data da exportação)
- Data do nome: data local da exportação
- Formato: JSON
- Codificação: UTF-8.
- Conteúdo: histórico completo de eventos (full export) e horário da exportação em UTC.

Exemplo:

```json
{
  "exportado_em": "2026-10-24T20:30:00Z",
  "eventos": [ { "...": "..." } ] 
}
```

## 2.2 Transporte

Os eventos podem ser transportados por meio de arquivos JSON ou transmitidos para uma API.

Independentemente do mecanismo de transporte, a estrutura lógica e o significado dos eventos devem ser preservados.

## 2.3 Ingestão

A ingestão pelo pipeline pode ocorrer a partir de arquivos JSON ou do banco de dados operacional.

- Preservação dos registros brutos.
- Idempotência, utilizando o evento_id como identificador para deduplicação.
- Identificação da versão do esquema de cada evento.
- Validação dos registros antes de sua disponibilização nas camadas tratadas.

A extração dos dados pode ser completa ou incremental, sem alterar a estrutura lógica dos eventos.

---

## 3. Campos comuns a todo evento

| Campo | Tipo | Obrigatório | Descrição |
|---|---|---|---|
| `evento_id` | UUID | Sim | Identificador único do evento e chave de deduplicação. |
| `tipo` | String | Sim | Um dos tipos previsto no contrato (como `tarefa_criada` e `tag_criada`) |
| `timestamp_utc` | String ISO 8601 | Sim | Momento do evento, em UTC com precisão de milissegundos (final Z), conforme seu tipo. Ex.: `2026-10-24T14:05:00.327Z`. |
| `fuso` | String | Sim | Fuso IANA do aparelho no momento do evento. Ex.: `America/Sao_Paulo`. |
| `versao_esquema` | Integer | Sim | Versão deste contrato.|

---

## 4. Tipos de eventos e campos específicos

Cada tipo de evento possui um conjunto de campos específicos (payload), que complementam os campos comuns (event envelope) definidos na seção 3.

Na representação JSON, os campos comuns e específicos são armazenados no mesmo nível hierárquico, exceto quando houver uma estrutura aninhada explicitamente definida.

### 4.1 Eventos do MVP: tarefas, tags e sessões

| Tipo | Quando acontece | Campos extras |
|---|---|---|
| `tag_criada` | Uma tag é cadastrada | `tag_id`, `nome` |
| `tag_editada` | Uma tag é editada | `tag_id`, `nome` |
| `tag_arquivada` | Uma tag é arquivada | `tag_id` |
| `tarefa_criada` | Uma tarefa é cadastrada | `tarefa_id`, `nome` |
| `tarefa_editada` | Uma tarefa é renomeada | `tarefa_id`, `nome` |
| `tarefa_arquivada` | Uma tarefa é arquivada | `tarefa_id` |
| `sessao_iniciada` | O cronômetro é iniciado | `tarefa_id` (obrigatório), `sessao_id` (obrigatório), `tag_id` (opcional) |
| `sessao_pausada` | O cronômetro é pausado | `sessao_id` |
| `sessao_retomada` | O cronômetro é retomado | `sessao_id` |
| `sessao_finalizada` | Uma sessão é encerrada, esteja ativa ou pausada | `sessao_id` |
| `sessao_cancelada` | Uma sessão é cancelada | `sessao_id` |
| `sessao_corrigida` | Uma correção é registrada para uma sessão finalizada | `sessao_id`, `correcoes` (objeto)|

### 4.2 Dicionário de campos dos eventos

Essa seção define o que deve estar dentro do payload de cada evento, além dos campos comuns definidos na seção 3.

### 4.2.1 Evento `tarefa_criada`

| Campo | Tipo | Obrigatório | `null` permitido? | Significado e regras |
|---|---|---|---|---|
| `tarefa_id` | UUID | Sim | Não | Identificador da tarefa, gerado pelo app. Deve identificar essa tarefa de forma única. |
| `nome` | String | Sim | Não | Nome atribuído à tarefa. Deve ser uma string válida. As regras de conteúdo e tamanho precisam ser definidas. |
| `tag` | String | Não | Sim | Tag atribuído à sessão. Deve ser uma string válida. As regras de conteúdo e tamanho precisam ser definidas. |

### 4.2.2 Evento `tarefa_editada`

| Campo | Tipo | Obrigatório | `null` permitido? | Significado e regras |
|---|---|---|---|---|
| `tarefa_id` | UUID | Sim | Não | Identifica a tarefa cujo nome está sendo alterado. Deve corresponder a uma tarefa existente no histórico. |
| `nome` | String | Sim | Não | Novo nome completo da tarefa. As regras de conteúdo e tamanho são as mesmas definidas para `tarefa_criada`. |

### 4.2.3 Evento `tarefa_arquivada`

| Campo | Tipo | Obrigatório | `null` permitido? | Significado e regras |
|---|---|---|---|---|
| `tarefa_id` | UUID | Sim | Não | Identifica a tarefa que está sendo arquivada. Deve corresponder a uma tarefa existente no histórico. |

### 4.2.4 Evento `tag_criada`

| Campo | Tipo | Obrigatório | `null` permitido? | Significado e regras |
|---|---|---|---|---|
| `tag_id` | UUID | Sim | Não | Identifica a tag criada. É gerado pelo app e identifica essa tag de forma única.|
| `nome` | String | Sim | Não | Nome atribuído pelo usuário à tag. As regras de conteúdo e tamanho precisam ser definidas. |

### 4.2.5 Evento `tag_editada`

| Campo | Tipo | Obrigatório | `null` permitido? | Significado e regras |
|---|---|---|---|---|
| `tag_id` | UUID | Sim | Não | Identifica a tag cujo nome está sendo alterado. Deve corresponder a uma tag existente no histórico. |
| `nome` | String | Sim | Não | Novo nome da tag.  As regras de conteúdo e tamanho são as mesmas definidas para `tag_criada`.|

### 4.2.6 Evento `tag_arquivada`

| Campo | Tipo | Obrigatório | `null` permitido? | Significado e regras |
|---|---|---|---|---|
| `tag_id` | UUID | Sim | Não | Identifica a tag que está sendo arquivada. Deve corresponder a uma tag existente no histórico.  |

### 4.2.7 Evento `sessao_iniciada`

| Campo | Tipo | Obrigatório | `null` permitido? | Significado e regras |
|---|---|---|---|---|
| `sessao_id` | UUID | Sim | Não | Identifica unicamente a sessão. É gerado pelo app. |
| `tarefa_id` | UUID | Sim | Não | Identifica a tarefa associada à sessão. Deve corresponder a uma tarefa existente e não arquivada no momento do início. |
| `tag_id` | UUID | Não | Não | Identifica a tag opcional associada à sessão. Se omitido, a sessão começa sem tag. Quando informado, deve corresponder a uma tag existente e não arquivada. |

### 4.2.8 Evento `sessao_pausada`

| Campo | Tipo | Obrigatório | `null` permitido? | Significado e regras |
|---|---|---|---|---|
| `sessao_id` | UUID | Sim | Não | Identifica a sessão à qual este evento de pausa pertence. Deve corresponder a uma sessão iniciada no histórico. |

### 4.2.9 Evento `sessao_retomada`

| Campo | Tipo | Obrigatório | `null` permitido? | Significado e regras |
|---|---|---|---|---|
| `sessao_id` | UUID | Sim | Não | Identifica a sessão à qual este evento de retomada pertence. Deve corresponder a uma sessão iniciada no histórico. |

### 4.2.10 Evento `sessao_finalizada`

| Campo | Tipo | Obrigatório | `null` permitido? | Significado e regras |
|---|---|---|---|---|
| `sessao_id` | UUID | Sim | Não | Identifica a sessão encerrada. Deve corresponder a uma sessão iniciada que ainda esteja aberta (contando tempo ou pausada ) e que não tenha sido finalizada nem cancelada. |

### 4.2.11 Evento `sessao_cancelada`

| Campo | Tipo | Obrigatório | `null` permitido? | Significado e regras |
|---|---|---|---|---|
| `sessao_id` | UUID | Sim | Não | Identifica a sessão cancelada. Deve corresponder a uma sessão aberta (contando tempo ou pausada) que não tenha sido cancelada ou finalizada. |

### 4.2.12 Evento `sessao_corrigida`

| Campo | Tipo | Obrigatório | `null` permitido? | Significado e regras |
|---|---|---|---|---|
| `sessao_id` | UUID | Sim | Não | Identifica a sessão corrigida. Deve corresponder a uma sessão finalizada. |
| `correcoes` | Objeto | Sim | Não | Contém pelo menos um campo a corrigir, conforme a estrutura definida para `correcoes`. Campos omitidos não alteram o valor efetivo da sessão. |

### 4.3 Estrutura de `correcoes`

`correcoes` é um objeto que contém apenas os campos a serem alterados. Campos omitidos não modificam o valor efetivo da sessão.

| Campo | Tipo | Obrigatório dentro de `correcoes` | Significado |
|---|---|---|---|
| `tarefa_id` | UUID | Não | Define a tarefa correta da sessão. |
| `tag_id` | UUID ou `null` | Não | Define ou troca a tag. `null` remove a tag; se omitido, mantém a tag atual. |
| `inicio_utc_corrigido` | Timestamp UTC | Não | Define o horário efetivo corrigido do início da sessão. |
| `fim_utc_corrigido` | Timestamp UTC | Não | Define o horário efetivo corrigido do fim da sessão. |
| `correcoes_horario_pausa_retomada` | Array de objetos | Não | Corrige horários de eventos originais de pausa ou retomada. |

Cada item de `correcoes_horario_pausa_retomada` contém:

| Campo | Tipo | Obrigatório | Significado |
|---|---|---|---|
| `evento_id` | UUID | Sim | Identifica o evento original de pausa ou retomada corrigido. |
| `timestamp_utc_corrigido` | Timestamp UTC | Sim | Define o horário efetivo corrigido desse evento. |

`correcoes` deve conter pelo menos um campo a corrigir. Uma correção não altera nem apaga os eventos originais. O horário do evento `sessao_corrigida` indica quando a correção foi registrada; os valores com sufixo `_corrigido` indicam os horários efetivos usados na reconstrução da sessão. `inicio_utc_corrigido` substitui, para a reconstrução da sessão, o horário efetivo do evento `sessao_iniciada`. `fim_utc_corrigido` substitui o horário efetivo do evento `sessao_finalizada`. Os horários originais permanecem preservados nos eventos brutos.
 
```json
{
  "correcoes": {
    "tag_id": null,
    "inicio_utc_corrigido": "2026-10-24T14:15:00.000Z",
    "correcoes_horario_pausa_retomada": [
      {
        "evento_id": "UUID-do-evento-original-de-pausa",
        "timestamp_utc_corrigido": "2026-10-24T14:35:00.000Z"
      }
    ]
  }
}
```

- O app não emite `sessao_corrigida` se todos os valores propostos em `correcoes` forem iguais aos valores efetivos atuais da sessão.
- Quando uma correção incluir campos que não mudam o valor efetivo, o app omite esses campos e registra somente as alterações reais.

### 4.3 Regras de sessão

- Sequência válida para uma sessão finalizada:
  `sessao_iniciada` → (`sessao_pausada` → `sessao_retomada`)* →
  (`sessao_pausada` opcional) → `sessao_finalizada`.
- O app permite no máximo uma sessão aberta por vez. Uma sessão está aberta desde `sessao_iniciada` até ser `sessao_finalizada` ou `sessao_cancelada`, esteja ela contando tempo ou pausada.
- Para iniciar outra sessão, a sessão aberta deve ser finalizada ou cancelada.
- O tempo contado é a soma dos intervalos ativos: do início à primeira   pausa, se houver; de cada retomada à pausa seguinte; e, se a sessão for finalizada enquanto estiver contando, da última retomada — ou do início, se não tiver havido pausa — até a finalização. O tempo pausado não é contabilizado.
- Sessão que cruza a meia-noite: para distribuir o tempo entre os dias locais, o pipeline converte os horários efetivos de início, pausa, retomada e fim usando o fuso IANA registrado no evento `sessao_iniciada`. Se a sessão cruzar a meia-noite nesse fuso, o tempo ativo é dividido entre as datas locais correspondentes.
- Uma sessão iniciada que não tenha sido finalizada nem cancelada é considerada incompleta e não entra nos totais de sessões finalizadas.
- `sessao_cancelada` encerra uma sessão sem incluí-la nos totais; seus eventos permanecem preservados no histórico. A sessão pode ser cancelada tanto enquanto conta tempo quanto enquanto está pausada.
- Uma sessão cancelada pode terminar enquanto está contando tempo ou pausada. Antes do cancelamento, seus eventos devem respeitar a mesma alternância válida entre início, pausa e retomada; não é necessário retomá-la ou finalizá-la antes de cancelar.
- Arquivar uma tarefa ou tag não cancela sessões existentes nem altera suas referências históricas. O arquivamento impede apenas o uso da entidade em novas sessões.
- Somente uma sessão finalizada pode receber correções. A correção é registrada como um novo evento e não altera nem apaga os eventos originais. Sessões canceladas não podem receber correções.
- Cada correção de horário de pausa ou retomada deve referenciar, pelo `evento_id`, um evento original existente da mesma `sessao_id`. O evento referenciado deve ser do tipo `sessao_pausada` ou `sessao_retomada`. A correção informa um novo horário efetivo, mas não altera o evento original.
- Uma correção válida não altera o evento original. Na reconstrução da sessão, usa-se o horário efetivo informado pela correção; o evento bruto original permanece preservado com seu horário original.
- Os eventos `sessao_corrigida` são processados pela ordem de `timestamp_utc`. Cada correção altera somente os campos informados; campos omitidos mantêm seus valores efetivos anteriores. Para um mesmo dado corrigido, prevalece a correção válida mais recente.
- `correcoes` deve conter pelo menos um campo a corrigir.
- Se `correcoes_horario_pausa_retomada` estiver presente, deve conter  pelo menos um item.
- Dentro do mesmo evento `sessao_corrigida`, cada `evento_id` pode   aparecer no máximo uma vez em `correcoes_horario_pausa_retomada`. O mesmo evento original pode ser corrigido novamente em outro evento  `sessao_corrigida`, conforme as regras de precedência da seção 4.3.
- Cada evento `sessao_corrigida` é aplicado por inteiro. Se suas alterações tornarem a sessão inválida, o evento não é aplicado e é encaminhado à quarentena; a última versão válida da sessão é preservada.
- Se correções da mesma sessão tiverem o mesmo `timestamp_utc` e a ordem entre elas puder afetar o resultado, a ambiguidade é encaminhada à quarentena.
- Após aplicar cada evento `sessao_corrigida`, o pipeline valida a linha do tempo efetiva completa da sessão. A ordem dos eventos deve continuar respeitando a sequência de estados definida nesta seção, e os horários efetivos devem estar em ordem cronológica: início, pausas e retomadas, e finalização.
- Uma correção que coloque uma pausa antes do início, uma retomada antes da pausa correspondente ou um evento temporal depois da finalização é inválida. O evento de correção não é aplicado e é encaminhado à quarentena; a última versão válida da sessão é preservada.
- Os horários efetivos dos eventos de uma sessão devem ser estritamente crescentes. Como os timestamps têm precisão de milissegundos, eventos consecutivos devem diferir por pelo menos 1 milissegundo; horários iguais são inválidos.
- `sessao_finalizada` e `sessao_cancelada` encerram o ciclo de vida da sessão. Depois desses eventos, não são aceitos novos eventos de pausa,   retomada, finalização ou cancelamento. Uma sessão finalizada pode receber `sessao_corrigida`, conforme as regras desta seção.
- Uma tarefa arquivada não pode ser atribuída a uma nova sessão nem informada como `tarefa_id` em uma correção. O arquivamento não altera a tarefa já registrada em sessões históricas.

---

## 5. Validações do pipeline 


### 5.1 Validações gerais dos eventos

- `evento_id` é obrigatório e contém um UUID válido;
- A ingestão é idempotente: na camada deduplicada, receber novamente um evento com o mesmo `evento_id` e o mesmo conteúdo não cria uma duplicata. Se o mesmo `evento_id` for recebido com conteúdo diferente, o registro é tratado como conflito e encaminhado à quarentena. A preservação dos dados brutos segue a regra de ingestão da seção 2.3.
- `tipo` pertence à lista de tipos definida para a `versao_esquema` informada.
- `versao_esquema` é obrigatória e corresponde a uma versão reconhecida pelo pipeline.
- `timestamp_utc` é uma data e hora válida em UTC, termina em `Z` e segue o formato definido na seção 3, incluindo três casas decimais para milissegundos.
- `fuso` é um identificador de fuso IANA válido.
- Os campos obrigatórios e seus tipos correspondem à definição do tipo de evento na seção 4.

Eventos que falharem não são descartados em silêncio: vão para uma área de quarentena para análise.

### 5.2 Validações de referências e sessões

- Todo evento de sessão contém um `sessao_id` válido, no formato UUID.
- Cada `sessao_id` corresponde a exatamente um evento `sessao_iniciada`.
- Todo `sessao_iniciada` contém um `tarefa_id` que referencia uma  tarefa existente no histórico.
- Se `tag_id` for informado em `sessao_iniciada`, ele referencia uma tag existente no histórico. O campo pode ser omitido.
- As referências a tarefas e tags arquivadas continuam válidas para eventos históricos. O arquivamento impede seu uso em novas sessões, mas não invalida referências anteriores.
- Os eventos de cada sessão respeitam a sequência de estados definida na seção 4.3. Uma sessão finalizada ou cancelada não recebe novos eventos de pausa, retomada, finalização ou cancelamento.
- `sessao_corrigida` referencia uma sessão finalizada. Sessões canceladas não podem receber correções.
- Cada item de `correcoes_horario_pausa_retomada` referencia, pelo `evento_id`, um evento existente da mesma sessão, originalmente do tipo `sessao_pausada` ou `sessao_retomada`.
- Dentro de um mesmo evento `sessao_corrigida`, um `evento_id` não pode aparecer mais de uma vez em `correcoes_horario_pausa_retomada`.
- Os campos de correção `tarefa_id` e `tag_id`, quando informados, seguem a estrutura e as regras da seção 4.2. `tag_id: null` significa remover a tag; um `tag_id` informado referencia uma tag existente no histórico.
- Depois de aplicar cada `sessao_corrigida`, a linha do tempo efetiva da sessão continua válida, incluindo a sequência dos estados e a  ordem cronológica estritamente crescente dos horários efetivos.
- Se uma correção tornar a sessão inválida, ela não é aplicada e é encaminhada à quarentena; a última reconstrução válida da sessão é  preservada.
- Uma tag arquivada pode continuar referenciada por sessões históricas.   Porém, não pode ser selecionada em uma nova sessão nem atribuída por uma correção. Se `tag_id` estiver omitido na correção, a tag atual da sessão é mantida; `tag_id: null` remove a tag.
- Quando `tag_id` é informado em `sessao_iniciada` ou em uma correção, ele deve referenciar uma tag existente e não arquivada no momento em que a sessão é iniciada ou a correção é registrada.
- Ao reconstruir o estado global das sessões em ordem de `timestamp_utc`, nunca pode haver mais de uma sessão aberta ao mesmo tempo. Uma sessão fica aberta desde `sessao_iniciada` até  `sessao_finalizada` ou `sessao_cancelada`.
- Um evento `sessao_iniciada` é inválido se outra sessão ainda estiver aberta. O evento inválido é encaminhado à quarentena.
- `sessao_corrigida` é inválido quando nenhum dos valores informados altera o estado efetivo da sessão.

### 5.3 Validações de tarefas e tags
(Proposta para a versão 4 do esquema)

- `nome`, em eventos de criação e edição de tarefas e tags, é uma string não nula que, depois da remoção dos espaços em branco do início e do fim, contém entre 1 e 80 pontos de código Unicode.
- `tarefa_id` em `tarefa_criada` e `tag_id` em `tag_criada` não foram usados anteriormente para criar outra entidade do mesmo tipo.
- `tarefa_editada` referencia uma tarefa criada anteriormente e não  arquivada no momento do evento.
- `tag_editada` referencia uma tag criada anteriormente e não arquivada no momento do evento.
- `tarefa_arquivada` referencia uma tarefa criada anteriormente e ainda
  não arquivada.
- `tag_arquivada` referencia uma tag criada anteriormente e ainda não arquivada.
- Eventos de edição ou arquivamento sem uma criação correspondente, ou incompatíveis com o estado da entidade, são inválidos e encaminhados à quarentena.
- Nomes repetidos em entidades diferentes são permitidos e não constituem motivo de quarentena.
- `tarefa_editada` só é emitido quando o novo nome, após a remoção de espaços em branco nas extremidades, for diferente do nome efetivo atual da tarefa. Se os nomes forem iguais, o app não emite o evento.
- `tag_editada` só é emitido quando o novo nome, após a remoção de espaços em branco nas extremidades, for diferente do nome efetivo atual da tag. Se os nomes forem iguais, o app não emite o evento.
- `tarefa_editada` e `tag_editada` são inválidos quando o nome informado, após a normalização definida no contrato, é igual ao nome efetivo atual da entidade.

---

## 6. Fase 2: hábitos (fora do MVP)

Checklist de feito/não feito por dia, para cada hábito criado. Dia sem marcação conta como não feito.

| Tipo | Quando acontece | Campos extras |
|---|---|---|
| `habito_criado` | Você cria um hábito | `habito_id`, `nome` |
| `habito_marcado` | Você marca o hábito como feito | `habito_id`, `data_referencia` |
| `habito_desmarcado` | Você desfaz a marcação | `habito_id`, `data_referencia` |

- `data_referencia` é uma **data local** (AAAA-MM-DD), não um horário. Permite marcar um dia anterior.
- O estado de cada quadradinho é o **último evento** daquele `habito_id` naquela `data_referencia`.
- O pipeline usa uma tabela de calendário (`dim_data`, uma linha por dia) para exibir os dias sem marcação como "não feito".

---

## 7. Exemplo

```json
{
  "exportado_em": "2026-10-24T20:30:00Z",
  "eventos": [
    {
      "evento_id": "a1f3c2d4-0000-4000-8000-000000000001",
      "tipo": "tarefa_criada",
      "timestamp_utc": "2026-10-24T14:02:10Z",
      "fuso": "America/Sao_Paulo",
      "versao_esquema": 1,
      "tarefa_id": "t-0001",
      "nome": "Estudar Airflow",
      "categoria": "Estudo"
    },
    {
      "evento_id": "b7c9e1f2-0000-4000-8000-000000000002",
      "tipo": "sessao_iniciada",
      "timestamp_utc": "2026-10-24T14:05:00Z",
      "fuso": "America/Sao_Paulo",
      "versao_esquema": 1,
      "tarefa_id": "t-0001",
      "sessao_id": "s-0001"
    },
    {
      "evento_id": "d2e8a3b4-0000-4000-8000-000000000003",
      "tipo": "sessao_finalizada",
      "timestamp_utc": "2026-10-24T14:45:30Z",
      "fuso": "America/Sao_Paulo",
      "versao_esquema": 1,
      "sessao_id": "s-0001"
    }
  ]
}
```

---

## 8. Evolução do contrato

- Adicionar um tipo de evento ou uma coluna opcional não quebra nada: sobe `versao_esquema`.
- Mudar o significado de uma coluna existente exige nova versão e tratamento explícito no pipeline.
- Toda mudança neste arquivo entra no repositório com um commit descrevendo o motivo.

---

## 9. Decisões tomadas

- Uma sessão ativa por vez.
- Categoria faz parte do MVP.
- Um único dispositivo (o celular): não há dispositivo_id na versão 1. Se isso mudar, entra como coluna nova e sobe versao_esquema.