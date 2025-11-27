
# Documentação do Projeto: Gerenciador de Catálogo de Livros

## 1. Descrição geral do projeto
Aplicação para gerenciamento de um catálogo de livros desenvolvida em Python.  
Permite importar, exportar e editar registros do catálogo.

---

## 2. Objetivos do projeto
- Gerenciar livros de forma organizada.
- Permitir importação/exportação em JSON e XML.
- Suporte à função "desfazer" com histórico de até 10 estados.
- Aplicar padrões de projeto na implementação.
- Organizar o código e documentação conforme boas práticas de engenharia de software.

---

## 3. Módulos do sistema
- **main.py**: ponto de entrada da aplicação.
- **models/**: contém as classes do sistema (Livro, Catálogo, etc.).
- **utils/**: funções auxiliares.
- **commands/**: implementação de comandos especiais (desfazer/refazer).

---

## 4. Descrição de cada módulo
### 4.1 main.py
- Inicializa o sistema.
- Carrega os dados do catálogo.
- Gerencia interação com o usuário.

### 4.2 models/
- **Livro**: representa um livro com título, autor, ISBN, editora e número de páginas.  
- **Catálogo**: gerencia a coleção de livros, adicionando, removendo ou editando registros.

### 4.3 utils/
- Funções de leitura/escrita de arquivos JSON e XML.  
- Funções auxiliares de validação de dados.

### 4.4 commands/
- Implementa a função de desfazer/refazer ações realizadas no catálogo.  
- Mantém histórico de até 10 estados anteriores.

---

## 5. Levantamento de requisitos
- Importação/exportação de catálogos (JSON e XML).  
- Cadastro, edição e exclusão de livros.  
- Função desfazer/refazer com histórico de 10 estados.  
- Interface de interação (terminal, web ou GUI).  
- Aplicação de ao menos 3 padrões de projeto diferentes.  

> Obs: os requisitos podem ser detalhados em tópicos ou tabela à medida que forem definidos.

---

## 6. Cronograma e backlog
- Planejamento inicial do projeto, dividido em tarefas.  
- Histórico de execução (backlog) mostrando prioridades, responsáveis e status.  
- Pode ser mantido em Markdown ou integrado a ferramentas como Trello/GitHub Projects.

---

## 7. Diagramas e arquitetura
- Diagrama de classes UML dos módulos principais.  
- Diagrama de fluxo ou sequência das operações críticas.  
- Esquema de organização do projeto (pastas e dependências).

---

## 8. Estratégia de testes

Plano de Testes
Objetivo

Validar que o back-end (book-catalog-ms) e o front-end funcionam corretamente, atendendo aos requisitos do catálogo de livros: CRUD, importação/exportação, e desfazer ações (Undo).

1. Back-end
1.1. Testes Unitários

Foco: garantir que a lógica interna funciona de forma isolada.

Domínio (Catalog, Book)
Criar, atualizar, remover e listar livros corretamente.
Tratar ISBN duplicado e inexistente.

UndoManager / Memento
Registrar estados, desfazer ações, lidar com histórico vazio.

FormatFactory / JSON / XML
Importar e exportar catálogo em JSON e XML.
Tratar erros de formato inválido.

1.2. Testes de Integração

Foco: FastAPI funcionando com a lógica de negócio.

CRUD completo via HTTP
POST, GET, PUT, DELETE funcionando ponta a ponta.

Import / Export
Importar JSON/XML → Catálogo atualizado.
Exportar JSON/XML → Conteúdo gerado corretamente.

Undo
Criar/editar/deletar → chamar /undo → estado anterior restaurado.

1.3. Testes de API (Bruno)

Foco: validar contrato, status codes e payloads.

Requisições básicas para CRUD.

Importação e exportação (JSON e XML).

Undo (fluxo normal e histórico esgotado).

Cenários de erro (ISBN inexistente, payload inválido, duplicado etc.).

2. Front-end
2.1. Testes Unitários

Foco: componentes funcionam isolados.

Lista de livros renderizando corretamente.

Formulário de criação/edição validando campos.

Exibição de erros e mensagens de sucesso.

2.2. Testes de Integração

Foco: FE conversando com BE.

Criar livro → atualizar lista.

Atualizar livro → refletir na UI.

Excluir livro → remover da UI.

Importar arquivo → mostrar novos livros.

Exportar catálogo → gerar arquivo.

Usar Undo pela interface.

2.3. Testes Manuais (E2E simples)

Fluxo completo:
Criar → editar → excluir → desfazer → exportar → importar → validar estado final.

3. Ferramentas

pytest (unit e integração no back-end)

Bruno para testes de API

Framework de teste do front


---

## 9. Controle de versão
- Toda alteração no código e documentação será registrada no GitHub.  
- Permite rastrear mudanças, colaborar entre integrantes e manter histórico confiável.

---

## 10. Referências
- Linguagem Python 3.x.  
- Material da disciplina de POO II e Projeto Integrado.  
- Documentação de padrões de projeto aplicados.