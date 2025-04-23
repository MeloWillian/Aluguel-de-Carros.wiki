# Detalhando a Aplicação: Sistema de Controle de Aluguel de Carros
Este projeto é um sistema de aluguel de carros desenvolvido em Java, utilizando o padrão MVC, acesso a banco de dados H2 e um simulador de tempo baseado em threads.

## Estruturação de Projeto
 

```
Projeto-POO/
│── src/
│   ├── main/java/
│   │   ├── br/edu/ifpb/aluguel_carros/  # Pacote principal
│   │   │   ├── controller/       # Lógica de controle
│   │   │   ├── database/         # Configuração do Banco de Dados
│   │   │   ├── model/
│   │   │   │   ├── dao/          # Classes DAO (Data Access Object)
│   │   │   │   ├── entities/     # Entidades do sistema
│   │   │   │   ├── service/      # Regras de Negócio
│   │   │   ├── time_accelerator/ # Simulação de tempo no sistema
│   │   │   ├── view/             # Interface gráfica (Java Swing)
│   │   │   ├── App.java          # Classe principal do projeto
│   ├── resources/                # Recursos auxiliares
│   ├── test/                     # Testes automatizados
│── .gitignore                     # Arquivo de controle do Git
│── LICENSE                        # Licença do projeto
│── pom.xml                        # Gerenciamento de dependências (Maven)
│── README.md                      # Instruções do projeto
```

### Pacote Principal
O pacote raiz do projeto é `br.edu.ifpb.aluguel_carros`, onde todo o código-fonte está organizado dentro das subpastas MVC e outras funcionalidades auxiliares:

- `controller/`: Gerencia as interações entre o modelo e a visão.
- `database/`: Contém classes para configuração e conexão com o banco de dados.
- `model/`: Responsável pela camada de dados e lógica de negócio:
  - `dao/`: Implementação dos métodos de acesso ao banco de dados.
  - `entities/`: Classes que representam as tabelas do banco de dados.
  - `service/`: Contém regras de negócio.
- `time_accelerator/`: Implementação de uma funcionalidade para manipulação e simulação de tempo no sistema.
- `view/`: Implementação da interface gráfica usando **Java Swing**.
- `App.java`: Classe principal que inicia o sistema.

### Pastas e Responsabilidades

- **controller/** → Contém classes responsáveis por gerenciar as interações entre o modelo e a visão.
- **database/** → Define a configuração e conexão com o banco de dados.
- **model/** → Inclui as classes relacionadas aos dados do sistema:
  - **dao/** → Implementações das operações de banco de dados.
  - **entities/** → Classes que representam as tabelas do banco de dados.
  - **service/** → Lógica de negócio do sistema.
- **time_accelerator/** → Pacote responsável por funcionalidades de manipulação de tempo no sistema.
- **view/** → Interface gráfica construída em Java Swing para interação com o usuário.
- **resources/** → Contém arquivos auxiliares como scripts SQL e banco de dados local.
- **test/** → Diretório destinado aos testes automatizados do projeto.
- **pom.xml** → Arquivo de configuração do Maven para gerenciamento de dependências.
- **README.md** → Contém informações gerais e instruções de uso do projeto.
- **LICENSE** → Arquivo que define os termos de uso e distribuição do projeto.
- **.gitignore** → Define arquivos e diretórios a serem ignorados pelo Git.

## Diagrama de Classes: Sistema de Aluguel de Carros

Este diagrama de classes UML representa a estrutura parcial do nosso sistema de aluguel de carros. Ele mostra as classes, seus atributos e métodos, e como elas se relacionam.

![IMG_5790](https://github.com/user-attachments/assets/513839d3-c93e-460e-a3ca-00ab0665db91)
