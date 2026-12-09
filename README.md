<!-- HEADER -->
<img width="100%" alt="Library Management System" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:2563EB,100:7C3AED&height=220&section=header&text=Library%20Management%20System&fontSize=38&fontColor=F8FAFC&animation=fadeIn&fontAlignY=35&desc=Laravel%20%7C%20REST%20API%20%7C%20Library%20Management&descAlignY=55&descSize=17"/>

<div align="center">

![PHP](https://img.shields.io/badge/PHP-8.0.2+-777BB4?style=for-the-badge&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-9-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![Blade](https://img.shields.io/badge/Blade-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![Sanctum](https://img.shields.io/badge/Laravel_Sanctum-3-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-2563EB?style=for-the-badge&logo=swagger&logoColor=white)
![Scribe](https://img.shields.io/badge/Scribe-4.23-7C3AED?style=for-the-badge)
![PHPUnit](https://img.shields.io/badge/PHPUnit-9.5-366488?style=for-the-badge)
![Composer](https://img.shields.io/badge/Composer-885630?style=for-the-badge&logo=composer&logoColor=white)

![Tipo](https://img.shields.io/badge/Projeto-Gestão_Bibliotecária-2563EB?style=flat-square)
![Categoria](https://img.shields.io/badge/Categoria-Full_Stack_%26_API-7C3AED?style=flat-square)
![Arquitetura](https://img.shields.io/badge/Arquitetura-MVC-06B6D4?style=flat-square)
![Autorização](https://img.shields.io/badge/Autorização-RBAC-22C55E?style=flat-square)

</div>

## 📖 Sobre o projeto

O **Library Management System & API** é um sistema desenvolvido com PHP e Laravel, voltado ao gerenciamento de operações bibliotecárias por meio de uma aplicação web administrativa e uma API REST.

A solução contempla módulos relacionados ao gerenciamento de autores, livros, clientes e empréstimos, organizados de acordo com diferentes perfis de acesso.

A área administrativa disponibiliza rotas web para gerenciamento dos registros, enquanto a API permite que clientes autenticados consultem livros, gerenciem empréstimos e atualizem informações de perfil.

O projeto também incorpora recursos de autenticação com Laravel Sanctum, controle de acesso por papéis e ferramentas para documentação de APIs e testes automatizados.

## 🎯 Objetivos

- Desenvolver um sistema de gestão bibliotecária.
- Implementar operações CRUD utilizando Laravel.
- Desenvolver uma API REST integrada à aplicação web.
- Implementar autenticação de usuários.
- Organizar permissões de acordo com os perfis de acesso.
- Trabalhar com entidades e relacionamentos de banco de dados.
- Aplicar o padrão arquitetural MVC.
- Explorar ferramentas de documentação de APIs.
- Estruturar ambientes de desenvolvimento e testes.

## ⚙️ Principais funcionalidades

### Autenticação e autorização

- Autenticação por interface web.
- Endpoint de autenticação via API.
- Integração com Laravel Sanctum.
- Proteção de rotas por middlewares.
- Separação entre perfis administrativos e clientes.
- Controle de acesso baseado em papéis.

### Gerenciamento de autores

- Cadastro de autores.
- Listagem de registros.
- Visualização individual.
- Edição de informações.
- Atualização de registros.
- Exclusão de autores.

### Gerenciamento de livros

- Cadastro de livros.
- Listagem do acervo.
- Visualização individual.
- Edição de informações.
- Atualização de registros.
- Exclusão de livros.
- Disponibilização de consultas por meio da API.

### Gerenciamento de clientes

- Cadastro de clientes.
- Listagem de usuários.
- Visualização de informações individuais.
- Edição de registros.
- Atualização de informações.
- Exclusão de clientes.

### Gerenciamento de empréstimos

- Cadastro de empréstimos.
- Listagem de registros.
- Consulta individual.
- Edição de informações.
- Atualização de empréstimos.
- Exclusão pela área administrativa.
- Disponibilização de operações por meio da API.

### Perfil do cliente

- Atualização de informações de perfil por meio de endpoint autenticado.
- Separação das operações administrativas e das operações destinadas aos clientes.

## 👥 Perfis de acesso

O projeto utiliza uma estrutura de controle de acesso baseada em papéis, também conhecida como Role-Based Access Control (RBAC).

| Funcionalidade | Administrador | Cliente via API |
|---|---|---|
| Autenticação | Sim | Sim |
| Consultar livros | Sim | Sim |
| Gerenciar livros | Sim | Não |
| Gerenciar autores | Sim | Não |
| Gerenciar clientes | Sim | Não |
| Consultar empréstimos | Sim | Sim |
| Criar empréstimos | Sim | Sim |
| Atualizar empréstimos | Sim | Sim |
| Excluir empréstimos | Sim | Não |
| Atualizar perfil pela API | Não previsto | Sim |

As permissões apresentadas correspondem à organização das rotas declaradas no projeto.

### Fluxo de autorização

```mermaid
flowchart TD
    A[Usuário] --> B[Autenticação]
    B --> C[Laravel Sanctum]
    C --> D{Perfil de acesso}
    D -->|Admin| E[Área administrativa web]
    D -->|Client| F[API REST]
    E --> G[Autores]
    E --> H[Livros]
    E --> I[Clientes]
    E --> J[Empréstimos]
    F --> K[Consulta de livros]
    F --> L[Operações de empréstimos]
    F --> M[Atualização de perfil]
```

## 🛠️ Tecnologias utilizadas

### Back-end

| Tecnologia | Aplicação |
|---|---|
| PHP 8.0.2+ | Linguagem principal de programação |
| Laravel 9 | Framework de desenvolvimento web |
| Laravel Sanctum 3 | Autenticação e proteção de rotas |
| Laravel Middleware | Controle de acesso |
| Eloquent ORM | Camada de persistência do Laravel |
| Guzzle HTTP | Cliente HTTP disponível no projeto |
| Laravel Tinker | Ambiente interativo de desenvolvimento |
| Laravel Artisan | Interface de linha de comando |

### Front-end

| Tecnologia | Aplicação |
|---|---|
| Blade | Template engine do Laravel |
| HTML5 | Estruturação das interfaces |
| CSS3 | Estilização |
| JavaScript | Recursos de interatividade |
| Vite | Desenvolvimento e compilação dos recursos front-end |

### API e documentação

| Tecnologia | Aplicação |
|---|---|
| REST API | Comunicação entre aplicações |
| HTTP | Protocolo de comunicação |
| JSON | Formato de intercâmbio de dados |
| Laravel Sanctum | Autenticação de requisições |
| Scribe 4.23 | Geração de documentação de APIs |
| RBAC | Organização das permissões por perfil |

### Banco de dados

- SQL
- Bancos de dados relacionais
- Laravel Migrations
- Laravel Seeders
- Laravel Factories
- Eloquent ORM

### Qualidade de código e testes

| Tecnologia | Finalidade |
|---|---|
| PHPUnit 9.5 | Execução de testes automatizados |
| Laravel Pint | Padronização e formatação de código |
| FakerPHP | Geração de dados fictícios |
| Mockery | Simulação de dependências |
| Laravel Sail | Ambiente de desenvolvimento baseado em Docker |
| Laravel Ignition | Diagnóstico de erros |
| Collision | Apresentação de erros no terminal |

### Ferramentas de desenvolvimento

- Composer
- Node.js
- npm
- Git
- GitHub

## 🏗️ Arquitetura

O projeto segue a estrutura arquitetural MVC (Model-View-Controller) do Laravel, com separação entre rotas web e rotas de API.

Essa organização permite disponibilizar diferentes formas de acesso às funcionalidades do sistema, mantendo os controllers como responsáveis pelo processamento das requisições.

| Camada | Responsabilidade |
|---|---|
| Models | Representação das entidades |
| Views | Apresentação das interfaces administrativas |
| Controllers | Processamento das requisições |
| Web Routes | Definição das rotas da aplicação web |
| API Routes | Definição dos endpoints da API |
| Middleware | Autenticação e autorização |
| Migrations | Estruturação do banco de dados |
| ORM | Comunicação com o banco de dados |
| Scribe | Documentação de APIs |

### Visão geral da arquitetura

```mermaid
flowchart TD
    A[Administrador] --> B[Interface Web]
    C[Cliente] --> D[API REST]

    B --> E[Web Routes]
    D --> F[API Routes]

    E --> G[Middleware]
    F --> G

    G --> H[Laravel Sanctum]
    H --> I[Controle de acesso por papéis]
    I --> J[Controllers]
    J --> K[Models]
    K --> L[Eloquent ORM]
    L --> M[(Banco de dados)]

    J --> N[Views Blade]
    J --> O[Respostas da API]

    F -.-> P[Documentação Scribe]
```

## 🧩 Organização dos controllers

| Controller | Responsabilidade |
|---|---|
| `AuthController` | Autenticação e apresentação da página de login |
| `AuthorController` | Gerenciamento de autores |
| `BookController` | Gerenciamento e consulta de livros |
| `ClientController` | Gerenciamento de clientes |
| `LoanController` | Gerenciamento de empréstimos |
| `ProfileController` | Atualização de informações do perfil |

A separação dos controllers por entidade favorece a organização do código e a manutenção das funcionalidades.

## 📡 Documentação da API REST

Os endpoints da API estão definidos no arquivo `routes/api.php`.

### Autenticação

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/api/login` | Autenticar usuário |

### Livros

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/api/client/books` | Listar livros |
| GET | `/api/client/books/{book}` | Consultar livro específico |

### Empréstimos

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/api/client/loans` | Listar empréstimos |
| GET | `/api/client/loans/{loan}` | Consultar empréstimo específico |
| POST | `/api/client/loans` | Criar empréstimo |
| PUT | `/api/client/loans/{loan}` | Atualizar empréstimo |

### Perfil

| Método | Endpoint | Descrição |
|---|---|---|
| PUT | `/api/client/profile/{user}` | Atualizar perfil |

### Resumo dos endpoints ativos

| Método HTTP | Quantidade |
|---|---:|
| GET | 4 |
| POST | 2 |
| PUT | 2 |
| DELETE | 0 |
| **Total** | **8** |

Os endpoints destinados aos clientes são protegidos pelos middlewares `auth:sanctum` e `role:client`.

> As rotas administrativas presentes no arquivo `api.php` encontram-se comentadas na implementação atual. As operações administrativas estão organizadas nas rotas web e não são contabilizadas como endpoints ativos da API.

## 🌐 Rotas administrativas

A área administrativa utiliza rotas web protegidas pelos middlewares `auth:sanctum` e `role:admin`.

### Autores

| Método | Rota | Operação |
|---|---|---|
| GET | `/admin/authors` | Listar |
| GET | `/admin/authors-show/{author}` | Visualizar |
| GET | `/admin/authors-create` | Formulário de cadastro |
| POST | `/admin/authors-store` | Salvar |
| GET | `/admin/authors/edit/{author}` | Formulário de edição |
| POST | `/admin/authors-update/{author}` | Atualizar |
| POST | `/admin/authors/delete/{author}` | Excluir |

### Livros

| Método | Rota | Operação |
|---|---|---|
| GET | `/admin/books` | Listar |
| GET | `/admin/books-show/{book}` | Visualizar |
| GET | `/admin/books-create` | Formulário de cadastro |
| POST | `/admin/books-store` | Salvar |
| GET | `/admin/books/edit/{book}` | Formulário de edição |
| POST | `/admin/books-update/{book}` | Atualizar |
| POST | `/admin/books/delete/{book}` | Excluir |

### Clientes

| Método | Rota | Operação |
|---|---|---|
| GET | `/admin/clients` | Listar |
| GET | `/admin/clients-show/{user}` | Visualizar |
| GET | `/admin/clients-create` | Formulário de cadastro |
| POST | `/admin/clients-store` | Salvar |
| GET | `/admin/clients/edit/{user}` | Formulário de edição |
| POST | `/admin/clients-update/{user}` | Atualizar |
| POST | `/admin/clients/delete/{user}` | Excluir |

### Empréstimos

| Método | Rota | Operação |
|---|---|---|
| GET | `/admin/loans` | Listar |
| GET | `/admin/loans-show/{loan}` | Visualizar |
| GET | `/admin/loans-create` | Formulário de cadastro |
| POST | `/admin/loans-store` | Salvar |
| GET | `/admin/loans/edit/{loan}` | Formulário de edição |
| POST | `/admin/loans-update/{loan}` | Atualizar |
| POST | `/admin/loans/delete/{loan}` | Excluir |

A aplicação possui 28 rotas administrativas declaradas, distribuídas entre os quatro módulos principais.

## 🔐 Segurança e controle de acesso

O projeto utiliza Laravel Sanctum em conjunto com middlewares de autorização para restringir o acesso às funcionalidades.

### Recursos aplicados

- Autenticação de usuários.
- Proteção de rotas.
- Separação de perfis de acesso.
- Middleware de autenticação.
- Middleware de autorização por papel.
- Restrição de operações administrativas.
- Separação entre rotas públicas e protegidas.

### Organização dos middlewares

| Middleware | Responsabilidade |
|---|---|
| `auth:sanctum` | Exigir autenticação |
| `role:admin` | Restringir acesso ao perfil administrativo |
| `role:client` | Restringir acesso ao perfil de cliente |

A estrutura de autorização permite organizar as funcionalidades de acordo com as responsabilidades de cada perfil.

## 📑 Documentação com Scribe

O projeto possui integração com o Scribe, ferramenta voltada à geração de documentação de APIs desenvolvidas com Laravel.

A documentação facilita a compreensão dos endpoints e pode disponibilizar informações como:

- Métodos HTTP.
- URLs dos endpoints.
- Parâmetros de requisição.
- Exemplos de payloads.
- Exemplos de respostas.
- Requisitos de autenticação.
- Organização dos endpoints por contexto.

### Geração da documentação

Após configurar o ambiente e instalar as dependências, a documentação pode ser gerada utilizando:

```bash
php artisan scribe:generate
```

A localização da documentação gerada depende das configurações definidas no projeto.

## 📂 Estrutura do projeto

```text
biblioteca/
├── .scribe/
├── app/
│   ├── Http/
│   │   └── Controllers/
│   └── Models/
├── bootstrap/
├── config/
├── database/
│   ├── factories/
│   ├── migrations/
│   └── seeders/
├── lang/
├── public/
├── resources/
│   └── views/
├── routes/
│   ├── api.php
│   └── web.php
├── storage/
├── tests/
├── .editorconfig
├── .env.example
├── .env.testing
├── .gitattributes
├── .gitignore
├── artisan
├── composer.json
├── composer.lock
├── package.json
├── package-lock.json
├── phpunit.xml
├── vite.config.js
└── README.md
```

## 💡 Diferenciais técnicos

- Desenvolvimento de uma aplicação web integrada a uma API REST.
- Separação entre rotas web e endpoints de API.
- Implementação de operações CRUD.
- Organização dos controllers por entidade.
- Autenticação com Laravel Sanctum.
- Controle de acesso baseado em papéis.
- Gerenciamento de diferentes perfis de usuários.
- Organização das operações bibliotecárias.
- Utilização de rotas nomeadas.
- Integração com ferramentas de documentação de APIs.
- Configuração de ambiente específico para testes.
- Gerenciamento de dependências com Composer e npm.
- Versionamento de código com Git.

## 📚 Conhecimentos aplicados

O desenvolvimento deste projeto possibilitou a aplicação e o aprofundamento de conhecimentos em:

- PHP e Laravel.
- Desenvolvimento Full Stack.
- Desenvolvimento back-end.
- Arquitetura MVC.
- Desenvolvimento de APIs REST.
- Protocolo HTTP.
- Operações CRUD.
- Autenticação e autorização.
- Laravel Sanctum.
- Role-Based Access Control.
- Middlewares.
- Bancos de dados relacionais.
- Persistência de dados.
- Eloquent ORM.
- Documentação de APIs.
- Organização de regras de negócio.
- Configuração de ambientes de testes.
- Versionamento de código.

## 🚀 Execução local

### Pré-requisitos

- PHP 8.0.2 ou versão compatível
- Composer
- Banco de dados compatível com Laravel
- Node.js e npm
- Git

### Clonagem do repositório

```bash
git clone https://github.com/fernandalarocca/biblioteca.git
cd biblioteca
```

### Instalação das dependências

```bash
composer install
npm ci
```

### Configuração do ambiente

Crie o arquivo `.env` a partir do arquivo `.env.example`.

Linux e macOS:

```bash
cp .env.example .env
```

Windows PowerShell:

```powershell
Copy-Item .env.example .env
```

Gere a chave da aplicação:

```bash
php artisan key:generate
```

Configure as credenciais de um banco de dados local no arquivo `.env`.

### Configuração do banco de dados

```bash
php artisan migrate
```

Caso os seeders disponíveis sejam adequados ao ambiente de desenvolvimento, execute:

```bash
php artisan db:seed
```

### Compilação dos recursos front-end

```bash
npm run build
```

### Inicialização da aplicação

```bash
php artisan serve
```

A aplicação poderá ser acessada em:

```text
http://localhost:8000
```

A URL base da API será:

```text
http://localhost:8000/api
```

Durante o desenvolvimento, também é possível executar o Vite em outro terminal:

```bash
npm run dev
```

## 🧪 Qualidade de código e testes

O projeto possui uma estrutura dedicada a testes automatizados, incluindo o arquivo `phpunit.xml` e configurações específicas de ambiente no `.env.testing`.

### Execução de testes

```bash
php artisan test
```

### Execução com PHPUnit

```bash
vendor/bin/phpunit
```

### Verificação de formatação

```bash
vendor/bin/pint --test
```

### Formatação de código

```bash
vendor/bin/pint
```

### Consulta das rotas

```bash
php artisan route:list
```

### Consulta dos endpoints da API

```bash
php artisan route:list --path=api
```

> Antes de executar os testes, configure um banco de dados exclusivo para essa finalidade, evitando alterações em ambientes com informações reais.

## 🔮 Possibilidades de evolução

- Padronização das rotas administrativas conforme as convenções RESTful.
- Utilização de Resource Routes.
- Implementação de Form Requests.
- Utilização de API Resources.
- Padronização das respostas JSON.
- Versionamento da API.
- Implementação de Policies e Gates.
- Revisão das permissões sobre registros individuais.
- Implementação de filtros e paginação.
- Aprimoramento das regras de empréstimo.
- Controle de disponibilidade do acervo.
- Implementação de indicadores administrativos.
- Ampliação da cobertura de testes automatizados.
- Aprimoramento da documentação com Scribe.
- Implementação de logs de auditoria.
- Atualização das dependências.
- Containerização com Docker.
- Integração contínua com GitHub Actions.

## 📌 Contexto do projeto

O Library Management System & API representa uma experiência prática de desenvolvimento de sistemas utilizando PHP e Laravel, reunindo funcionalidades administrativas e recursos de integração por meio de uma API REST.

O projeto contribuiu para a consolidação de conhecimentos relacionados à arquitetura de aplicações web, gerenciamento de dados, autenticação, autorização e documentação técnica.

A separação entre a interface administrativa e os endpoints destinados aos clientes permite explorar diferentes formas de disponibilizar funcionalidades dentro de uma mesma aplicação.

## 👩‍💻 Autora

**Fernanda Larocca**

Desenvolvedora de Software | Analista de Sistemas

[![GitHub](https://img.shields.io/badge/GitHub-0F172A?style=for-the-badge&logo=github&logoColor=white)](https://github.com/fernandalarocca)
[![Portfólio](https://img.shields.io/badge/Portfólio-2563EB?style=for-the-badge&logo=vercel&logoColor=white)](https://portfolio-nu-steel-35.vercel.app/)

---

<div align="center">

  <sub>Desenvolvido por Fernanda Larocca.</sub>

  <br/>

  <sub>PHP • Laravel • REST API • Sanctum • RBAC • Scribe • PHPUnit</sub>

</div>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0F172A,50:2563EB,100:7C3AED&height=120&section=footer"/>
