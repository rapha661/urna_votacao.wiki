# Casos de Uso:

![Imagem_Casos_de_uso](https://github.com/rapha661/urna_votacao/blob/main/Diagramas_e_Fluxogramas/CasosDeUso_v2.png)
--------------------------------------------------------

# Caso de Uso 1: Cadastrar Eleitores e Candidatos
| Campo | Descrição |
| :--- | :--- |
| **Caso de Uso** | Cadastrar Eleitores e Candidatos |
| **Atores** | ADM (Administrador) |
| **Descrição** | O ADM acessa o sistema de gerenciamento para registrar novos eleitores e candidatos. O sistema também permite estender esta função para modificar dados já existentes. |
| **Pré-condições** | O ADM deve estar autenticado no sistema de gerenciamento (UEg). |
| **Fluxo Principal (Cadastro)** | 1. O ADM seleciona a opção para gerenciar cadastros. <br> 2. O ADM escolhe "Adicionar Novo Eleitor" ou "Adicionar Novo Candidato". <br> 3. O sistema apresenta o formulário de cadastro correspondente. <br> 4. O ADM preenche os dados (CPF e nome para eleitor; cargo, nome, número, etc., para candidato). <br> 5. O ADM salva o novo registro. |
| **Fluxos Alternativos** | **A. Cadastro Duplicado**: Se o ADM tentar cadastrar um eleitor com um CPF já existente, ou um candidato com um número já utilizado para o mesmo cargo, o sistema exibirá uma mensagem de erro informando a duplicidade e não permitirá o registro. |
| **Pós-condições** | As informações do eleitor ou candidato são criadas ou atualizadas com sucesso no banco de dados do sistema. |

---
# Caso de Uso 2: Modificar Eleitores e Candidatos
| Campo | Descrição |
| :--- | :--- |
| **Caso de Uso** | Modificar Eleitores e Candidatos |
| **Atores** | ADM (Administrador) |
| **Descrição** | O ADM busca por eleitores ou candidatos já registrados no sistema e altera suas informações. |
| **Pré-condições** | - O ADM deve estar autenticado no sistema de gerenciamento (UEg).<br> - O eleitor ou candidato a ser modificado já deve existir no banco de dados. |
| **Fluxo Principal** | 1. No menu de gerenciamento, o ADM busca por um eleitor (via CPF) ou candidato (via número/nome) já existente. <br> 2. Ao localizar o registro, o ADM seleciona a opção "Editar". <br> 3. O sistema exibe o formulário com os dados preenchidos. <br> 4. O ADM altera as informações desejadas e salva as modificações. |
| **Fluxos Alternativos** | **A. Registro não encontrado**: Caso a busca não retorne resultados, o sistema informará ao ADM que o cadastro não foi localizado. |
| **Pós-condições** | As informações do eleitor ou candidato são atualizadas com sucesso no banco de dados do sistema. |

---
# Caso de Uso 3: Cadastrar UEv's
| Campo | Descrição |
| :--- | :--- |
| **Caso de Uso** | Cadastrar UEv's |
| **Atores** | ADM (Administrador) |
| **Descrição** | O ADM registra um novo equipamento de Urna Eletrônica de Votação (UEv) no banco de dados do sistema, criando um identificador único para o hardware. Esta ação é um pré-requisito para a preparação da votação. |
| **Pré-condições** | O ADM deve estar autenticado no sistema de gerenciamento (UEg). |
| **Fluxo Principal** | 1. O ADM acessa a função de gerenciamento de hardware/UEvs. <br> 2. O ADM seleciona a opção "Registrar Nova UEv". <br> 3. O sistema solicita informações de identificação do equipamento (ex: número de série). <br> 4. O sistema valida os dados e cria um novo registro para a UEv no banco de dados, atribuindo-lhe um ID de sistema. |
| **Ponto de Extensão** | A preparação da urna, incluindo a alocação de eleitores e carga de dados, é tratada pelo caso de uso estendido "Preparação para votação". |
| **Pós-condições** | O equipamento da UEv está oficialmente registrado na base de dados do sistema e pode ser selecionado para preparação. |

---

# Caso de Uso 4: Preparação para Votação
| Campo | Descrição |
| :--- | :--- |
| **Caso de Uso** | Preparação para Votação |
| **Atores** | ADM (Administrador) |
| **Relação** | Estende (`extend`) o caso de uso "Cadastrar UEv's". |
| **Descrição** | Após as UEvs serem cadastradas, o ADM executa este processo para configurar o conjunto de urnas para um pleito. O processo é projetado para gerenciar até 100 UEvs por módulo de gerenciamento (UEg), culminando na iniciação simultânea da votação em todas as urnas preparadas. |
| **Pré-condições** | - O ADM está autenticado no sistema. <br> - As UEvs que serão preparadas (até 100) já devem estar registradas no banco de dados. <br> - Eleitores e candidatos já foram cadastrados no sistema. |
| **Fluxo Principal** | 1. O ADM acessa a área de "Preparação de Urnas" do pleito. <br> 2. O ADM seleciona o grupo de UEvs a serem preparadas (até 100). <br> 3. Para cada UEv selecionada, o ADM associa a respectiva lista de eleitores (por CPF). <br> 4. O ADM comanda a "Carga de Dados em Lote". O sistema compila os pacotes de dados individuais para cada urna. <br> 5. As UEvs físicas são conectadas, se autenticam e recebem seus respectivos pacotes de dados. O sistema monitora o status de carga de cada uma. <br> 6. Após o sistema confirmar que todas as urnas do lote foram carregadas com sucesso, o ADM envia um único comando de "Iniciar Votação". <br> 7. O comando é distribuído e ativa a votação simultaneamente em todas as UEvs preparadas. |
| **Pós-condições** | Todas as UEvs preparadas estão configuradas, com seus dados carregados, e iniciam o período de votação ao mesmo tempo. |

---
# Caso de Uso 5: Inserir CPF na Urna

| Campo | Descrição |
| :--- | :--- |
| **Caso de Uso** | Inserir CPF na Urna |
| **Atores** | Eleitor |
| **Descrição** | O Eleitor inicia o processo de votação ao se identificar com o CPF na urna eletrônica. Este caso de uso **inclui** obrigatoriamente o fluxo "Votar na UEv". |
| **Relação de Inclusão** | Inclui o caso de uso "Votar na UEv". |
| **Pré-condições** | - A UEv está ativa e em período de votação.<br>- O eleitor ainda não votou. |
| **Fluxo Principal** | 1. O Eleitor digita seu número de CPF no teclado da UEv.<br>2. A UEv localiza o eleitor na lista de votantes autorizados e exibe seus dados (nome/foto) para confirmação.<br>3. O fluxo de votação ("Votar na UEv") será iniciado após a confirmação. |
| **Fluxos Alternativos** | **Eleitor não autorizado**: Se o CPF não for encontrado na lista de votantes daquela UEv, a urna exibe mensagem de erro e impede o prosseguimento. |
| **Pós-condições** | O eleitor está autorizado para votar e a UEv inicia o fluxo de votação. |

---
# Caso de Uso 6: Votar

| Campo | Descrição |
| :--- | :--- |
| **Caso de Uso** | Votar na UEv |
| **Atores** | Eleitor, UEg (Sistema de Gerenciamento) |
| **Descrição** | O eleitor registra seus votos para todos os cargos disponíveis na urna eletrônica. Este caso de uso é **incluído** pelo caso de uso "Inserir CPF na UEv". Inclui opções de voto normal, branco, nulo e envio de resultados para o sistema central. Durante a sessão, o eleitor pode voltar a cargos já votados e alterar suas escolhas antes de finalizar a votação. |
| **Pré-condições** | - O eleitor está autenticado na UEv.<br>- O fluxo "Inserir CPF na UEv" já foi realizado.<br>- A UEv está conectada à UEg para envio de dados. |
| **Fluxo Principal** | 1. A UEv apresenta a interface para votação do primeiro cargo.<br>2. O Eleitor escolhe uma das opções: votar normalmente, votar em branco ou votar nulo.<br>3. O Eleitor confirma o voto.<br>4. O processo se repete para todos os cargos.<br>5. Durante a sessão, o Eleitor pode voltar a cargos já votados e alterar seus votos; a UEv atualiza os votos temporariamente.<br>6. Ao final da votação, a UEv exibe a mensagem "FIM" e emite sinal sonoro.<br>7. A UEv envia os resultados da votação para o sistema UEg.<br>8. O UEg consolida os resultados e grava no banco de dados.<br>9. A UEv atualiza o status do eleitor como "votou" na lista local. |
| **Fluxos Alternativos** | **Erro de votação**: Se houver algum problema no registro do voto, a UEv exibe mensagem de erro e permite tentar novamente.<br>**Eleitor não autorizado**: Se o CPF não estiver autorizado, a UEv exibe mensagem de erro e impede a votação. |
| **Pós-condições** | - O voto é computado de forma sigilosa na UEv.<br>- O status do eleitor é atualizado para "votou".<br>- Os resultados são enviados à UEg e gravados no banco de dados. |



---
# Caso de Uso 7: Verificar Votos

| Campo | Descrição |
| :--- | :--- |
| **Caso de Uso** | Verificar Votos |
| **Atores** | ADM (Administrador) |
| **Descrição** | Após o encerramento do período de votação, o ADM utiliza o sistema de gerenciamento para consolidar os resultados de todas as UEvs e gerar os relatórios finais. |
| **Pré-condições** | - O período de votação foi oficialmente encerrado. <br> - O ADM está autenticado no sistema de gerenciamento (UEg). |
| **Fluxo Principal** | 1. O ADM inicia o procedimento de "Apuração" no sistema. <br> 2. O sistema comanda o encerramento de todas as UEvs e solicita a transmissão dos boletins de urna. <br> 3. Cada UEv envia seu resultado totalizado (votos por candidato, brancos e nulos) de forma segura ao sistema central. <br> 4. O sistema UEg consolida os dados de todas as urnas. <br> 5. O ADM gera os relatórios de resultados (gerais, por UEv, tabelas, gráficos) e a lista de eleitores ausentes. |
| **Pós-condições** | Os resultados da eleição são apurados e disponibilizados, finalizando o processo eleitoral. |