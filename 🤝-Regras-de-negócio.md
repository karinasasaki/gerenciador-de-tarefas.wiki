A entidade tarefa possui os seguintes campos:
- Integer id
- String titulo
- String descricao
- String status
- ZonedDateTime dataCriacao
- Calendar dataConclusao

Validações dos campos:
- O id é gerado automaticamente, não deve ser possível atualizar o id.
- O título é um campo obrigatório, não pode ser nulo (nem branco). Tem o limite de 200 caracteres.
- A descrição é um campo opcional, se for passado um valor em branco, o valor será salvo como nulo. Tem limite de 1500 caracteres.
- O status possui três valores possíveis validados pelo Enum: PENDENTE, EM_ANDAMENTO e CONCLUIDA. Não deve ser nulo, se o status da tarefa não for informado ao criar uma tarefa, será automaticamente definido como PENDENTE.
- A data da criação da tarefa é gerada automaticamente, pegando o fuso horário da máquina, no formato dd/MM/yyyy HH:mm:ss. Não deve ser possível atualizar a data.
- A data da conclusão da tarefa é opcional. Aceita o formato dd/MM/yyyy HH:mm:ss. A data de conclusão deve ser obrigatoriamente posterior a data de criação da tarefa.