- **[RF001] Cadastro de usuário**
  - Entradas: Dados pessoais do usuário (Nome completo, e-mail, senha)
  - Comportamento: O sistema deve validar os dados e gravá-los
  - Saídas: Confirmação do cadastro ou motivo da falha

- **[RF002] Definição de habilidades pessoais**
  - Entradas: Conjunto de habilidades do usuário e seus níveis, escolhidas dentro de um conjunto predefinido
  - Comportamento: Gravar as habilidades pessoais no perfil do usuário
  - Saídas: Confirmação ou motivo da falha

- **[RF003] Criação de Turmas**
  - Entradas: Nome da turma
  - Comportamento: Gravação dos dados
  - Saída: Página de gerenciamento da turma

- **[RF004] Entrar em turma**
   - Entrada: Turma já existente
   - Comportamento: Cadastrar o usuário na turma solicitada
   - Saída: Confirmação ou motivo da falha

- **[RF005] Rankeamento de melhores duplas dentro de cada turma**
  - Entradas: Habilidades procuradas
  - Comportamento: O sistema deve comparar as habilidades procuradas com as do usuário e dos outros integrantes da turma
  - Saída: Ranking das melhores duplas possíveis dentro da turma

- **[RF006] Login de usuário**
  - Entradas: e-mail e senha
  - Comportamento: Verificar credenciais do usuário
  - Saída: Página inicial ou motivo da falha

- **[RF007] Pesquisa por turmas**
  - Entrada: Termo de busca
  - Comportamento: O sistema deve buscar dentre as turmas cadastradas o termo informado
  - Saída: Lista de turmas




- **[RFN001] Login por Facebook**