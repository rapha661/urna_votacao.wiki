# Casos de Uso:

<img width="1241" height="676" alt="CasosDeUso" src="https://github.com/user-attachments/assets/535d6775-e2c5-4828-aeb4-e423d817585f" />

--------------------------------------------------------

# Caso de Uso 1: Cadastrar Eleitores e Candidatos
| Campo | Descrição |
| :--- | :--- |
| **Caso de Uso** | Cadastrar Eleitores e Candidatos |
| **Atores** | ADM (Administrador) |
| **Descrição** | O ADM acessa o sistema de gerenciamento para registrar novos eleitores e candidatos. O sistema também permite estender esta função para modificar dados já existentes. |
| **Pré-condições** | O ADM deve estar autenticado no sistema de gerenciamento (UEg). |
| **Fluxo Principal (Cadastro)** | 1. O ADM seleciona a opção para gerenciar cadastros. <br> 2. O ADM escolhe "Adicionar Novo Eleitor" ou "Adicionar Novo Candidato". <br> 3. O sistema apresenta o formulário de cadastro correspondente. <br> 4. O ADM preenche os dados (CPF e nome para eleitor; cargo, nome, número, etc., para candidato). <br> 5. O ADM salva o novo registro. |
| **Fluxo de Extensão (Modificar)** | **A. Modificar Eleitores e Candidatos**: <br> 1. No menu de gerenciamento, o ADM busca por um eleitor (via CPF) ou candidato (via número/nome) já existente. <br> 2. Ao localizar o registro, o ADM seleciona a opção "Editar". <br> 3. O sistema exibe o formulário com os dados preenchidos. <br> 4. O ADM altera as informações desejadas e salva as modificações. |
| **Fluxos Alternativos** | **A. Cadastro Duplicado**: Se o ADM tentar cadastrar um eleitor com um CPF já existente, ou um candidato com um número já utilizado para o mesmo cargo, o sistema exibirá uma mensagem de erro informando a duplicidade e não permitirá o registro. |
| **Pós-condições** | As informações do eleitor ou candidato são criadas ou atualizadas com sucesso no banco de dados do sistema. |

---
# Caso de Uso 2: 
| Campo | Descrição |
| :--- | :--- |
| **Caso de Uso** | Cadastrar UEv's |
| **Atores** | ADM (Administrador) |
| **Descrição** | O ADM registra as Urnas Eletrônicas de Votação (UEvs) no sistema, define a lista de eleitores para cada urna e realiza a carga de dados para prepará-las para a eleição. |
| **Pré-condições** | - O ADM deve estar autenticado no sistema. <br> - Eleitores e candidatos já devem ter sido cadastrados. |
| **Fluxo Principal** | 1. O ADM acessa a função de gerenciamento de UEvs. <br> 2. O ADM registra uma nova UEv, que recebe um identificador único. <br> 3. O ADM associa uma lista de eleitores (por CPF) à UEv registrada. <br> 4. O ADM comanda a "Carga de Dados", e o sistema prepara o pacote de informações (candidatos e eleitores da seção). <br> 5. A UEv física é conectada, autenticada e recebe o pacote de dados, tornando-se autônoma para a votação. |
| **Pós-condições** | A UEv está registrada, configurada com sua lista de eleitores e pronta para operar no dia da eleição. |