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
| `sessao_corrigida` | Dados permitidos de uma sessão finalizada é corrigida | `sessao_id`, `correcoes` (objeto)|

### 4.2 Estrutura de `correcoes`

```json
{
  "correcoes": {
    "tarefa_id": "UUID-da-tarefa",
    "tag_id": null,
    "inicio_utc": "2026-10-24T14:15:00.000Z",
    "fim_utc": "2026-10-24T15:30:00.000Z",
    "eventos_temporais": [
      {
        "evento_id": "UUID-do-evento-de-pausa-ou-retomada",
        "timestamp_utc_corrigido": "2026-10-24T14:35:00.000Z"
      }
    ]
  }
}
```



### 4.3 Regras de sessão

- Sequência válida: `sessao_iniciada` → (`sessao_pausada` → `sessao_retomada`)* → `sessao_finalizada`.
- **Proposta:** só uma sessão ativa por vez. Iniciar outra exige finalizar a atual.
- Tempo da sessão = soma dos intervalos ativos (início até pausa, retomada até pausa ou fim).
- Sessão que cruza a meia-noite: o pipeline divide o tempo entre os dias, usando o `fuso` do evento.
- Sessão sem `sessao_finalizada`: o pipeline marca como incompleta e não a conta nos totais.
- Tarefa arquivada continua nos dados históricos; só deixa de aparecer para novas sessões.
- Uma sessão finalizada pode receber correções sem alterar ou apagar os eventos originais.
- Uma correção temporal de pausa ou retomada deve apontar para um evento_id da mesma sessão, cujo tipo original seja sessao_pausada ou sessao_retomada.
- O horário corrigido substitui o horário original apenas na reconstrução efetiva da sessão. O evento bruto original permanece preservado.
- Após aplicar as correções, a sequência inteira da sessão deve continuar válida: início, alternância entre pausa e retomada e finalização. Uma sessão pode ser finalizada enquanto está pausada, conforme a regra já prevista para o Quadrito.
- A correção é inválida se produzir uma sequência temporal impossível, por exemplo, uma pausa antes do início ou uma retomada antes da pausa correspondente.
- A duração é recalculada a partir dos horários efetivos. Não é armazenada como valor informado pela correção.

---

## 5. Validações que o pipeline fará

Estas regras viram testes (pytest, e depois testes do dbt ou Great Expectations):

- `evento_id` não nulo e único após a carga;
- `tipo` pertence à lista de tipos conhecidos;
- `timestamp_utc` em formato válido e não no futuro distante;
- `fuso` é um fuso IANA válido;
- Todo evento de sessão tem `sessao_id`; todo `sessao_iniciada` tem `tarefa_id` existente;
- Sequência de eventos de cada sessão respeita a seção 4;
- cada `evento_id` citado em `eventos_temporais` existe e pertence à mesma `sessao_id`;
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