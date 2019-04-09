## Requisitos Funcionais
- **[RF001] Cadastro de usuário**
  - Entradas: Dados pessoais do usuário (Nome completo, e-mail, senha)
  - Comportamento: O sistema deve validar os dados e gravá-los
  - Saídas: Página de atualização perfil, com confirmação do cadastro, ou motivo da falha

- **[RF002] Atualização de Perfil de Usuário**
  - Entradas: Novas informações do perfil (Conjunto de habilidades e seus níveis, descrição)
  - Comportamento: O sistema deve atualizar perfil com os dados novos
  - Saídas: Confirmação ou motivo de falha

- **[RF003] Login de usuário**
  - Entradas: e-mail e senha
  - Comportamento: Verificar credenciais do usuário
  - Saída: Página inicial ou motivo da falha

- **[RF004] Criação de Turmas**
  - Entradas: Nome da turma e descrição (opcional)
  - Comportamento: O sistema deve gravar os dados informados
  - Saída: Página de gerenciamento da turma, com confirmação, ou motivo de falha

- **[RF005] Pesquisa por turmas**
  - Entrada: Termo de busca
  - Comportamento: O sistema deve buscar dentre as turmas cadastradas o termo informado
  - Saída: Página com lista de turmas

- **[RF006] Atualizar dados de turma**
  - Entrada: Novos dados para uma turma
  - Comportamento: O sistema deve verificar as permissões do usuário e, caso ele seja autorizado, atualizar a turma com os dados informados
  - Saída: Página de gerenciamento de turma, com confirmação, ou motivo da falha

- **[RF007] Deletar turmas**
  - Entradas: Turma a ser deletada
  - Comportamento: O sistema deve verificar as permissões do usuário e, caso ele seja autorizado, deletar o registro da turma
  - Saída: Confirmação ou motivo de falha

- **[RF008] Entrar em turma**
   - Entrada: Turma já existente
   - Comportamento: O sistema deve cadastrar o usuário na turma solicitada
   - Saída: Confirmação ou motivo da falha

- **[RF009] Rankeamento de melhores duplas dentro de cada turma**
  - Entradas: Habilidades procuradas
  - Comportamento: O sistema deve comparar as habilidades procuradas com as do usuário e dos outros integrantes da turma
  - Saída: Ranking das melhores duplas possíveis dentro da turma


## Requisitos Não-funcionais
- **[RNF001] Login por Facebook**

- **[RNF002] Pesquisa por perfil**
  - Entrada: Termo de busca
  - Comportamento: O sistema deve buscar dentre os perfis cadastrados o termo informado
  - Saída: Lista de perfis

- **[RNF003] O sistema deve ser desenvolvido utilizando a linguagem Python3**
- **[RNF004] O sistema deve seguir os princípios do Material Design**
- **[RNF005] O sistema deve ser responsivo**
- **[RNF006] O sistema deve receber uma boa avaliação**