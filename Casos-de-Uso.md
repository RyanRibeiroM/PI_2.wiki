## Cadastrar Novo Usuário no Sistema

**Descrição**: Este caso de uso descreve o processo pelo qual o administrador cadastra um novo usuário na plataforma para acesso às funcionalidades.  

**Objetivo**: Permitir que o administrador registre novos usuários de forma prática e segura, garantindo a consistência dos dados.

**Atores Envolvidos**
- **Administrador**: Responsável por gerenciar o cadastro de novos usuários.

**Fluxo Principal**
1. O Administrador faz login no sistema com suas credenciais válidas.
2. O sistema valida as credenciais e exibe o painel principal.
3. O Administrador acessa a aba "Usuários" no menu principal.
4. O Administrador seleciona "Adicionar usuários".
5. O sistema exibe um formulário com os seguintes campos:
    - Nome completo
    - E-mail
    - Telefone
    - Senha
    - Cargo (Membro de startup ou Equipe StartUFC)
    - Startup (a qual o novo usuário participa)
6. O Administrador preenche todos os campos obrigatórios e clica em "Salvar".
7. O sistema valida os dados fornecidos:
    - Verifica a formatação do e-mail.
    - Confirma se o telefone é válido.
    - Garante que a senha atende aos critérios de segurança (mínimo de 8 caracteres, com pelo menos 1 número e 1 caractere especial).
    - Libera permissões com base no cargo selecionado.
8. Caso os dados estejam corretos, o sistema armazena as informações no banco de dados e exibe a mensagem "Cadastro realizado com sucesso!".
9. O administrador é redirecionado para a lista de usuários.

**Fluxos Alternativos**

**Dados Inválidos**
1. O sistema identifica campos inválidos ou obrigatórios não preenchidos.
2. O sistema exibe mensagens de erro específicas.
3. O Administrador corrige os campos e retorna ao passo 6.

**E-mail já cadastrado**
1. Se o e-mail informado já estiver associado a outro usuário, o sistema exibe: "Este e-mail já está cadastrado. Tente um e-mail diferente."
2. O processo de cadastro é interrompido, permitindo a correção.

**Cancelamento**
1. O administrador opta por cancelar o cadastro antes de concluir.
2. O sistema retorna à lista de usuários sem salvar as alterações.

**Pré-requisitos**
- O Administrador deve estar autenticado no sistema.
- O e-mail e número de telefone não podem estar vinculados a um cadastro existente.

**Resultados Esperados**
- O usuário será registrado no sistema como membro de startup ou equipe StartUFC.
- As informações do cadastro estarão armazenadas e disponíveis para autenticação futura.

**Requisitos e Restrições**
- Cadastro de novos usuários.
- O sistema deve validar os dados em tempo real.
- Deve garantir que o cadastro seja seguro e eficiente.

---

## Login no Sistema

**Descrição**: Este caso de uso descreve o processo pelo qual permite a um usuário acessar o sistema utilizando suas credenciais.  

**Objetivo**: Garantir acesso seguro ao sistema para gerenciamento de usuários.

**Atores Envolvidos**
- **Usuário**

**Fluxo Principal**
1. O usuário acessa a página de login.
2. Insere e-mail e senha nos campos correspondentes.
3. O sistema valida as credenciais:
    - E-mail formatado corretamente.
    - Senha corresponde ao e-mail fornecido.
4. Caso a validação seja bem-sucedida, o sistema redireciona o usuário para o painel principal.

**Fluxos Alternativos**

**Credenciais Inválidas**
1. O sistema exibe a mensagem: "E-mail ou senha incorretos. Tente novamente."
2. O usuário pode tentar novamente ou solicitar recuperação de senha.

**Conta Bloqueada**
1. Após 5 tentativas falhas, o sistema bloqueia a conta e exibe: "Sua conta foi bloqueada. Contate o suporte."

**Pré-requisitos**
- O usuário deve estar registrado no sistema.
- A conta do usuário deve estar ativa e não bloqueada.

**Resultados Esperados**
- Usuário autenticado com sucesso e redirecionado ao painel principal.

**Requisitos e Restrições**
- Validação de credenciais deve ocorrer em tempo real.
- Deve ser utilizado protocolo seguro (HTTPS) para proteger os dados durante o login.

---

## Listagem de Usuários para o Administrador

**Descrição**: Este caso de uso descreve o processo o qual permite que o administrador visualize uma lista de usuários cadastrados no sistema.  

**Objetivo**: Facilitar a gestão de usuários, permitindo visualização rápida e eficiente.

**Atores Envolvidos**
- **Administrador**

**Fluxo Principal**
1. O Administrador acessa a aba "Usuários" no menu principal.
2. O Administrador seleciona "Lista de usuários".
3. O sistema exibe a lista de usuários contendo:
    - ID
    - Data de cadastro
    - Nome
    - E-mail
    - Cargo
    - Status
    - Ações que o administrador pode efetuar.
4. O Administrador pode realizar as seguintes ações:
    - Buscar por nome, cargo ou ID.
    - Filtrar por status (ativo ou inativo) ou cargo.
    - Editar informações de um usuário.
    - Excluir usuários, confirmando a ação antes da exclusão.

**Fluxos Alternativos**

**Lista Vazia**
1. O sistema exibe: "Nenhum usuário cadastrado no momento."
2. Opção de "Adicionar Novo Usuário" permanece disponível.

**Pré-requisitos**
- O administrador deve estar autenticado no sistema.
- O sistema deve conter dados de usuários cadastrados.

**Resultados Esperados**
- Exibição correta da lista de usuários com funcionalidades de busca e filtros.

**Requisitos e Restrições**
- A lista deve carregar rapidamente, mesmo com grande número de registros.
- O sistema deve permitir a ordenação por diferentes critérios (nome, data, status).

---

## Ativar/Desativar Usuário

**Descrição**: Este caso de uso descreve o processo o qual permite ao administrador ativar ou desativar a conta de um usuário no sistema.  

**Objetivo**: Facilitar o gerenciamento de usuários ativos, permitindo ativação ou desativação rápida conforme necessidade.

**Atores Envolvidos**
- **Administrador**

**Fluxo Principal**
1. O Administrador acessa a aba "Usuários" no menu principal.
2. O Administrador seleciona "Lista de usuários".
3. O sistema exibe a lista de usuários.
4. O Administrador localiza o usuário desejado.
5. O administrador clica no ícone de alteração (papel e caneta).
6. O sistema solicita a confirmação da ação (desativação).
7. O administrador confirma a ação.
8. O sistema altera o status do usuário (Ativo/Desativado) e exibe a mensagem: "Status atualizado com sucesso!"

**Fluxos Alternativos**

**Ação Cancelada**
1. O administrador cancela a confirmação, e o sistema mantém o status atual.

**Pré-requisitos**
- O administrador deve estar autenticado no sistema.
- O usuário alvo deve estar registrado no sistema.

**Resultados Esperados**
- Alteração bem-sucedida no status do usuário (Ativo/Inativo).

**Requisitos e Restrições**
- Mudança de status deve ser registrada no histórico de auditoria.
- O sistema deve evitar desativação acidental de usuários críticos.

---

## Excluir Usuário

**Descrição**: Este caso de uso descreve o processo o qual permite ao administrador excluir permanentemente um usuário do sistema.  

**Objetivo**: Remover usuários obsoletos, garantindo a organização do banco de dados.

**Atores Envolvidos**
- **Administrador**

**Fluxo Principal**
1. O Administrador acessa a aba "Usuários" no menu principal.
2. O Administrador seleciona "Lista de usuários".
3. O sistema exibe a lista de usuários.
4. O Administrador localiza o usuário desejado.
5. O Administrador clica no ícone de excluir (lixeira).
6. O sistema solicita a confirmação da exclusão.
7. O Administrador confirma a ação.
8. O sistema remove o usuário do banco de dados e exibe a mensagem: "Usuário excluído com sucesso!".

**Fluxos Alternativos**

**Ação Cancelada**
1. O administrador cancela a exclusão, e o sistema mantém o usuário na lista.

**Usuário Vinculado a Dados Importantes**
1. O sistema exibe uma mensagem de erro: "Não é possível excluir este usuário, pois ele está vinculado a registros essenciais."

**Pré-requisitos**
- O administrador deve estar autenticado no sistema.
- O usuário alvo não pode estar vinculado a dados críticos.

**Resultados Esperados**
- Remoção bem-sucedida do usuário selecionado do banco de dados.

**Requisitos e Restrições**
- O sistema deve realizar uma validação antes de permitir a exclusão.
- Exclusão deve ser irreversível, salvo com backups.

---

## Adicionar Startup

**Descrição**: Este caso de uso descreve o processo o qual permite ao administrador cadastrar novas startups no sistema, registrando as informações essenciais para identificação e gerenciamento.  

**Objetivo**: Facilitar a inclusão de novas startups no sistema de forma segura e organizada.

**Atores Envolvidos**
- **Administrador**

**Fluxo Principal**
1. O administrador faz login no sistema e acessa o painel principal.
2. O Administrador acessa a aba "Startups" no menu principal.
3. O Administrador seleciona a opção "Adicionar Startup".
4. O sistema exibe um formulário com os seguintes campos:
    - Nome da startup
    - CNPJ
    - Nome ou e-mail do responsável
    - Descrição da startup
5. O administrador preenche os campos obrigatórios e clica em "Cadastrar".
6. O sistema valida os dados fornecidos:
    - Verifica se o CNPJ tem formatação válida e não está cadastrado previamente.
    - Confirma se o e-mail fornecido (se usado) está formatado corretamente.
7. Caso os dados estejam corretos, o sistema armazena as informações no banco de dados e exibe a mensagem: "Startup cadastrada com sucesso!".
8. O administrador é redirecionado para a lista de startups.

**Fluxos Alternativos**

**Dados Inválidos**
1. O sistema identifica campos inválidos ou obrigatórios não preenchidos.
2. O sistema exibe mensagens de erro específicas para correção.
3. O Administrador retorna ao passo 4 para corrigir os dados.

**CNPJ Já Cadastrado**
1. O sistema exibe a mensagem: "Este CNPJ já está cadastrado no sistema."
2. O processo de cadastro é interrompido, permitindo a correção.

**Cancelamento**
1. O administrador opta por cancelar o cadastro antes de concluir.
2. O sistema retorna à lista de startups sem salvar as alterações.

**Pré-requisitos**
- O Administrador deve estar autenticado no sistema.
- O CNPJ não pode estar associado a outra startup já cadastrada.

**Resultados Esperados**
- A startup é registrada no sistema com todas as informações fornecidas.
- As informações ficam disponíveis para visualização e gerenciamento futuros.

**Requisitos e Restrições**
- O sistema deve validar os dados em tempo real.
- A formatação do CNPJ e do e-mail (se usado) deve ser rigorosamente verificada.
- O cadastro deve ser armazenado de maneira segura e eficiente no banco de dados.

---

## Adicionar Aviso

**Descrição**: Este caso de uso descreve o processo o qual permite ao administrador criar e enviar avisos às startups cadastradas no sistema, podendo direcionar a comunicação para todas ou apenas startups específicas.  

**Objetivo**: Facilitar a comunicação entre o administrador e as startups de forma clara e eficiente.

**Atores Envolvidos**
- **Administrador**

**Fluxo Principal**
1. O administrador faz login no sistema e acessa o painel principal.
2. O Administrador acessa a aba "Startups" no menu principal.
3. O Administrador seleciona a opção "Adicionar Aviso".
4. O sistema exibe um formulário com os seguintes campos:
    - Título do aviso (campo obrigatório)
    - Mandar para todas as startups (opção "Sim" ou "Não")
    - Descrição do aviso (campo obrigatório)
5. O administrador preenche os campos obrigatórios e clica em "Salvar".
6. O sistema valida os dados fornecidos:
    - Verifica se os campos obrigatórios foram preenchidos.
7. Caso os dados estejam corretos, o sistema armazena o aviso no banco de dados e exibe a mensagem: "Aviso criado com sucesso!".
8. Se o Administrador optou por não enviar a todas as startups, o sistema exibe uma lista para seleção das startups destinatárias.
9. O aviso é enviado para as startups designadas.

**Fluxos Alternativos**

**Dados Inválidos**
1. O sistema identifica campos obrigatórios não preenchidos ou inválidos.
2. O sistema exibe mensagens de erro específicas para correção.
3. O Administrador retorna ao passo 4 para corrigir os dados.

**Cancelamento**
1. O administrador opta por cancelar a criação do aviso antes de concluir.
2. O sistema retorna à lista de avisos sem salvar as alterações.

**Pré-requisitos**
- O Administrador deve estar autenticado no sistema.
- Devem existir startups cadastradas no sistema para o envio de avisos.

**Resultados Esperados**
- O aviso é criado e, caso especificado, enviado para as startups selecionadas.
- As informações do aviso ficam armazenadas para referência futura.

**Requisitos e Restrições**
- O título e a descrição do aviso são obrigatórios e devem respeitar um limite máximo de caracteres.
- O sistema deve garantir que startups específicas só recebam o aviso se explicitamente selecionadas.
- O envio deve ser registrado no histórico de comunicação do sistema.

---

## Gerenciar Fórum Automático para Comunicação Administrador-Startup

**Descrição**: Este caso de uso descreve o processo pelo qual o sistema cria automaticamente fóruns para permitir a interação entre o administrador e cada startup no momento do cadastro.

**Objetivo**: Facilitar a comunicação individual entre o administrador e cada startup.

**Atores Envolvidos**
- **Administrador**
- **Startup**

**Fluxo Principal**
1. O administrador faz login no sistema e acessa o painel principal.
2. O administrador acessa a aba "Fórum" no menu principal.
3. O administrador visualiza os fóruns existentes, organizados por startup.
4. O administrador seleciona um fórum específico para gerenciar:
- Visualização de mensagens trocadas.
- Envio de mensagens ou anexos à startup.
5. O sistema registra todas as interações no histórico do fórum.

**Fluxos Alternativos**

**Cancelamento de Ação**
1. O administrador opta por cancelar as alterações antes de salvar.
2. O sistema mantém a configuração original.

**Pré-requisitos**
- As startups envolvidas devem estar cadastradas no sistema.
- O administrador deve estar autenticado no sistema.

**Resultados Esperados**
- Fóruns são criados automaticamente ao cadastrar startups.
- O administrador e startups podem interagir no fórum com segurança.

**Requisitos e Restrições**
- A troca de mensagens no fórum deve ser monitorada e registrada para auditoria.
- Anexos compartilhados no fórum devem ser validados quanto à segurança e tamanho permitido.

---

## Criar Novo Fórum para Comunicação Entre Múltiplas Startups

**Descrição**: Este caso de uso descreve o processo de criação de fóruns que permitem a interação entre o administrador e um grupo de startups, com a possibilidade de habilitar a comunicação entre startups.

**Objetivo**: Estabelecer um espaço de comunicação coletiva entre o administrador e startups, promovendo a troca de informações entre startups, se permitido.

**Atores Envolvidos**
- **Administrador**
- **Startups**

**Fluxo Principal**
1. O administrador faz login no sistema e acessa o painel principal.
2. O administrador acessa a aba "Fórum" no menu principal.
3. O administrador seleciona o ícone "+ novo Fórum".
4. O administrador preenche o campo “Nome do Fórum” (obrigatório).
5. O administrador define se o fórum será enviado para todas as startups ou apenas para um grupo específico.
6. Caso habilitada, as startups podem interagir entre si no fórum designado.
7. O sistema registra todas as interações no histórico do fórum.

**Fluxos Alternativos**

**Cancelamento de Ação**
1. O administrador opta por cancelar a criação do fórum antes de salvar.
2. O sistema não cria o fórum.

**Pré-requisitos**
- As startups envolvidas devem estar cadastradas no sistema.
- O administrador deve estar autenticado no sistema.

**Resultados Esperados**
- O novo fórum é criado com sucesso, de acordo com as configurações definidas pelo administrador.
- Startups podem interagir entre si no fórum apenas com a aprovação do administrador.

**Requisitos e Restrições**
- O administrador deve ter permissão para moderar ou encerrar discussões.
- Startups só podem acessar fóruns onde foram explicitamente adicionadas.
- A troca de mensagens no fórum deve ser monitorada e registrada para auditoria.
- Anexos compartilhados no fórum devem ser validados quanto à segurança e tamanho permitido.

---
