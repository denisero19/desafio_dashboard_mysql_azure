# Desafio - Processando e Transformando Dados com Power BI

## 📌 Descrição
Este projeto faz parte do desafio da DIO (Digital Innovation One) para **processar e transformar dados** utilizando o **Azure, MySQL e Power BI**.  
O objetivo foi simular a integração de dados em um ambiente corporativo, identificando problemas na base, transformando e unificando informações, além de gerar relatórios para análise.

---

## ⚙️ Etapas do Projeto

### 🔹 1. Preparação do Ambiente
- Tentativa inicial de criar instâncias no **Azure** com **MySQL** e **PostgreSQL**.
- Devido a problemas de não ter conseguido acesso a nuvem do Azure e da conexão com os conectores, não foi possível importar os bancos de dados diretamente.
- Como alternativa, foi utilizada uma **planilha Excel** para carregar os dados no **Power BI**.

---

### 🔹 2. Base de Dados Utilizada
Foi utilizada a base **Company (teste)** com informações de colaboradores, departamentos e projetos.  

Exemplo das atividades realizadas:
- Verificação de cabeçalhos e tipos de dados.  
- Ajuste de valores monetários para tipo `double`.  
- Tratamento de valores nulos.  
- Identificação de colaboradores sem gerente.  
- Verificação de departamentos sem gerente.  
- Conferência de número de horas nos projetos.  
- Separação de colunas complexas.  

---

### 🔹 3. Transformações Aplicadas
- Mescla de tabelas **employee** e **department**.  
- Eliminação de colunas desnecessárias.  
- Criação de relacionamento entre colaboradores e seus gerentes.  
- Junção de colunas de **Nome + Sobrenome** em uma única coluna.  
- União dos nomes de departamentos com as suas localizações.  

---

### 🔹 4. Relatórios
Foi criado um **relatório no Power BI** para análise das informações e identificação de **anomalias** na base de dados.

📂 Arquivo do relatório:  
`Desafio Processando e Transformando Dados com Power BI.pbix`

---

## 📊 Imagens do Desafio
A seguir, algumas telas utilizadas no processo:

### 📍 Azure / Banco de Dados
<img src="./Falha MySQL Azure.png" width="600">

<img src="./Falha MySQL Azure2.png">

<img src="./Falha MySQL Azure3.png">

<img src="./Falha MySQL Azure4.png">

<img src="./Falha MySQL Azure5.png">


### 📍 MySQL
<img src="./Falha MySQL Azure6.png" width="600">

<img src="./Falha MySQL.png">


### 📍 PostgreSQL
<img src="./Falha Postgres.png" width="600">

<img src="./Falha Postgres2.png">

---

## 🚀 Tecnologias Utilizadas
- **Azure** (tentativa de conexão MySQL/PostgreSQL)  
- **Excel** (base alternativa para importação)  
- **MySQL / PostgreSQL** (não implementados devido a problemas de conector)  
- **Power BI Desktop** 
- **GitHub** 

---

## 📚 Aprendizados
- Entendimento sobre **integração de dados** em diferentes plataformas.  
- Aplicação de **ETL** no Power BI (Extrair, Transformar e Carregar).  
- Criação de relacionamentos entre tabelas.  
- Tratamento de dados inconsistentes e nulos.  
- Construção de relatórios analíticos.  

---

## ✅ Conclusão
Mesmo com a impossibilidade de integração via MySQL/PostgreSQL no Azure, o desafio foi concluído utilizando uma planilha Excel, permitindo explorar todo o processo de **transformação de dados** e análise no Power BI.

---

✒️ Autor: *Denise Rodrigues*  
📅 Data: 07/09/2025
