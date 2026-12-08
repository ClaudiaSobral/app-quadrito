# Contrato de dados — Quadrito

**Versão do esquema:** 3
**Escopo:** MVP (tarefas, tags e sessões) e Fase 2 (hábitos)

Este documento define a estrutura, o significado e as
validações dos dados gerados pelo aplicativo Quadrito.

O contrato é compartilhado entre a aplicação, a API,
o banco de dados operacional e o pipeline de dados,
independentemente do ambiente de execução (local ou nuvem).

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

### 4.2 Estrutura de `correcoes`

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
- Cada correção de horário de pausa ou retomada deve referenciar, pelo   `evento_id`, um evento original existente da mesma `sessao_id`. O evento referenciado deve ser do tipo `sessao_pausada` ou `sessao_retomada`. A correção informa um novo horário efetivo, mas não altera o evento original.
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

---

## 5. Validações que o pipeline fará

Estas regras viram testes (pytest, e depois testes do dbt ou Great Expectations):

- `evento_id` não nulo e único após a carga;
- `tipo` pertence  lista de tipos conhecidos;
- `timestamp_utc` em formato válido e não no futuro distante;
- `fuso` é um fuso IANA válido;
- Todo evento de sessão tem `sessao_id`; todo `sessao_iniciada` tem `tarefa_id` existente;
- Sequência de eventos de cada sessão respeita a seção 4;
- cada `evento_id` citado em `correcoes_horario_pausa_retomada` existe e pertence à mesma `sessao_id`;
- o evento apontado é uma pausa ou retomada, não outro tipo;
- o horário corrigido é um timestamp UTC válido;
-

Eventos que falharem não são descartados em silêncio: vão para uma área de quarentena para análise.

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