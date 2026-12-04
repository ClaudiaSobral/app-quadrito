# Regras de negócio

ID | Regra
:---:| :---:
RN01 | Todo evento deve possuir uma tarefa
RN02 | A tag é opcional
RN03 | Apenas uma sessão por vez pode estar ativa
RN04 | Uma sessão pode conter múltiplas pausas
RN05 | O tempo pausado não compõe o tempo ativo.
RN06 | Uma sessão só se torna um evento quando finalizada.
RN07 | Excluir uma tarefa não apaga seus eventos históricos
RN08 | Excluir uma categoria não deve apagar seus eventos históricos.
RN09 | Fechar o aplicativo não deve interromper ou perder uma sessão.
RN10 | Os timestamps devem ser armazenados em UTC.
RN11 | Uma tarefa pode estar associada a uma ou nenhuma tag.
RN12 | Uma tag pode estar associada a várias sessões.
RN13 | Uma tag arquivada permanece associada às sessões históricas, mas não pode ser selecionada em novas sessões.
RN14 | Uma tag vazia será representada por uma `tag_id: null`
RN15 | A pausa e a finalização de uma sessão deve vir sempre após um início de sessão ou retomada de sessão