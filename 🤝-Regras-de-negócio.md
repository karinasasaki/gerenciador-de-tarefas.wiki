A entidade tarefa possui os seguintes campos:
- Integer id
- String titulo
- String descricao
- String status
- Instant dataCriacao
- Instant dataConclusao

Validações dos campos:
- O id é gerado automaticamente, não deve ser possível atualizar o id.
- O título é um campo obrigatório, não pode ser nulo (nem branco). Tem o limite de 200 caracteres.
- A descrição é um campo opcional, se for passado um valor em branco, o valor será salvo como nulo. Tem limite de 1500 caracteres.
- O status possui três valores possíveis validados pelo Enum: PENDENTE, EM_ANDAMENTO e CONCLUIDA. Não deve ser nulo, se o status da tarefa não for informado ao criar uma tarefa, será automaticamente definido como PENDENTE.
- A data da criação da tarefa é gerada automaticamente, pegando o fuso horário da máquina, no formato dd/MM/yyyy HH:mm. Não deve ser possível atualizar a data.
- A data da conclusão da tarefa é opcional. Aceita o formato dd/MM/yyyy HH:mm. A data de conclusão deve ser obrigatoriamente posterior a data de criação da tarefa.

Obs.: Ao realizar as requisições, os campos relacionados a data serão retornados no padrão dd/MM/yyyy HH:mm relativo ao fuso horário da máquina, porém no banco de dados as datas são armazenadas no fuso horário UTC+0.

Exemplo:

![image](https://github.com/user-attachments/assets/846ae2dc-8af2-4728-827e-551b8d40a485)

Data de criação: 27/12/2024 14:46 (horário de Cuiabá -04:00)

![image](https://github.com/user-attachments/assets/c6f6dc6e-7ddd-4202-8763-bc2ad9771de1)

Data de criação: 27/12/2024 18:46 (horário de Londres +00:00)
