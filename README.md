<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8A2BE2,100:DA70D6&height=170&section=header&text=Gerenciador%20de%20Tarefas%20%F0%9F%93%9D&fontSize=38&fontColor=ffffff&animation=fadeIn&fontAlignY=38" width="100%" alt="Gerenciador de Tarefas 📝" />

### Uma API para organizar a rotina.

<img src="https://img.shields.io/badge/C%23-8A2BE2?style=for-the-badge&logo=sharp&logoColor=white" alt="C#" /> <img src="https://img.shields.io/badge/.NET-5C2D91?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET" /> <img src="https://img.shields.io/badge/Entity%20Framework-5C2D91?style=for-the-badge&logo=dotnet&logoColor=white" alt="Entity Framework" /> <img src="https://img.shields.io/badge/MySQL-4169E1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" /> <img src="https://img.shields.io/badge/Swagger-222222?style=for-the-badge&logo=swagger&logoColor=white" alt="Swagger" /> <img src="https://img.shields.io/badge/DIO-8A2BE2?style=for-the-badge" alt="DIO" />

</div>

## 📖 Sobre o projeto

Uma API RESTful desenvolvida em .NET para a trilha **DIO - API e Entity Framework**. Este projeto é um sistema simples de gerenciamento de tarefas que permite a organização da rotina através de operações CRUD (Criar, Ler, Atualizar, Deletar).

## 💻 Tecnologias Utilizadas

* **Linguagem**: C#
* **Framework**: .NET 8
* **Acesso a Dados**: Entity Framework Core
* **Banco de Dados**: MySQL
* **Testes**: Swagger (para documentação e testes dos endpoints)

## 🚀 Funcionalidades da API

A aplicação expõe uma série de endpoints para manipular os dados de tarefas. A classe principal `Tarefa` possui a seguinte estrutura:

| Propriedade | Tipo | Descrição |
| :--- | :--- | :--- |
| **Id** | `int` | Identificador único da tarefa. |
| **Titulo** | `string` | Título da tarefa. |
| **Descricao** | `string` | Descrição detalhada da tarefa. |
| **Data** | `DateTime` | Data para a qual a tarefa está agendada. |
| **Status** | `Enum` | Estado atual da tarefa (ex: `Pendente`, `Finalizado`). |

### **Endpoints**

| Método | Endpoint | Parâmetros | Descrição |
| :--- | :--- | :--- | :--- |
| `POST` | `/Tarefa` | - | Cria uma nova tarefa. |
| `GET` | `/Tarefa/{id}` | `id` | Retorna uma tarefa específica pelo seu ID. |
| `PUT` | `/Tarefa/{id}` | `id` | Atualiza uma tarefa existente pelo seu ID. |
| `DELETE` | `/Tarefa/{id}` | `id` | Deleta uma tarefa pelo seu ID. |
| `GET` | `/Tarefa/ObterTodos` | - | Retorna todas as tarefas cadastradas. |
| `GET` | `/Tarefa/ObterPorTitulo` | `titulo` | Retorna tarefas com base no título. |
| `GET` | `/Tarefa/ObterPorData` | `data` | Retorna tarefas com base na data. |
| `GET` | `/Tarefa/ObterPorStatus` | `status` | Retorna tarefas com base no status. |

## 🛠️ Como Executar o Projeto

1.  **Clone o Repositório**:
    ```bash
    git clone https://github.com/ZallyS2/desafio-tarefas.git
    ```
2.  **Configurar a String de Conexão**:
    No arquivo `appsettings.json`, atualize a `ConnectionStrings` para apontar para seu banco de dados local.
3.  **Executar as Migrations**:
    Abra o terminal na pasta do projeto e execute os seguintes comandos para criar o banco de dados e a tabela `Tarefas`:
    ```bash
    dotnet ef database update
    ```
4.  **Executar a Aplicação**:
    ```bash
    dotnet run
    ```
    A API será iniciada e estará acessível geralmente em `https://localhost:7295/`.

## 💜 Projeto feito por Zally

<img align="right" alt="Zally" width="150" src="https://github.com/ZallyS2/Images/blob/main/zally.png?raw=true">
  <a href="https://www.instagram.com/zappiello.o/"><img src="https://img.shields.io/badge/-Instagram-%23E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" /></a>
    <a href="mailto:lailazappiello90@gmail.com"><img src="https://img.shields.io/badge/Gmail-333333?style=for-the-badge&logo=gmail&logoColor=red" alt="Gmail" /></a>
    <a href="https://wa.me/5511981642627"><img src="https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp" /></a>
    <a href="https://www.linkedin.com/in/laila-zappiello/" target="_blank"><img src="https://img.shields.io/badge/-LinkedIn-%230077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>

<br><br><br><br>
<br><br><br><br>

<p align="center">
  🌌 <strong>"May the Force be with you."</strong> – Star Wars
</p>
<p align="center">
<img src="https://github.com/ZallyS2/Images/blob/main/Jedi%20grogu%F0%9F%92%9A.jpeg?raw=true" width="250px" alt="Grogu" />
</p>
