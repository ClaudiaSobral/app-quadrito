# Progresso — Quadrito

**Prazo final:** 15/01/2027 · **Semana atual:** 1
**Meta da semana 1:** prototipar todas as telas e criar o cronômetro

## Agora
- [~] Passo 2: tela inicial Mondrian

## Semana 1: telas e cronômetro

- [x] Passo 0: projeto Vite + React rodando
  - Pronto quando: `npm run dev` abre a página
- [x] Passo 1: layout base de celular
  - Pronto quando: app aparece numa coluna estreita no modo celular do DevTools
- [x] Passo 2: tela inicial (logo estática)
- [x] Passo 4: navegação entre telas
- [x] Passo 5: tela do cronômetro
- [ ] Passo 6: contrato de dados
    [x] Confirmar o significado e a versão correta do esquema.
    [x] Atualizar exemplos para UUIDs, timestamps e versão coerentes com o contrato.
    [x] Completar o dicionário de campos de todos os eventos de tarefas, tags e sessões.
    [x] Definir validação de nomes e transições de criação, edição e arquivamento.
    [x] Garantir que as regras de tarefa/tag não arquivadas estejam refletidas também nas validações.
    [x] Abranger empates de timestamp que afetem o estado de qualquer entidade, não apenas sessões.
    [x] Definir a semântica de eventos recebidos fora de ordem e do reprocessamento.
    [x] Revisar se início, pausa, retomada, finalização, cancelamento e correções têm sequências e efeitos definidos de forma consistente.
    [x] Confirmar que o formato do envelope de exportação e o dos eventos são coerentes, incluindo timestamps e versão.
    [x] Ter exemplos válidos que cubram pelo menos uma sessão sem pausa, uma sessão pausada e retomada, uma sessão finalizada pausada, uma cancelada e uma correção.
- [ ] Passo 7: tela de categorias (criar e deletar)
- [ ] Passo 8 : tela de gráficos (treemap e barras)

## Semanas seguintes
- [ ] Base de dados e exportação (contrato de dados)
- [ ] Orquestração
- [ ] Backup local e na nuvem

## Dúvidas e bloqueios
- A decisão de arquitetura inicial pode 

## Decisões
- Foi decidido trocar a base do protótipo de React + Vite para React Native Expo. Boa parte do protótipo pode não ser aproveitada.
# Lembretes

- Fazer fade entre as telas (opcional, mas ficaria bonito)

