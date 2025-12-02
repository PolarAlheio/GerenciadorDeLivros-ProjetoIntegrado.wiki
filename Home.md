
# Documentação do Projeto: Gerenciador de Catálogo de Livros

# 📘 Book Catalog Manager — Documentação Oficial

## 1. Visão Geral

O **Book Catalog Manager** é um sistema completo para gerenciamento de livros, composto por:

- Back-end em **FastAPI (Python)**
- Front-end web que consome a API
- Camada de domínio com padrões de projeto
- Importação e exportação em JSON e XML
- Funcionalidade de Undo usando o padrão Memento

O projeto demonstra a aplicação de boas práticas de engenharia de software e desenvolvimento orientado a objetos.

---

## 2. Objetivos

- Gerenciar livros de forma organizada.
- Suportar CRUD completo (Create, Read, Update, Delete).
- Importar e exportar catálogos (JSON e XML).
- Suportar **Undo** das últimas ações (histórico limitado).
- Aplicar os padrões de projeto Strategy, Command e Memento.
- Fornecer documentação clara e profissional via GitHub Wiki.

---

## 3. Arquitetura do Sistema

A estrutura geral do projeto é organizada em camadas:



```
book-catalog/
│
├── app/
│   ├── api/               # Rotas FastAPI (Controllers)
│   ├── domain/            # Regras de negócio (Entities, Services, Patterns)
│   ├── infrastructure/    # Persistência/Factories/Serializers
│   └── main.py            # Inicialização da aplicação FastAPI
│
├── ui/                    # Front-end do catálogo
└── tests/                 # Testes unitários, integração e API
```


### 3.1 Módulos

#### **domain/**  
- `book.py` — entidade Livro  
- `catalog.py` — operações do catálogo  
- `undo_manager.py` — implementação do padrão Memento  
- `services.py` — camada de aplicação (fachada)

#### **infrastructure/**  
- `factories/format_factory.py` — Strategy para import/export  
- Serializadores JSON/XML

#### **api/**  
- `routes_catalog.py` — rotas  
- `dto.py` — DTOs com validação (Pydantic)

---

## 4. Design Patterns Utilizados

### **4.1 Strategy — Import/Export**
Encapsula diferentes algoritmos de serialização:

- JsonSerializer  
- XmlSerializer  
- FormatFactory seleciona o formato correto

Permite adicionar novos formatos sem alterar o core.

---

### **4.2 Command — Operações do Catálogo**
Cada ação (add, update, delete) pode ser encapsulada como comando.

Benefícios:
- Extensibilidade  
- Histórico de ações  
- Integração natural com o Undo

---

### **4.3 Memento — Undo**
Undo é implementado via snapshots do catálogo:

- `UndoManager` guarda até 10 estados anteriores
- Restaurar estado = operação O(1)

---

## 5. Requisitos do Sistema

### **5.1 Requisitos Funcionais**

| Código | Descrição                                                      |
|--------|------------------------------------------------------------------|
| RF01   | Cadastrar livros com título, autor, ISBN, editora e páginas.    |
| RF02   | Atualizar livros existentes.                                    |
| RF03   | Remover livros via ISBN.                                        |
| RF04   | Listar livros e consultar por ISBN.                             |
| RF05   | Importar catálogo (JSON e XML).                                 |
| RF06   | Exportar catálogo (JSON e XML).                                 |
| RF07   | Executar Undo das últimas ações (até 10 estados).               |

---

### **5.2 Requisitos Não Funcionais**

| Código | Descrição                                                          |
|--------|--------------------------------------------------------------------|
| RNF01  | API REST desenvolvida com FastAPI.                                 |
| RNF02  | Front-end deve consumir a API.                                     |
| RNF03  | Uso obrigatório de padrões de projeto (Strategy, Command, Memento).|
| RNF04  | Testes unitários e de integração devem ser implementados.          |
| RNF05  | Documentação utilizando GitHub Wiki.                                |

---

## 6. Rotas da API (FastAPI)

Base: `/catalog`

### 📘 Livros
- **GET /catalog/books** → Lista todos os livros  
- **GET /catalog/books/{isbn}** → Obtém livro específico  
- **POST /catalog/books** → Cria um novo livro  
- **PUT /catalog/books/{isbn}** → Atualiza um livro  
- **DELETE /catalog/books/{isbn}** → Remove um livro  

---

### 📥 Importação
**POST /catalog/import**

Body:
```
{
  "content": "...",
  "format": "json|xml"
}
```
### 📤 Exportação

**POST /catalog/export**

Endpoint responsável por exportar o catálogo atual no formato escolhido.

- URL: `/catalog/export`
- Método: `POST`
- Body (DTO):
  - `format`: string (`"json"` ou `"xml"`)

Exemplo de body (JSON):
{
  "format": "json"
}

Resposta esperada:
- 200 OK, com o conteúdo serializado no campo `content`.
- 400 Bad Request, se o formato informado for inválido.

Exemplo de resposta:
{
  "content": "<conteúdo serializado>"
}

---

### ⏪ Undo

**POST /catalog/undo**

Endpoint responsável por desfazer a última alteração realizada no catálogo.

- URL: `/catalog/undo`
- Método: `POST`
- Body: sem body (apenas a chamada)

Resposta esperada:
- 200 OK, com a lista atual de livros e a contagem de undos restantes.
- 400 Bad Request, se não houver mais ações para desfazer.

Exemplo de resposta:
{
  "books": [ ... ],
  "remaining_undos": 3
}

---

## 7. Diagramas (a adicionar no Wiki)

Sugestões de diagramas a serem anexados como imagens ou links em páginas específicas do Wiki:

- Diagrama de Classes UML
  - Principais classes: Book, Catalog, UndoManager, FormatFactory, Serializers.
- Diagrama de Sequência
  - Fluxo de Undo.
  - Fluxo de Importação.
  - Fluxo de Exportação.
- Diagrama de Arquitetura
  - Visão em camadas (API / Domain / Infrastructure / UI).
  - Opcional: visão hexagonal simplificada.

---

## 8. Plano de Testes

### 8.1 Back-end

#### 8.1.1 Testes Unitários

**Domínio (Catalog, Book)**  
- Verificar criação de livro com dados válidos.  
- Atualizar livro existente.  
- Remover livro via ISBN.  
- Impedir cadastro de ISBN duplicado.  
- Erro ao buscar livro por ISBN inexistente.

**UndoManager (Memento)**  
- Salvar estados do catálogo corretamente.  
- Restaurar estado anterior após chamada de Undo.  
- Não ultrapassar o limite de histórico (10 estados).  
- Erro adequado quando não há ações para desfazer.

**Strategy / Serialização (JSON/XML)**  
- Exportar catálogo para JSON com estrutura esperada.  
- Exportar catálogo para XML com estrutura esperada.  
- Importar a partir de JSON válido.  
- Importar a partir de XML válido.  
- Tratar erros de formato inválido (JSON/XML malformado ou formato não suportado).

---

#### 8.1.2 Testes de Integração (FastAPI)

Escopo: validar o comportamento ponta a ponta da API, integrando rotas, serviços e domínio.

Cenários principais:
- Fluxo CRUD completo:
  - Criar livro (POST /catalog/books).
  - Listar livros (GET /catalog/books).
  - Buscar por ISBN (GET /catalog/books/{isbn}).
  - Atualizar livro (PUT /catalog/books/{isbn}).
  - Remover livro (DELETE /catalog/books/{isbn}).

- Importação:
  - Enviar conteúdo JSON válido em `/catalog/import` e verificar se livros são adicionados ao catálogo.
  - Enviar conteúdo XML válido e verificar comportamento equivalente.
  - Testar formato não suportado e validar erro 400.

- Exportação:
  - Chamar `/catalog/export` com `"json"` e validar o conteúdo retornado.
  - Chamar `/catalog/export` com `"xml"` e validar o conteúdo retornado.
  - Formato inválido → erro 400.

- Undo:
  - Criar/editar/remover livros.
  - Chamar `/catalog/undo` e validar restauração do estado anterior.
  - Testar múltiplos undos em sequência.
  - Tentar desfazer sem histórico → erro 400.

---

#### 8.1.3 Testes de API (Bruno)

Escopo: validar contrato HTTP (status, headers, payload).

Cenários sugeridos:
- Sucesso:
  - CRUD completo.
  - Importação JSON e XML.
  - Exportação JSON e XML.
  - Undo com histórico disponível.

- Erros:
  - ISBN duplicado ao criar livro.
  - ISBN inexistente ao buscar, atualizar ou remover.
  - Body inválido (campos obrigatórios faltando ou tipos errados).
  - Formato inválido em import/export.
  - Undo sem histórico disponível.

Validações:
- Status code (200, 201, 400, 404).  
- Estrutura do JSON de resposta (campos esperados).  
- Mensagens de erro minimamente claras.

---

### 8.2 Front-end

#### 8.2.1 Testes Unitários (FE)

Foco: componentes isolados.

Componentes e cenários:
- Componente de lista de livros:
  - Renderizar corretamente os livros recebidos via props.
  - Exibir mensagem adequada quando não houver livros.

- Formulário de criação/edição:
  - Validar campos obrigatórios (título, autor, ISBN, etc.).
  - Exibir mensagens de erro de validação.
  - Disparar evento/callback correto ao submeter.

- Componentes de feedback:
  - Exibir mensagens de sucesso após operações válidas.
  - Exibir mensagens de erro ao receber erros da API.

---

#### 8.2.2 Testes de Integração (FE + BE)

Foco: interação da UI com a API.

Cenários:
- Criar livro pela interface:
  - Preencher formulário.
  - Enviar.
  - Validar se o novo livro aparece na lista após resposta da API.

- Atualizar livro:
  - Abrir formulário de edição.
  - Alterar dados.
  - Validar se a lista é atualizada com os novos dados.

- Remover livro:
  - Acionar ação de deletar.
  - Validar se o livro some da lista após confirmação da API.

- Importar catálogo:
  - Selecionar arquivo/usar campo de input.
  - Enviar para o back-end.
  - Validar se novos livros aparecem na lista.

- Exportar catálogo:
  - Clicar na ação de exportar.
  - Validar se o download é disparado ou se o conteúdo é exibido conforme a estratégia adotada.

- Undo via UI:
  - Realizar uma sequência de ações (criar/editar/remover).
  - Acionar botão de Undo.
  - Validar se o estado mostrado na UI volta ao estado anterior.

---

#### 8.2.3 Testes Manuais (E2E simples)

Fluxo sugerido para validação ponta a ponta:

1. Abrir a aplicação no navegador.  
2. Criar um novo livro pela UI.  
3. Editar o livro criado.  
4. Remover o livro.  
5. Utilizar Undo para restaurar o livro removido.  
6. Exportar o catálogo (JSON ou XML).  
7. Limpar o catálogo (opcional, via remoções).  
8. Importar o arquivo exportado anteriormente.  
9. Validar se o estado final do catálogo corresponde ao estado esperado.

---

