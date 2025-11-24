# PatientsOnFIRE / CRUDEPatients — Trabalho Prático (REST + FHIR)

> Trabalho Prático de Sistemas Distribuídos - UFCSPA 2025/02

### Integrantes: Emilie Kim, Henrique Fenilli, Mariana Homrich, Mariana Luísa, Pamela Piovisan

O **PatientsOnFIRE** (Patients On FHIR Information Retrieval Environment) é um sistema distribuído cliente-servidor para gerenciamento de dados de pacientes seguindo o padrão internacional **HL7 FHIR v5.0.0**.

O sistema implementa uma **API RESTful** completa (Nível 2 de Richardson) suportando operações CRUD, validação de esquemas JSON FHIR e persistência de dados.
---


## Tecnologias Utilizadas

* **Backend:** Node.js, Express
* **Frontend:** HTML5, JavaScript (Vanilla), CSS
* **Padrão de Dados:** HL7 FHIR (Resource Patient)
* **Testes & Integração:** Jest, Supertest
* **Arquitetura:** MVC (Model-View-Controller) com Camadas de Serviço e Repositório

---

## Arquitetura do Projeto

O projeto foi desenvolvido em módulos independentes ("peças de Lego") para garantir a separação de responsabilidades:

1.  **Client (`/client`):** Interface web para interação com o usuário.
2.  **Server (`/server`):** API REST que processa as requisições.
    * *Validator:* Garante que o JSON segue o padrão FHIR.
    * *Repository:* Gerencia a persistência dos dados.
3.  **Tests (`/tests`):** Validação automática da conformidade com a especificação.

---

## Como Rodar o Projeto

### Pré-requisitos
* [Node.js](https://nodejs.org/) instalado.

### 1. Iniciando o Servidor
O backend rodará na porta `3000`.

```bash
cd server
npm install
node app.js
````

*O terminal deve exibir: `PatientsOnFIRE rodando em http://localhost:3000`*

-----

## Como Rodar os Testes

O projeto conta com uma suíte de testes automatizados de integração.

```bash
# Estando na pasta raiz do projeto:
cd tests
npm install
npx jest patient.test.js
```

*Os testes validam a criação, leitura, atualização e exclusão, além de cenários de erro (400, 404, 422).*

-----

## 🔗 Endpoints da API

A API segue estritamente o contrato JSON e códigos HTTP.

| Método | Endpoint | Descrição | Status Sucesso |
| :--- | :--- | :--- | :--- |
| **POST** | `/Patient` | Cria um novo paciente (gera ID) | `201 Created` |
| **GET** | `/Patient/:id` | Retorna um paciente pelo ID | `200 OK` |
| **GET** | `/PatientIDs` | Lista todos os IDs cadastrados | `200 OK` |
| **PUT** | `/Patient/:id` | Atualiza dados de um paciente | `200 OK` |
| **DELETE** | `/Patient/:id` | Remove um paciente | `204 No Content` |

-----

## 👥 Equipe e Responsabilidades

  * **Pamela Piovisan:** Cliente Web (Frontend HTML/JS).
  * **Henrique Fenilli:** Servidor Express, Rotas e Controle.
  * **Emilie Kim:** Validação de Modelo FHIR e Exemplos JSON.
  * **Mariana Homrich:** Repositório de Dados e Tratamento de Erros.
  * **Mariana Luísa:** Testes Automatizados (Jest) e Integração Contínua.

-----

*UFCSPA - Informática Biomédica*