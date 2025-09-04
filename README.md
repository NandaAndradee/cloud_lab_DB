# cloud_lab_DB
Praticar o processo de configuração de uma instância de Banco de Dados na plataforma Microsoft Azure.  

## Objetivos de Aprendizagem  
- Aplicar os conceitos de bancos de dados na plataforma Microsoft Azure;  
- Documentar processos técnicos de forma descritiva e objetiva.

---

## Passo a Passo  

### 1. Criação da Instância de Banco de Dados  
- Acesse o **Portal do Azure** (https://portal.azure.com/);  
- No menu, clique em **Banco de Dados SQL** > **+ Criar**;  
- Configure os seguintes parâmetros:  
  - **Assinatura**; 
  - **Grupo de Recursos**;  
  - **Nome do Banco de Dados**;
  - **Servidor SQL**; 
  - **Região**;  
  - **Nível de Serviço**;  
  - **Usuário Administrador**; 
  - **Senha**.

### 2. Configuração de Rede e Segurança  
- Definição de **regras de firewall** para permitir acesso externo (por IP);  
- [Opcional] Habilitar **Azure Active Directory** para autenticação;  
- Configuração de **políticas de backup e redundância**.  

### 3. Conexão ao Banco de Dados  
- Utilize ferramentas como **Azure Data Studio** ou **SQL Server Management Studio (SSMS)**;  
- Testar a conexão usando as credenciais criadas;  
- Executar comandos SQL básicos, por exemplo:  
  ```sql
  CREATE TABLE Teste_Cloud_Lab (
      Id INT PRIMARY KEY,
      Nome NVARCHAR(100)
  );

  INSERT INTO Teste_Cloud_Lab (Id, Nome) VALUES (1, 'registro1');
  SELECT * FROM Teste_Cloud_Lab;

