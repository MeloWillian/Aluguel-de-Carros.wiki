# AluguelController


Esta classe é o controlador responsável por intermediar as interações entre a interface gráfica (`AluguelView`, `VisualizarAluguelView`) e a camada de serviço (`AluguelService`, e indiretamente, os services de `Cliente`, `Funcionario` e `Carro`).  Ela lida com as ações do usuário (como cadastrar um aluguel), valida os dados de entrada, chama os métodos apropriados dos serviços e atualiza a interface gráfica com os resultados.  Também gerencia o *monitoramento* dos aluguéis ativos e pendentes, usando *threads* e agendamento de tarefas.

### Atributos:

*   **`visualizarAluguelView` (VisualizarAluguelView):**  Uma referência à view de visualização de aluguéis.  Pode ser `null` se essa view não estiver sendo usada.
*   **`service` (AluguelService):** Uma instância de `AluguelService` para acessar a lógica de negócio relacionada aos aluguéis.
*   **`clienteController` (ClienteController):**  Uma instância de `ClienteController` para acessar a lógica de negócio dos clientes.
*   **`funcionarioController` (FuncionarioController):** Uma instância de `FuncionarioController` para acessar a lógica de negócio dos funcionários.
*   **`carroController` (CarroController):** Uma instância de `CarroController` para acessar a lógica de negócio dos carros.
*   **`schedulerAtivos` (ScheduledExecutorService):** Um executor de tarefas agendadas para monitorar os aluguéis *ativos*.
*   **`schedulerPendentes` (ScheduledExecutorService):** Um executor de tarefas agendadas para monitorar os aluguéis *pendentes*.
*   **`aluguelView` (AluguelView):** Uma referência à view de cadastro/edição de aluguéis.  Pode ser `null`.
*   **`formatter` (DateTimeFormatter):**  Um formatador de datas (`dd/MM/yyyy`) usado para converter strings em `LocalDate` e vice-versa.

### Construtor:

*   **`AluguelController(AluguelService service, ClienteController clienteController, FuncionarioController funcionarioController, CarroController carroController)`:**
    *   *Descrição:* Inicializa a instância de `AluguelController` com as instâncias dos serviços necessários.
    *   *Parâmetros:*
        *   `service` (AluguelService): A instância de `AluguelService`.
        *   `clienteController` (ClienteController): A instância de `ClienteController`.
        *   `funcionarioController` (FuncionarioController): A instância de `FuncionarioController`.
        *   `carroController` (CarroController):  A instância de `CarroController`.

### Métodos:

*   **`setAluguelView(AluguelView view)`:**
    *   *Descrição:* Define a view de aluguel (`AluguelView`) a ser usada pelo controlador.
    *   *Parâmetros:*
        *   `view` (AluguelView): A view de aluguel.

*   **`cadastarAluguel()`:**
    *   *Descrição:* Cadastra um novo aluguel.  Este é um método *complexo* que envolve várias etapas:
        1.  **Validação:** Verifica se todos os campos obrigatórios na `AluguelView` foram preenchidos.
        2.  **Busca de Entidades:** Busca as entidades `ClienteEntity`, `FuncionarioEntity` e `CarroEntity` correspondentes aos dados inseridos na view (usando os respectivos controladores).
        3.  **Verifica disponibilidade:** Verifica se o carro está disponível.
        4. **Define a disponibilidade:** Define o carro como indisponível.
        5.  **Criação do Objeto `AluguelEntity`:** Cria um novo objeto `AluguelEntity` e preenche seus atributos com os dados da view e das entidades recuperadas.  Calcula o valor total do aluguel.  *Simula* uma data de devolução e KM final (para fins de teste/demonstração). Define o status como "ATIVO".
        6.  **Chamada ao Serviço:** Chama o método `criarAluguel()` da `AluguelService` para persistir o aluguel.
        7. **Chama ao Serviço:** Chama o método `atualizarCarro` do `CarroController` para atualizar a disponibilidade do carro.
        8.  **Limpeza de Campos:** Limpa os campos da `AluguelView` após o cadastro.
        9.  **Tratamento de Exceções:** Captura exceções `IllegalArgumentException`, `SQLException` e `SQLIntegrityConstraintViolationException` e exibe mensagens de erro apropriadas usando `JOptionPane`.  A `SQLIntegrityConstraintViolationException` é tratada especificamente para exibir uma mensagem informando que o cliente não foi encontrado (se a chave estrangeira para cliente for violada).
    *   *Parâmetros:* Nenhum.

*   **`limparCampos()`:**
    *   *Descrição:* (Método privado) Limpa todos os campos da `AluguelView`.
    *   *Parâmetros:* Nenhum.

*   **`buscarAlugueisPorStatus(String status)`:**
    *   *Descrição:* Busca aluguéis por status (usando `AluguelService`).
    *   *Parâmetros:*
        *   `status` (String): O status a ser buscado ("ATIVO", "PENDENTE", etc.).  A string é convertida para maiúsculas antes da busca.
    *   *Retorno:*  Uma lista de `AluguelEntity`.

*   **`iniciarMonitoramento(int diasAtivos, int segundosAtivos, int diasPendentes, int segundosPendentes)`:**
    *   *Descrição:* Inicia o monitoramento dos aluguéis ativos e pendentes. Cria e agenda as tarefas `AluguelMonitoramento` para serem executadas periodicamente em *threads* separadas.  Usa `ScheduledExecutorService` para agendar as tarefas.
    *   *Parâmetros:*
        *   `diasAtivos` (int):  Número de dias (simulados) para o ciclo de verificação dos aluguéis ativos.
        *   `segundosAtivos` (int): Número de segundos (reais) correspondentes aos `diasAtivos`.
        *   `diasPendentes` (int): Número de dias (simulados) para o ciclo de verificação dos aluguéis pendentes.
        *   `segundosPendentes` (int): Número de segundos (reais) correspondentes aos `diasPendentes`.

*   **`pararMonitoramento()`:**
    *   *Descrição:* Para o monitoramento dos aluguéis, desligando os `ScheduledExecutorService`s.
    *   *Parâmetros:* Nenhum.

*   **`setVisualizarAluguelView(VisualizarAluguelView visualizarAluguelView)`:**
    *    *Descrição:* Define a view de aluguel (`VisualizarAluguelView`) a ser usada pelo controlador.
    *   *Parâmetros:*
        *  `visualizarAluguelView`(VisualizarAluguelView): A view.

*    **`getService()`:**
    * *Descrição:* Método que retorna a instância de `AluguelService` associada a esse controlador
    * *Parâmetros:* Nenhum

### Observações:

*   **MVC:** A classe `AluguelController` faz parte da arquitetura Model-View-Controller (MVC).
*   **Dependências:** A classe depende de `AluguelService`, `ClienteController`, `FuncionarioController`, `CarroController`, `AluguelView` e `VisualizarAluguelView`.
*   **Simulação:** O método `cadastrarAluguel()` *simula* a data de devolução e a KM final, usando valores aleatórios.  Em um sistema real, esses valores seriam fornecidos pelo usuário ou calculados com base em outros fatores.
*   **Tratamento de Exceções:** O método `cadastrarAluguel()` trata exceções de forma detalhada, exibindo mensagens de erro específicas para diferentes tipos de erros.
*   **Monitoramento:** Os métodos `iniciarMonitoramento()` e `pararMonitoramento()` gerenciam a execução de tarefas em segundo plano para monitorar os aluguéis.  Isso é feito usando `ScheduledExecutorService` e a classe `AluguelMonitoramento`.  O monitoramento é feito em *threads* separadas para não bloquear a interface gráfica.
*   **Formato de Data:** A classe usa um `DateTimeFormatter` para formatar e analisar datas no formato "dd/MM/yyyy".

# CarroController

Esta classe é o *controller* responsável por intermediar as interações entre as *views* (`CadastrarCarroView`, `VisualizarCarroView`) e a camada de serviço (`CarroService`). Ele lida com as ações do usuário (como clicar no botão "Cadastrar"), obtém os dados da *view*, chama os métodos apropriados do serviço e, se necessário, atualiza a *view* com os resultados.

### Atributos:

*   **`view` (CadastrarCarroView):** Uma referência à *view* de cadastro de carros.  Pode ser `null` se essa *view* não estiver sendo usada.
*   **`service` (CarroService):** Uma instância de `CarroService` para acessar a lógica de negócio relacionada aos carros.
*   **`imageComponent` (ImageComponent):** Um componente para manipulação de imagens (presumivelmente, um componente customizado).
*  **`visualizarCarroView` (VisualizarCarroView):** Uma referência à view de visualização de carros.
*  **`cadastrarCarroView` (CadastrarCarroView)** Uma referência à view de cadastro de carros
*   **`urlFoto` (String):**  A URL da foto do carro (após o upload).

### Construtor:

*   **`CarroController(CarroService service)`:**
    *   *Descrição:* Inicializa a instância de `CarroController` com a instância de `CarroService` e instancia o ImageComponent.
    *   *Parâmetros:*
        *   `service` (CarroService): A instância de `CarroService`.

### Métodos:

*   **`setView(CadastrarCarroView view)`:**
    *   *Descrição:* Define a *view* de cadastro de carros (`CadastrarCarroView`) a ser usada pelo controlador.
    *   *Parâmetros:*
        *   `view` (CadastrarCarroView): A *view* de cadastro.
    * *Retorno:* Nenhum

*   **`CadastrarCarroListener` (Classe Interna Aninhada):**
    *   *Descrição:* Uma classe interna aninhada que implementa `ActionListener`.  É usada como um *listener* para o botão "Cadastrar" na `CadastrarCarroView`.  Quando o botão é clicado, o método `actionPerformed` desta classe chama o método `cadastrarCarro()` do `CarroController`.  Essa é uma forma de encapsular a ação do botão dentro do controlador.
    *   *Atributos:* Nenhum.
    *   *Construtor:* Nenhum (usa o construtor padrão).
    *   *Métodos:*
        *   `actionPerformed(ActionEvent e)`: Chama o método `cadastrarCarro()` do `CarroController`.

*   **`cadastrarCarro()`:**
    *   *Descrição:*  Este é o método principal para cadastrar um novo carro. Ele executa as seguintes etapas:
        1.  **Obtém os Dados:** Obtém os dados do carro da `CadastrarCarroView` usando os métodos *getters* da view (e.g., `cadastrarCarroView.getModelo()`, `cadastrarCarroView.getCor()`, etc.).
        2.  **Cria o Objeto `CarroEntity`:** Cria uma nova instância de `CarroEntity` e preenche seus atributos com os dados obtidos da view.
        3.  **Chama o Serviço:** Chama o método `criarCarro()` da `CarroService` para persistir o carro no banco de dados.
        4. **Chama o Serviço:** Chama o método `salvarFotoCarro` para salvar a foto do carro.
        5.  **Feedback:** Exibe uma mensagem de sucesso usando `JOptionPane`.
        6.  **Limpa os Campos:** Chama o método `limparCampos()` para limpar os campos da view.
        7.  **Tratamento de Exceções:** Captura `IllegalArgumentException` (para erros de validação) e outras exceções, exibindo mensagens de erro apropriadas.
    *   *Parâmetros:* Nenhum.
    *  *Retorno:* Nenhum

*   **`limparCampos()`:**
    *   *Descrição:* (Método privado) Limpa todos os campos da `CadastrarCarroView` usando os métodos *setters* da view.
    *   *Parâmetros:* Nenhum.
      *  *Retorno:* Nenhum
*    **`salvarFotoCarro(File file)`:**
    *   *Descrição:* Salva a foto do carro usando um componente `ImageComponent`.
    *   *Parâmetros:*
        *   `file` (File): O arquivo.
    *   *Retorno:* Nenhum

*  **`setVisualizarCarroView(VisualizarCarroView view)`:**
    *   *Descrição:* Define a view de visualização.
    *   *Parâmetros:*
        *   `view` (VisualizarCarroView): A view.
    * *Retorno:* Nenhum

*    **`setCadastrarCarroView(CadastrarCarroView cadastrarCarroView)`:**
    *    *Descrição:* Define a view de cadastro.
    *   *Parâmetros:*
        *   `cadastrarCarroView` (CadastrarCarroView): A view
    *  *Retorno:* Nenhum

*   **`buscarTodosCarros()`:**
    *   *Descrição:* Busca todos os carros (usando `CarroService`).
    *   *Parâmetros:* Nenhum.
    * *Retorno:* Uma lista de `CarroEntity`

*    **`buscarPorPlaca(String placa)`:**
    *   *Descrição:* Busca carros por placa.
    *   *Parâmetros:*
        *  `placa` (String): A placa.
    * *Retorno:* Um `CarroEntity`.

*   **`atualizarCarro(CarroEntity carro)`:**
    *   *Descrição:* Atualiza os dados do carro.
    *    *Parâmetros:*
        *   `carro`(CarroEntity): O carro.
    * *Retorno:* Nenhum

### Observações:

*   **MVC:** A classe `CarroController` é parte da arquitetura Model-View-Controller (MVC).
*   **Dependências:** A classe depende de `CarroService`, `CadastrarCarroView`, `VisualizarCarroView` e `ImageComponent`.
*   **Tratamento de Exceções:** O método `cadastrarCarro()` trata exceções de forma detalhada, exibindo mensagens de erro.
*   **`ActionListener` Aninhado:** O uso de uma classe interna aninhada (`CadastrarCarroListener`) para lidar com o evento do botão "Cadastrar" é uma forma de encapsular a lógica do *event handler* dentro do controlador. 
* **`ImageComponent`:** A classe usa um `ImageComponent`  para lidar com a imagem do carro.  O método `salvarFotoCarro` usa esse componente para salvar a foto e obter a URL da foto salva.


# ClienteController

Esta classe é o controlador responsável por lidar com as interações entre as views de cliente (`CadastrarClienteView` e `VisualizarClienteView`) e a camada de serviço (`ClienteService`).  Ela recebe as entradas do usuário da view, chama os métodos apropriados na camada de serviço e atualiza a view com os resultados.  Segue o padrão MVC (Model-View-Controller).

### Atributos:

*   **`cadastrarClienteView` (CadastrarClienteView):** Uma referência para a view de cadastro de cliente.  Pode ser `null` se a view de cadastro não estiver sendo usada.
*   **`visualizarClienteView` (VisualizarClienteView):** Uma referência para a view de visualização de clientes. Pode ser `null`.
*   **`service` (ClienteService):** Uma instância de `ClienteService` para acessar a lógica de negócio relacionada a clientes.

### Construtor:

*   **`ClienteController(ClienteService service)`:**
    *   *Descrição:* Inicializa a instância de `ClienteController` com uma instância de `ClienteService`.
    *   *Parâmetros:*
        *   `service` (ClienteService): A instância de `ClienteService`.

### Métodos:

*   **`setCadastroView(CadastrarClienteView cadastrarClienteView)`:**
    *   *Descrição:* Define a view de cadastro de cliente.  Usado para *injeção de dependência* da view.
    *   *Parâmetros:*
        *   `cadastrarClienteView` (CadastrarClienteView): A view de cadastro.

*   **`setVisualizarClienteView(VisualizarClienteView visualizarClienteView)`:**
    *   *Descrição:* Define a view de visualização de clientes. Usado para *injeção de dependência* da view.
    *   *Parâmetros:*
        *   `visualizarClienteView` (VisualizarClienteView): A view de visualização.

*   **`cadastrarCliente()`:**
    *   *Descrição:*  Lida com o processo de cadastro de um novo cliente.
        1.  Obtém os dados do cliente da `cadastrarClienteView` (nome, CPF, CNH, idade, email, telefone).  Remove caracteres não numéricos dos campos CPF, CNH e telefone.
        2.  Cria um novo objeto `ClienteEntity` com os dados obtidos. Define o perfil como "CLIENTE" e a data de cadastro como a data atual.
        3.  Chama o método `criarCliente()` da `ClienteService` para persistir o cliente.
        4.  Exibe uma mensagem de sucesso usando `JOptionPane`.
        5.  Limpa os campos da view usando o método `limparCampos()`.
    *   *Parâmetros:* Nenhum.
    *   *Retorno:* Nenhum

*   **`limparCampos()`:**
    *   *Descrição:* (Método privado) Limpa todos os campos da `cadastrarClienteView`.
    *   *Parâmetros:* Nenhum.
    *   *Retorno:* Nenhum

*   **`buscarTodosClientes()`:**
    *   *Descrição:* Busca todos os clientes.  Simplesmente delega a chamada para o método `buscarTodosClientes()` da `ClienteService`.
    *   *Parâmetros:* Nenhum.
    *   *Retorno:* Uma lista de `ClienteEntity`.

### Observações:

*   **MVC:** A classe `ClienteController` atua como o *controlador* no padrão MVC.  Ela coordena as interações entre a *view* (interface do usuário) e o *model* (representado pela camada de serviço).
*   **Injeção de Dependência:** As views são injetadas no controlador usando os métodos `setCadastroView()` e `setVisualizarClienteView()`.  Isso torna o controlador mais flexível e testável, pois as views podem ser facilmente substituídas por *mocks* durante os testes.
*   **`JOptionPane`:** A classe usa `JOptionPane` para exibir mensagens para o usuário (sucesso ou erro).  Em uma aplicação real, a interação com o usuário seria tratada de forma mais sofisticada pela *view*.
*   **Remoção de Caracteres Não Numéricos:** O método `cadastrarCliente()` remove caracteres não numéricos dos campos CPF, CNH e telefone antes de criar o objeto `ClienteEntity`.
*   **Perfil "CLIENTE":**  O método `cadastrarCliente()` define o perfil do cliente como "CLIENTE" ao criar o objeto `ClienteEntity`.
*   **Data de Cadastro:** A data de cadastro é definida como a data atual (`LocalDate.now()`).
* **`buscarTodosClientes()`:** Este método simplesmente retorna a lista de clientes obtida da camada de serviço, sem realizar nenhuma lógica adicional.  Isso permite que a *view* acesse os dados dos clientes.

# FuncionarioController

Esta classe atua como um controlador no padrão MVC para a funcionalidade de gerenciamento de funcionários. Ela conecta a interface gráfica (`CadastrarFuncionarioView` e `VisualizarFuncionarioView`) com a camada de serviço (`FuncionarioService`), lidando com as interações do usuário, a lógica de apresentação e a delegação de operações para o serviço.

### Atributos:

*   **`viewCadastro` (CadastrarFuncionarioView):** Uma referência para a `CadastrarFuncionarioView`, que é a interface gráfica para cadastro de funcionários.  Pode ser `null`.
*   **`viewVisualiza` (VisualizarFuncionarioView):** Uma referência para a `VisualizarFuncionarioView`, que é a interface gráfica para visualização/listagem de funcionários.  Pode ser `null`.
*   **`service` (FuncionarioService):** Uma instância de `FuncionarioService`, que fornece os métodos para criar, buscar, atualizar e excluir funcionários (a lógica de negócio).

### Construtor:

*   **`FuncionarioController(FuncionarioService funcionarioService)`:**
    *   *Descrição:* Inicializa a instância de `FuncionarioController` com uma instância de `FuncionarioService`.
    *   *Parâmetros:*
        *   `funcionarioService` (FuncionarioService): A instância de `FuncionarioService`.

### Métodos:

*   **`setViewCadastro(CadastrarFuncionarioView viewCadastro)`:**
    *   *Descrição:* Define a `viewCadastro` (interface de cadastro) que o controlador irá gerenciar. Usado para *injeção de dependência*.
    *   *Parâmetros:*
        *   `viewCadastro` (CadastrarFuncionarioView): A instância de `CadastrarFuncionarioView`.

*   **`setViewVisualiza(VisualizarFuncionarioView viewVisualiza)`:**
    *   *Descrição:* Define a `viewVisualiza` (interface de visualização) que o controlador irá gerenciar. Usado para *injeção de dependência*.
    *   *Parâmetros:*
        *   `viewVisualiza` (VisualizarFuncionarioView): A instância de `VisualizarFuncionarioView`.

*   **`cadastrarFuncionario()`:**
    *   *Descrição:* Coordena o processo de cadastro de um funcionário:
        1.  Obtém os dados do funcionário da `viewCadastro` (usando os campos de texto da interface).
        2.  Cria um objeto `FuncionarioEntity`.
        3.  Define o perfil do funcionário como "funcionario".
        4.  Chama o método `criarFuncionario()` da `FuncionarioService` para persistir o funcionário.
        5.  Exibe uma mensagem de sucesso (usando `JOptionPane`).
        6.  Limpa os campos da `viewCadastro`.
    *   *Parâmetros:* Nenhum.
    *   *Exceções:*
        *   `IllegalArgumentException`: Capturada se ocorrerem erros de validação na `FuncionarioService`.
        *   `Exception`: Captura qualquer outra exceção.

*   **`limparCampos()`:**
    *   *Descrição:* (Método privado) Limpa os campos da `viewCadastro`.
    *   *Parâmetros:* Nenhum.

*   **`buscarTodosFuncionarios()`:**
     *   *Descrição:* Busca todos os Funcionários cadastrados.
        *    *Parâmetros:* Nenhum.
        *    *Retorno:* Uma lista contendo todos os funcionários.

### Observações:

*   **Padrão MVC:** A classe segue o padrão MVC.
*   **Injeção de Dependência:** As `view`s são injetadas no controlador através dos métodos `setViewCadastro()` e `setViewVisualiza()`.
*   **Acesso Direto aos Campos da View:** O método `cadastrarFuncionario()` acessa diretamente os campos da `viewCadastro` (ex: `viewCadastro.jtNomeFuncionario.getText()`).  Embora isso funcione, uma abordagem mais robusta seria definir métodos *getters* na `viewCadastro` (como `getNome()`, `getCpf()`, etc.) para encapsular o acesso aos componentes da interface.  Isso tornaria o controlador menos dependente da implementação específica da `view`.
* **`buscarTodosFuncionarios()`:** Este método *retorna* a lista de funcionários.  Isso sugere que ele será usado por outra parte da aplicação (provavelmente a `VisualizarFuncionarioView`) para exibir a lista. O controlador atua como um *intermediário* entre a `view` e o `service`.
* **Duas Views:** O controlador lida com *duas* views: uma para cadastro (`viewCadastro`) e outra para visualização (`viewVisualiza`). Isso é comum em aplicações que têm telas separadas para diferentes operações.
