# dio-desafio-banco-de-dados-azure
Desafio de Projeto da DIO sobre a configuração de um Banco de Dados SQL na plataforma Microsoft Azure.

# Desafio de Projeto: Configurando um Banco de Dados SQL no Azure

Repositório criado para o Desafio de Projeto da Digital Innovation One: https://web.dio.me/
O objetivo era documentar o processo de criação de uma instância de Banco de Dados SQL na nuvem do Microsoft Azure.

## 📝 Descrição do Desafio

Este projeto prático visa explorar os serviços de banco de dados gerenciados do Azure. O foco foi a criação de um Banco de Dados SQL, a configuração de um servidor lógico e o estabelecimento de regras de firewall para permitir o acesso.

## 💻 Tecnologias Utilizadas

* **Microsoft Azure:** Plataforma de nuvem para provisionamento de recursos.
* **Banco de Dados SQL do Azure (Azure SQL Database):** Serviço de banco de dados relacional gerenciado (PaaS).
* **Git & GitHub:** Ferramentas para controle de versão e documentação.
* **Markdown:** Linguagem para formatação do conteúdo.

---

## 📌 Resumos, Anotações e Dicas

Durante este desafio, coletei algumas notas e dicas importantes para quem está começando com bancos de dados no Azure:
* **Azure SQL Database vs. SQL Managed Instance:** Para este projeto, optei pelo **Banco de Dados SQL do Azure** por ser uma solução PaaS mais simples, com um modelo *serverless* de baixo custo, ideal para novas aplicações e aprendizado. A **Instância Gerenciada** é mais robusta, focada em migrar cargas de trabalho de um SQL Server local para a nuvem com quase nenhuma alteração.
* **A Importância do Servidor Lógico:** O servidor no Azure SQL não é uma VM, mas um "ponto de extremidade" lógico que gerencia autenticação, regras de firewall e políticas para os bancos de dados que ele contém.
* **Regras de Firewall são CRUCIAIS:** Um erro comum é esquecer de configurar o firewall. Sem liberar o IP da sua máquina e permitir o acesso de serviços do Azure, nenhuma aplicação ou ferramenta externa conseguirá se conectar ao banco.
* **Modelos de Compra:** O Azure oferece diferentes modelos de compra (DTU, vCore). O modelo **vCore**, especialmente na camada **Serverless**, é excelente para desenvolvimento e cargas de trabalho imprevisíveis, pois você paga pela computação por segundo, e ele pode pausar automaticamente.
---
## 🚀 Passo a Passo da Implementação

### 1. Criação do Servidor SQL Lógico

O primeiro passo foi criar o servidor lógico que hospedará nosso banco de dados.

* **Nome:** srv-sql-dio-demo
* **Autenticação:** Autenticação SQL


### 2. Criação e Configuração do Banco de Dados

Com o servidor pronto, o banco de dados foi criado usando o nível de computação *Serverless* para otimizar os custos.

* **Nome do BD:** db-dio-main
* **Grupo de Recursos:** rg-dio-desafio-sql
* **Nível de Computação:** Serverless

### 3. Configuração do Firewall

Para permitir a conexão externa, foi fundamental configurar as regras de firewall do servidor lógico.

* Adicionado o IP do cliente atual.
* Permitido o acesso de serviços do Azure.

### 4. Validação da Conexão

A conexão com o banco de dados foi validada com sucesso usando o Azure Data Studio.

### 5. Limpeza dos Recursos

Ao final, o Grupo de Recursos foi excluído para evitar cobranças futuras.
