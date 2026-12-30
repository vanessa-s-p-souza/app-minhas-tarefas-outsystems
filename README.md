# App Minhas Tarefas

Aplicação web de gerenciamento de tarefas desenvolvida com **OutSystems Developer Cloud (ODC)** como projeto prático de estudo e portfólio.

O app permite organizar tarefas por categoria, acompanhar o que está pendente, concluir ou reabrir tarefas e navegar pelas telas com login e controle de acesso por Role.

## Telas

### Tarefas 

![Tela de tarefas](tarefas.png)

![Lista de tarefas](tarefas-lista.png)

### Categorias

![Tela de categorias](categoria.png)

### Criar tarefa

![Formulário de tarefa](tarefa-detalhe.png)


## Funcionalidades

- Criar, editar, concluir e reabrir tarefas
- Organizar tarefas por categoria
- Criar, editar e excluir categorias
- Buscar tarefas pelo título
- Filtrar tarefas por categoria
- Contador de tarefas pendentes
- Mensagem quando a busca não retorna resultados
- Paginação nas listas de tarefas e categorias
- Título riscado para tarefas concluídas
- Menu lateral com navegação entre as telas
- Login e acesso restrito a usuários autenticados com Role própria do app
- Layout responsivo com identidade visual própria (turquesa, coral e amarelo)

## Conceitos praticados

- **Modelagem de dados:** entidades `Tarefa` e `Categoria`, relacionamento por `CategoriaId` e Delete Rule **Protect**, que impede excluir uma categoria que ainda possui tarefas
- **Aggregates:** listagem com join entre tarefa e categoria, filtros opcionais de busca e categoria, contador de pendentes e paginação com `StartIndex` e `MaxRecords`
- **Blocks reutilizáveis:** `CartaoTarefa`, para cada tarefa da lista, e `Cards`, reutilizado no contador de pendentes e no card de categorias
- **Events:** clique dentro do Block, consequência fora — o Block dispara o Event com o `TarefaId` e o Handler da tela pai chama a Server Action e atualiza a lista com Refresh Data
- **Server Actions:** salvar e alternar tarefas e categorias, com validações e mensagens amigáveis por meio de exceptions tratadas no servidor e na tela
- **Formulários:** criação e edição na mesma tela, com título dinâmico conforme o Id recebido
- **Segurança:** telas acessíveis apenas para usuários autenticados, com Role própria
- **CSS e layout:** Flexbox, classes próprias e ajustes visuais nas três telas principais

## Tecnologias

- OutSystems Developer Cloud (ODC)
- Reactive Web
- CSS

## Sobre o projeto

Projeto pessoal de estudo, construído em 7 missões: modelagem, Aggregate com join, busca e filtros, formulário, Block com Events, CRUD de categorias e acabamento (menu, paginação, roles e visual).

Desenvolvido por Vanessa, desenvolvedora OutSystems Júnior.
