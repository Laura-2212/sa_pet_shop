# Documentação de Requsitos de Software (DRS / SDR) - App PetShop

**Padrão de Refência:** ISO/IEC/IEEE 29148:2018

**Versão:** 1.0

---

## 1. Introdução

### 1.1 Finalidade

Este documento especifica os requisitos e a arquitetura do aplicativo móvel de Gerenciamento de Consultas de PetShop. O sistema utiliza o framework Flutter para a interface de usuário e lógica de controle, e o banco de dados SQLite para persistência local de dados.

### 1.2 Escopo do Sistema

O aplicativo destina-se a atendentes e gestores de PetShops. Ele permite o cadastro local de animais de estimação (pets), o registro de seus respectivos donos e o agendamento/histórico de consultas e serviços médicos ou de estética (banho, tosa, consultas veterinárias).

* **O que está no escopo:** Cadastro offline, persistência em banco relacional local (SQLite), validação de formulários, visualização de histórico de consultas por pet.
* **O que está fora de escopo:** Autenticação de usuários (login), sincronização em nuvem (Cloud API), notificações *push* em tempo real e gateway de pagamento.

--

## 2. Descrição Geral

### 2.1 Perspectiva do Produto

O produto opera de forma autônoma (*standalone*) em dispositivos móveis (Android/iOS), sem dependência de servidores externos para o seu funcionamento principal. A arquitetura segue o padrão de responsabilidade segregada em camadas (UI, Controllers, Models, Data Access).

### 2.2 Funções do Produto

* Manter registro de Pets (CRUD).
* Agendar Consultas/Serviços vinculados a um Pet específico.
* Listar Pets cadastrados e filtrar consultas por animal.

### 2.3 Classes e Características dos Usuários

* **Atendente/Veterinário do PetShop:** Usuário com nível básico/intermediário de instrução digital que necessita de agilidade no cadastro de dados à beira-leito ou no balcão de atendimento.

---

## 3. Requistos do Sistema

### 3.1 Requisitos Funcionais (RF)

| Identificador | Requisito | Descrição | Prioridade |
| --- | --- | --- | --- |
| **RF-001** | Cadastrar Pet | O sistema deve permitir a inserção de um novo pet contendo: nome, raça, nome do dono e telefone do dono. | Essencial |
| **RF-002** | Listar Pets | A tela inicial do sistema deve exibir uma listagem de todos os pets armazenados em ordem alfabética. | Essencial |
| **RF-003** | Visualizar Detalhes | O sistema deve exibir o perfil detalhado do Pet selecionado, incluindo a lista cronológica de suas consultas. | Essencial |
| **RF-004** | Agendar Consulta | O sistema deve permitir o agendamento de uma consulta vinculada a um pet, informando: tipo de serviço, data/hora e observações. | Essencial |
| **RF-005** | Persistência Local | O sistema deve salvar todas as alterações de forma permanente no banco de dados SQLite interno do aparelho. | Essencial |



### 3.2 Requisitos Não-Funcionais (RNF)

| Identificador | Requisito | Descrição | Categoria |
| --- | --- | --- | --- |
| **RNF-001** | Portabilidade | O aplicativo deve rodar em sistemas operacionais Android (versão 8.0 ou superior) e iOS (versão 13 ou superior). | Portabilidade |
| **RNF-002** | Desempenho | O tempo de carregamento da lista de pets e consultas locais não deve exceder 2 segundos. | Eficiência |
| **RNF-003** | Disponibilidade | O aplicativo deve funcionar 100% do tempo em modo offline, sem exigir conexão com a internet. | Confiabilidade |
| **RNF-004** | Arquitetura | O código-fonte deve respeitar a separação em camadas (`lib/models`, `lib/controllers`, `lib/database`, `lib/screens`). | Manutenibilidade |

---

## 4. Diagramas de Engenharia de Software

### 4.1 Diagrama de Casos de Uso

Mostra o Comportamento do sistema na perspectiva do usuário (Atendente/Veterinário)

```mermaid

graph LR

    Usuario[Atendent do PetShop]
    Usuario --> UC1[RF-001: Cadastrar Pet]
    Usuario --> UC2[RF-002: Lista Pet]
    Usuario --> UC3[RF-003: Ver Detalhes Pet]
    Usuario --> UC4[RF-004: Agendar Consultas Pet]

    UC3 --> |Include| UC5[Visualizar Histórico de Consultas]

```

### 4.2 Diagrama de Classes

Demonstra as entidades do sistema, seus atributos, métodos e o relacionamento entre as classes

```mermaid
classDiagram
    class Pet{
        +int id
        +String nome
        +String raca
        +String nomeDono
        +String telefone
        +toMap() Map
        +fromMap(Map) Pet
    }

    class Consulta{
        +int id
        +int petId
        +String tipoServico
        +String dataHora
        +String observacoes
        +toMap() Map
        +fromMap(Map) Consulta
    }

    Pet "1" --> "0..*" Consulta : possui

```

    ### 4.3 Diagram de Fluxo (Agendamento de Consulta)

    Ilustra o fluxo que o usuário percorre, para realizar uma atividade no software

    ```mermaid

graph TD
    A([Início: Tela de Detalhes do Pet]) --> B[Clicar em 'Agendar Consulta']
    B --> C[Abrir Tela AddConsultaScreen]
    C --> D[Preencher: Serviço, Data/Hora e Obs]
    D --> E{Campos Obrigatórios Preenchidos?}
    E -- Não --> F[Exibir Alerta/Erro na Tela]
    F --> D
    E -- Sim --> G[Acionar ConsultaController.salvar()]
    G --> H[Chamar DatabaseHelper.insertConsulta]
    H --> I[Gravar registro na tabela 'consultas' do SQLite]
    I --> J[Exibir Mensagem de Sucesso]
    J --> K[Retornar para a Tela do Pet Atualizada]
    K --> L([Fim])

```

---

## 5. Análise de Risco

| ID        | Risco                                                                                            | Impacto | Probabilidade | Mitigação                                                                                                          |
| --------- | ------------------------------------------------------------------------------------------------ | ------- | ------------- | ------------------------------------------------------------------------------------------------------------------ |
| **R-001** | Perda de dados devido à desinstalação do aplicativo ou limpeza do armazenamento do dispositivo.  | Alto    | Média         | Informar ao usuário que os dados são armazenados localmente e serão removidos caso o aplicativo seja desinstalado. |
| **R-002** | Corrupção do banco de dados SQLite causada por falhas inesperadas do dispositivo.                | Médio   | Baixa         | Implementar tratamento de exceções e validação das operações de escrita e leitura.                                 |
| **R-003** | Inserção de dados inválidos pelo usuário (telefone incorreto, campos vazios ou datas inválidas). | Médio   | Alta          | Aplicar validações obrigatórias nos formulários antes de salvar os registros.                                      |
| **R-004** | Lentidão na listagem de registros caso o volume de dados aumente significativamente.             | Médio   | Baixa         | Utilizar consultas otimizadas e índices apropriados no banco SQLite.                                               |
| **R-005** | Incompatibilidade com versões antigas dos sistemas operacionais móveis.                          | Médio   | Baixa         | Respeitar os requisitos mínimos definidos nos RNFs e realizar testes em diferentes versões suportadas.             |
| **R-006** | Encerramento inesperado do aplicativo durante o cadastro de informações.                         | Baixo   | Média         | Salvar os dados somente após validação completa e confirmação da operação.                                         |

---

## 6. Controle de Versões

### Histórico de Versões

| Versão  | Data                 | Autor                     | Alterações                         Laura                                                                                                 |
| ------- | -------------------- | ------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **1.0** | Junho/2026           | Equipe de Desenvolvimento | Criação inicial do Documento de Requisitos de Software (DRS), incluindo requisitos funcionais, não funcionais e diagramas do sistema. |
| **1.1** | Futuras Atualizações | Equipe de Desenvolvimento | Inclusão de melhorias, correções e novos requisitos conforme evolução do projeto.                                                     |

### Histórico de Aprovação

| Responsável               | Função              | Status   | Data       |
| ------------------------- | ------------------- | -------- | ---------- |
| Equipe de Desenvolvimento | Desenvolvimento     | Aprovado | Junho/2026 |
| Professor/Orientador      | Validação Acadêmica | Pendente | -          |

---

### Próximas Versões Previstas

| Versão  | Melhoria Prevista                                               |
| ------- | --------------------------------------------------------------- |
| **1.1** | Edição e exclusão de consultas agendadas.                       |
| **1.2** | Pesquisa e filtros avançados para pets cadastrados.             |
| **1.3** | Exportação de histórico de consultas em PDF.                    |
| **2.0** | Sincronização com banco de dados em nuvem e múltiplos usuários. |
