# Task Manager RESTful — API de gerenciamento de tarefas

API REST simples para gerenciamento de tarefas, desenvolvida com Java e Spring Boot. O projeto implementa operações de criação, consulta, atualização e exclusão de tarefas, com persistência relacional via Spring Data JPA e MySQL.

## Demonstração

<!-- MÍDIA:
- inserir aqui uma captura do Postman/Insomnia com os endpoints principais em docs/media/task-manager-api.png.
- inserir aqui um GIF ou vídeo curto em docs/media/task-manager-demo.gif mostrando criação, listagem, consulta, atualização e exclusão de uma tarefa.
Depois de enviar os arquivos para docs/media/, remova somente os delimitadores HTML que envolvem a galeria abaixo para exibi-la.
-->
<!--
<p align="center">
  <img src="docs/media/task-manager-api.png" alt="Endpoints da API Task Manager" width="340">
  <img src="docs/media/task-manager-demo.gif" alt="Demonstração da API Task Manager" width="340">
</p>
-->

## Tecnologias

- **Java 17**
- **Spring Boot 3.5.4**
- **Spring Web** — criação dos endpoints HTTP
- **Spring Data JPA / Hibernate** — persistência e mapeamento objeto-relacional
- **MySQL** — banco de dados relacional
- **Lombok** — redução de código repetitivo no modelo
- **Maven** — gerenciamento de dependências e build
- **JUnit / Spring Boot Test** — infraestrutura de testes

## Funcionalidades

- Criar uma tarefa.
- Criar várias tarefas em lote.
- Listar todas as tarefas.
- Consultar uma tarefa pelo identificador.
- Atualizar uma tarefa existente.
- Excluir uma tarefa existente.

## Interface da API

Base local: `http://localhost:8080/tarefas`

| Método | Endpoint | Descrição | Resposta esperada |
|---|---|---|---|
| POST | `/tarefas` | Cria uma tarefa | 200 |
| POST | `/tarefas/lote` | Cria tarefas em lote | 201 |
| GET | `/tarefas` | Lista todas as tarefas | 200 |
| GET | `/tarefas/{id}` | Consulta por ID | 200 ou 404 |
| PUT | `/tarefas/{id}` | Atualiza uma tarefa | 200 ou 404 |
| DELETE | `/tarefas/{id}` | Exclui uma tarefa | 204 ou 404 |

### Exemplo de dados enviados

```json
{
  "nome": "Revisar documentação",
  "dataEntrega": "2026-12-10",
  "responsavel": "Pietro"
}
```

O modelo `Tarefa` utiliza os campos `id`, `nome`, `dataEntrega` e `responsavel`. O identificador é gerado pelo banco por meio de `GenerationType.IDENTITY`.

## Organização do código

```text
src/
├── main/
│   ├── java/com/project/task_manager/
│   │   ├── Controller/       # Endpoints REST
│   │   ├── Model/            # Entidade JPA Tarefa
│   │   ├── repository/       # Repositório Spring Data JPA
│   │   └── TaskManagerApplication.java
│   └── resources/
│       └── application.properties
└── test/
    └── java/                # Testes automatizados
```

O controller delega a persistência ao `TarefaRepository`, que estende `JpaRepository`. O Hibernate realiza o mapeamento da entidade para a tabela `tarefas`.

## Configuração local

Requisitos:

- JDK 17.
- MySQL em execução.
- Maven (ou Maven Wrapper incluído no repositório).

Crie um banco de dados local ou ajuste a URL em `src/main/resources/application.properties`. A configuração atual utiliza o banco `bd_trabalho_backend_pietro` em `localhost:3306`.

**Atenção:** o arquivo de configuração atual contém usuário e senha de exemplo diretamente no código. Esses valores são apenas para desenvolvimento local; substitua-os por credenciais locais e não publique senhas reais no repositório.

## Execução

Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

Linux/macOS:

```bash
./mvnw spring-boot:run
```

Para executar os testes:

```bash
./mvnw test
```

No Windows, run .\mvnw.cmd test.

## Testes e limitações atuais

O repositório possui um teste de inicialização do contexto Spring. Ainda não há uma suíte de testes de integração que valide todos os endpoints, cenários de erro ou persistência com banco de teste.

Também não estão implementados, no estado atual do código, autenticação/autorização, validação de entrada com Bean Validation, paginação da listagem ou tratamento centralizado de erros. Esses pontos são oportunidades concretas de evolução, não funcionalidades existentes.

## Documentação adicional

- [Documentação da API no Postman](https://documenter.getpostman.com/view/40435549/2sB3BKDSz7)
