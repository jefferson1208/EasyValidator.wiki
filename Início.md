# **O que é o EasyValidator?**

O EasyValidator implementa o padrão de notificações, facilitando o rastreamento e a manipulação das notificações.

# O que tem neste pacote?

**Notificações**

Você pode acompanhar tudo o que aconteceu na sua classe. Basta herdar de Notify e você já poderá adicionar erros (AddErrors, AddError),
além de verificar se sua classe está válida (IsValid, IsInvalid).

**Desenho por Contratos**

Você pode usar a classe **EasyValidatorContract** para especificar que alguma propriedade é obrigatória, tem um determinado comprimento ou
comparar valores, além de ser capaz de validar um cpf, cnpj, cnh, cep, etc. Se alguma validação falhar, um erro será adicionado automaticamente à sua 
classe.

**Especificações**

Você pode criar especificações para determinar quais validações são necessárias para criar, editar ou excluir uma entidade.