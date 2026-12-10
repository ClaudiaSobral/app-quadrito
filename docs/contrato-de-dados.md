# Contrato de dados — Quadrito (v3)

**Versão do esquema:** 3
**Escopo:** MVP (tarefas, tags e sessões)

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
6. **Integridade referencial** Os identificadores referenciados devem corresponder às entidades existentes. Mesmo que uma tarefa ou tag tenha sido arquivada, sessões e eventos só fazem referência a IDs que existiram.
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
- `exportado_em` registra o instante em que o arquivo foi gerado, em UTC, no formato `AAAA-MM-DDTHH:mm:ss.sssZ`.
- `eventos` é uma lista de registros de evento conforme as seções 3 e 4. Cada evento contém sua própria `versao_esquema`.

Exemplo:

```json
{
  "exportado_em": "2026-10-24T20:30:00.000Z",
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
| `timestamp_utc` | String ISO 8601 | Sim | Momento do evento, em UTC com precisão de milissegundos em três casas decimais(final Z), conforme seu tipo. Ex.: `2026-10-24T14:05:00.327Z`. |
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
Para eventos de criação e edição de tarefas e tags, o app aplica estas regras antes de registrar o nome:

- normalizar o texto em Unicode NFC;
- substituir cada sequência de caracteres de espaço em branco por um espaço comum;
- remover espaços no início e no fim;
- exigir entre 1 e 80 pontos de código Unicode no nome resultante;
- comparar nomes normalizados diferenciando maiúsculas de minúsculas.

O app não emite um evento de edição quando o nome normalizado proposto é igual ao nome efetivo atual.


### 4.2.1 Evento `tarefa_criada`

| Campo | Tipo | Obrigatório | `null` permitido? | Significado e regras |
|---|---|---|---|---|
| `tarefa_id` | UUID | Sim | Não | Identificador da tarefa, gerado pelo app. Deve identificar essa tarefa de forma única. |
| `nome` | String | Sim | Não | Nome da tarefa, registrado já normalizado e conforme as regras de validação da seção 5.3. |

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
| `nome` | String | Sim | Não | Nome atribuído pelo usuário à tag, já normalizado e conforme as regras de validação da seção 5.3. |

### 4.2.5 Evento `tag_editada`

| Campo | Tipo | Obrigatório | `null` permitido? | Significado e regras |
|---|---|---|---|---|
| `tag_id` | UUID | Sim | Não | Identifica a tag cujo nome está sendo alterado. Deve corresponder a uma tag existente no histórico. |
| `nome` | String | Sim | Não | Novo nome da tag. As regras de conteúdo e tamanho são as mesmas definidas para `tag_criada`.|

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

### 4.4 Regras de sessão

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
- Dentro do mesmo evento `sessao_corrigida`, cada `evento_id` pode   aparecer no máximo uma vez em `correcoes_horario_pausa_retomada`. O mesmo evento original pode ser corrigido novamente em outro evento  `sessao_corrigida`, conforme as regras de precedência da seção 4.4.
- Cada evento `sessao_corrigida` é aplicado por inteiro. Se suas alterações tornarem a sessão inválida, o evento não é aplicado e é encaminhado à quarentena; a última versão válida da sessão é preservada.
- Se correções da mesma sessão tiverem o mesmo `timestamp_utc` e a ordem entre elas puder afetar o resultado, a ambiguidade é encaminhada à quarentena.
- Após aplicar cada evento `sessao_corrigida`, o pipeline valida a linha do tempo efetiva completa da sessão. A ordem dos eventos deve continuar respeitando a sequência de estados definida nesta seção, e os horários efetivos devem estar em ordem cronológica: início, pausas e retomadas, e finalização.
- Uma correção que coloque uma pausa antes do início, uma retomada antes da pausa correspondente ou um evento temporal depois da finalização é inválida. O evento de correção não é aplicado e é encaminhado à quarentena; a última versão válida da sessão é preservada.
- Os horários efetivos dos eventos de uma sessão devem ser estritamente crescentes. Como os timestamps têm precisão de milissegundos, eventos consecutivos devem diferir por pelo menos 1 milissegundo; horários iguais são inválidos.
- `sessao_finalizada` e `sessao_cancelada` encerram o ciclo de vida da sessão. Depois desses eventos, não são aceitos novos eventos de pausa,   retomada, finalização ou cancelamento. Uma sessão finalizada pode receber `sessao_corrigida`, conforme as regras desta seção.
- Uma tarefa arquivada não pode ser atribuída a uma nova sessão nem informada como `tarefa_id` em uma correção. O arquivamento não altera a tarefa já registrada em sessões históricas.

#### 4.4.1 Transição de estados

| Estado atual |	Evento	| Estado seguinte	| Condição |
|---|---|---|---|
| Não iniciada |	`sessao_iniciada` |	Contando | Cria uma nova sessão com tarefa e tag opcional. Não pode haver outra sessão aberta no mesmo instante. |
| Contando |	`sessao_pausada` |	Pausada |	A sessão ainda está aberta. |
| Contando |	`sessao_finalizada` |	Finalizada |	Encerra a sessão enquanto o cronômetro conta. |
| Contando |	`sessao_cancelada` |	Cancelada |	Encerra a sessão sem incluí-la nos totais. |
| Pausada |	`sessao_retomada` |	Contando |	Retoma a contagem. |
| Pausada |	`sessao_finalizada` |	Finalizada |	Encerra sem contar o tempo pausado até a finalização. |
| Pausada |	`sessao_cancelada` |	Cancelada |	Encerra sem precisar retomar; não entra nos totais. |
| Finalizada |	`sessao_corrigida` |	Finalizada |	Registra uma correção permitida; preserva os eventos originais. |
| Finalizada ou cancelada |	`sessao_pausada`, `sessao_retomada`, `sessao_finalizada` ou `sessao_cancelada` |	Inválido | Não são aceitos nova pausa, retomada, finalização ou cancelamento. |
| Cancelada |	`sessao_corrigida` |	Inválido |	Sessões canceladas não podem ser corrigidas.|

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
- Todo `sessao_iniciada` contém um `tarefa_id` que referencia uma tarefa criada e não arquivada no momento do início da sessão.
- Se `tag_id` for informado em `sessao_iniciada`, ele referencia uma tag existente no histórico. O campo pode ser omitido.
- As referências a tarefas e tags arquivadas continuam válidas para eventos históricos. O arquivamento impede seu uso em novas sessões, mas não invalida referências anteriores.
- Os eventos de cada sessão respeitam a sequência de estados definida na seção 4.4 e na tabela de transições da seção 4.4.1. Uma sessão finalizada ou cancelada não recebe novos eventos de pausa, retomada, finalização ou cancelamento.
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
- Quando `tarefa_id` estiver presente em `correcoes`, ele deve referenciar uma tarefa criada e não arquivada no momento em que `sessao_corrigida` foi registrada. Se `tarefa_id` for omitido, a tarefa efetiva da sessão é mantida.
- Após aplicar uma correção de início, fim, pausa ou retomada, o pipeline valida também a regra global de no máximo uma sessão aberta por vez, usando os horários efetivos corrigidos. Se a correção criar sobreposição com outra sessão, ela é inválida, não é aplicada e é   encaminhada à quarentena; a última reconstrução válida é preservada.
- Se `tag_id` for informado em `sessao_iniciada`, ele referencia uma tag criada e não arquivada no momento do início. O campo pode ser omitido.
- Quando `tarefa_id` estiver presente em `correcoes`, deve referenciar uma tarefa criada e não arquivada no momento em que `sessao_corrigida` foi registrada. Se o campo for omitido, a tarefa efetiva da sessão é mantida.
- Um evento não pode conter campos além dos campos comuns e dos campos específicos definidos para seu `tipo` e `versao_esquema`. Campos desconhecidos tornam o evento inválido e ele é encaminhado à quarentena.
- Uma exportação completa pode conter eventos de diferentes versões do esquema. Cada evento é interpretado segundo sua própria `versao_esquema`. Versões não reconhecidas pelo pipeline são encaminhadas à quarentena.

### 5.3 Validações de tarefas e tags

- `nome`, em eventos de criação e edição de tarefas e tags, é uma string não nula, está normalizado conforme as regras da seção 4 e contém entre 1 e 80 pontos de código Unicode.
- Cada `tarefa_id` e cada `tag_id` corresponde a no máximo um evento de criação do respectivo tipo de entidade. Uma nova criação para um ID já criado é inválida. A reingestão do mesmo evento, com o mesmo  `evento_id` e conteúdo, segue a regra de idempotência da seção 5.1.
- `tarefa_editada` referencia uma tarefa criada anteriormente e não arquivada no momento do evento.
- `tag_editada` referencia uma tag criada anteriormente e não arquivada no momento do evento.
- `tarefa_arquivada` referencia uma tarefa criada anteriormente e ainda não arquivada.
- `tag_arquivada` referencia uma tag criada anteriormente e ainda não arquivada.
- Eventos de edição ou arquivamento sem uma criação correspondente, ou incompatíveis com o estado da entidade, são inválidos e encaminhados à quarentena.
- Nomes repetidos em entidades diferentes são permitidos.
- `tarefa_editada` e `tag_editada` são inválidos quando o nome informado é igual ao nome efetivo atual, após aplicar as regras de normalização e comparação da seção 4.

### 5.4 Ordenação e timestamps iguais

- A ordem dos eventos é determinada por `timestamp_utc`, não pela ordem de chegada ao pipeline, pela posição no arquivo nem pelo `evento_id`.
- Eventos com o mesmo `timestamp_utc` podem ser processados sem ordenação entre si quando forem independentes e sua ordem não alterar o estado reconstruído nem o resultado das validações.
- Os eventos brutos são preservados, inclusive os encaminhados à quarentena.
- Se a ordem entre eventos com o mesmo `timestamp_utc` puder alterar o estado de uma tarefa, tag ou sessão, ou o resultado de uma validação, os eventos envolvidos são encaminhados à quarentena e não atualizam os dados tratados enquanto a ambiguidade persistir. A quarentena não estabelece uma ordem que não esteja registrada nos dados.

### 5.5 Eventos recebidos fora de ordem e reprocessamento

- A ordem de chegada dos eventos não determina a ordem em que as ações ocorreram. A reconstrução usa `timestamp_utc`, respeitando as regras de empate da seção 5.4.
- Eventos válidos recebidos fora de ordem são preservados na camada bruta e avaliados segundo seu `timestamp_utc`, não segundo o momento em que chegaram ao pipeline.
- A chegada de um evento tardio pode alterar o estado reconstruído de uma tarefa, tag ou sessão. O pipeline reprocessa a entidade afetada e os dados derivados que dependem dela.
- O reprocessamento é determinístico: com o mesmo conjunto de eventos válidos, a reconstrução produz o mesmo estado, independentemente da ordem em que os eventos chegaram.
- A deduplicação continua sendo feita por `evento_id`, conforme a seção 5.1. Reprocessar não cria eventos brutos novos nem duplica seus efeitos nos dados tratados.
- Se o evento tardio revelar uma sequência inválida ou uma ambiguidade de timestamp, aplica-se o tratamento de validação e quarentena definido nas seções 5.2–5.4.
- Quando a chegada de um evento tardio puder afetar a validade ou a interpretação de outros eventos da mesma entidade, o pipeline reavalia os eventos afetados, inclusive os que estavam em quarentena, e atualiza o estado tratado conforme o resultado da reconstrução. Os eventos brutos permanecem preservados.
- Dado o mesmo conjunto de eventos brutos e a mesma versão das regras do contrato, o pipeline produz os mesmos resultados de validação, quarentena e reconstrução, independentemente da ordem de chegada.

---

## 6. Exemplos

O exemplo a seguir representa uma exportação completa de eventos. Ele inclui sessões sem pausa, com pausa e retomada, finalizadas enquanto pausadas, canceladas e corrigidas.

```json
{
  "exportado_em": "2026-10-24T20:30:00.000Z",
  "eventos": [
    {
      "evento_id": "550e8400-e29b-41d4-a716-446655440101",
      "tipo": "tarefa_criada",
      "timestamp_utc": "2026-10-24T13:59:00.000Z",
      "fuso": "America/Sao_Paulo",
      "versao_esquema": 3,
      "tarefa_id": "550e8400-e29b-41d4-a716-446655440001",
      "nome": "Estudar Airflow"
    },
    {
      "evento_id": "550e8400-e29b-41d4-a716-446655440102",
      "tipo": "tag_criada",
      "timestamp_utc": "2026-10-24T13:59:01.000Z",
      "fuso": "America/Sao_Paulo",
      "versao_esquema": 3,
      "tag_id": "550e8400-e29b-41d4-a716-446655440002",
      "nome": "Estudo"
    },
    {
      "evento_id": "550e8400-e29b-41d4-a716-446655440103",
      "tipo": "sessao_iniciada",
      "timestamp_utc": "2026-10-24T14:00:00.000Z",
      "fuso": "America/Sao_Paulo",
      "versao_esquema": 3,
      "tarefa_id": "550e8400-e29b-41d4-a716-446655440001",
      "sessao_id": "550e8400-e29b-41d4-a716-446655440201",
      "tag_id": "550e8400-e29b-41d4-a716-446655440002"
    },
    {
      "evento_id": "550e8400-e29b-41d4-a716-446655440104",
      "tipo": "sessao_finalizada",
      "timestamp_utc": "2026-10-24T14:10:00.000Z",
      "fuso": "America/Sao_Paulo",
      "versao_esquema": 3,
      "sessao_id": "550e8400-e29b-41d4-a716-446655440201"
    },
    {
      "evento_id": "550e8400-e29b-41d4-a716-446655440105",
      "tipo": "sessao_iniciada",
      "timestamp_utc": "2026-10-24T14:11:00.000Z",
      "fuso": "America/Sao_Paulo",
      "versao_esquema": 3,
      "tarefa_id": "550e8400-e29b-41d4-a716-446655440001",
      "sessao_id": "550e8400-e29b-41d4-a716-446655440202"
    },
    {
      "evento_id": "550e8400-e29b-41d4-a716-446655440106",
      "tipo": "sessao_pausada",
      "timestamp_utc": "2026-10-24T14:15:00.000Z",
      "fuso": "America/Sao_Paulo",
      "versao_esquema": 3,
      "sessao_id": "550e8400-e29b-41d4-a716-446655440202"
    },
    {
      "evento_id": "550e8400-e29b-41d4-a716-446655440107",
      "tipo": "sessao_retomada",
      "timestamp_utc": "2026-10-24T14:17:00.000Z",
      "fuso": "America/Sao_Paulo",
      "versao_esquema": 3,
      "sessao_id": "550e8400-e29b-41d4-a716-446655440202"
    },
    {
      "evento_id": "550e8400-e29b-41d4-a716-446655440108",
      "tipo": "sessao_finalizada",
      "timestamp_utc": "2026-10-24T14:22:00.000Z",
      "fuso": "America/Sao_Paulo",
      "versao_esquema": 3,
      "sessao_id": "550e8400-e29b-41d4-a716-446655440202"
    },
    {
      "evento_id": "550e8400-e29b-41d4-a716-446655440109",
      "tipo": "sessao_iniciada",
      "timestamp_utc": "2026-10-24T14:23:00.000Z",
      "fuso": "America/Sao_Paulo",
      "versao_esquema": 3,
      "tarefa_id": "550e8400-e29b-41d4-a716-446655440001",
      "sessao_id": "550e8400-e29b-41d4-a716-446655440203"
    },
    {
      "evento_id": "550e8400-e29b-41d4-a716-446655440110",
      "tipo": "sessao_pausada",
      "timestamp_utc": "2026-10-24T14:25:00.000Z",
      "fuso": "America/Sao_Paulo",
      "versao_esquema": 3,
      "sessao_id": "550e8400-e29b-41d4-a716-446655440203"
    },
    {
      "evento_id": "550e8400-e29b-41d4-a716-446655440111",
      "tipo": "sessao_finalizada",
      "timestamp_utc": "2026-10-24T14:27:00.000Z",
      "fuso": "America/Sao_Paulo",
      "versao_esquema": 3,
      "sessao_id": "550e8400-e29b-41d4-a716-446655440203"
    },
    {
      "evento_id": "550e8400-e29b-41d4-a716-446655440112",
      "tipo": "sessao_iniciada",
      "timestamp_utc": "2026-10-24T14:28:00.000Z",
      "fuso": "America/Sao_Paulo",
      "versao_esquema": 3,
      "tarefa_id": "550e8400-e29b-41d4-a716-446655440001",
      "sessao_id": "550e8400-e29b-41d4-a716-446655440204"
    },
    {
      "evento_id": "550e8400-e29b-41d4-a716-446655440113",
      "tipo": "sessao_pausada",
      "timestamp_utc": "2026-10-24T14:30:00.000Z",
      "fuso": "America/Sao_Paulo",
      "versao_esquema": 3,
      "sessao_id": "550e8400-e29b-41d4-a716-446655440204"
    },
    {
      "evento_id": "550e8400-e29b-41d4-a716-446655440114",
      "tipo": "sessao_cancelada",
      "timestamp_utc": "2026-10-24T14:32:00.000Z",
      "fuso": "America/Sao_Paulo",
      "versao_esquema": 3,
      "sessao_id": "550e8400-e29b-41d4-a716-446655440204"
    },
    {
      "evento_id": "550e8400-e29b-41d4-a716-446655440115",
      "tipo": "sessao_iniciada",
      "timestamp_utc": "2026-10-24T14:33:00.000Z",
      "fuso": "America/Sao_Paulo",
      "versao_esquema": 3,
      "tarefa_id": "550e8400-e29b-41d4-a716-446655440001",
      "sessao_id": "550e8400-e29b-41d4-a716-446655440205"
    },
    {
      "evento_id": "550e8400-e29b-41d4-a716-446655440116",
      "tipo": "sessao_pausada",
      "timestamp_utc": "2026-10-24T14:35:00.000Z",
      "fuso": "America/Sao_Paulo",
      "versao_esquema": 3,
      "sessao_id": "550e8400-e29b-41d4-a716-446655440205"
    },
    {
      "evento_id": "550e8400-e29b-41d4-a716-446655440117",
      "tipo": "sessao_retomada",
      "timestamp_utc": "2026-10-24T14:37:00.000Z",
      "fuso": "America/Sao_Paulo",
      "versao_esquema": 3,
      "sessao_id": "550e8400-e29b-41d4-a716-446655440205"
    },
    {
      "evento_id": "550e8400-e29b-41d4-a716-446655440118",
      "tipo": "sessao_finalizada",
      "timestamp_utc": "2026-10-24T14:40:00.000Z",
      "fuso": "America/Sao_Paulo",
      "versao_esquema": 3,
      "sessao_id": "550e8400-e29b-41d4-a716-446655440205"
    },
    {
      "evento_id": "550e8400-e29b-41d4-a716-446655440119",
      "tipo": "sessao_corrigida",
      "timestamp_utc": "2026-10-24T14:41:00.000Z",
      "fuso": "America/Sao_Paulo",
      "versao_esquema": 3,
      "sessao_id": "550e8400-e29b-41d4-a716-446655440205",
      "correcoes": {
        "correcoes_horario_pausa_retomada": [
          {
            "evento_id": "550e8400-e29b-41d4-a716-446655440116",
            "timestamp_utc_corrigido": "2026-10-24T14:35:30.000Z"
          }
        ]
      }
    }
  ]
}```

O exemplo pressupõe que a linha `tag` foi removida do payload de `tarefa_criada`: a tag é criada separadamente e associada à sessão por `tag_id`. O exemplo de exportação da seção 2.1 também deve usar três casas decimais em `exportado_em`, por exemplo: `2026-10-24T20:30:00.000Z`.

Os UUIDs são ilustrativos; em dados reais, o app deve gerar identificadores novos e únicos.

---

## 7. Evolução do contrato

- Adicionar um tipo de evento ou uma coluna opcional não quebra nada: sobe `versao_esquema`.
- Mudar o significado de uma coluna existente exige nova versão e tratamento explícito no pipeline.
- Toda mudança neste arquivo entra no repositório com um commit descrevendo o motivo.

---
