# 🚀 Como executar o projeto

Siga os passos abaixo para configurar e iniciar a aplicação corretamente.

---

## 📋 Pré-requisitos

Antes de começar, certifique-se de ter instalado em sua máquina:

- ✅ Node.js e npm
- ✅ MySQL Server
- ✅ MySQL Workbench

---

## 1️⃣ Acesse os diretórios do projeto

Abra um terminal para cada parte da aplicação e navegue até as respectivas pastas:

```bash
cd quizfront
```

e

```bash
cd quizback
```

---

## 2️⃣ Instale as dependências

Execute o comando abaixo em **ambas as pastas** (`quizfront` e `quizback`):

```bash
npm install
```

ou, de forma abreviada:

```bash
npm i
```

---

## 3️⃣ Crie o banco de dados

Abra o **MySQL Workbench** e crie um novo *schema* com o nome:

```sql
quizdb
```

---

## 4️⃣ Configure as variáveis de ambiente

Dentro da pasta **`quizback`**, crie um arquivo chamado:

```bash
.env
```

Adicione o seguinte conteúdo ao arquivo:

```env
JWT_SECRET=mysecretkey
JWT_EXPIRES_IN=3600s
DB_HOST=localhost
DB_PORT=3306
DB_USERNAME=root
DB_PASSWORD=root
DB_DATABASE=quizdb
```

---

## 5️⃣ Ajuste as configurações do banco

Caso as configurações padrão não correspondam ao seu ambiente, altere os valores abaixo:

- `DB_USERNAME` → usuário do seu MySQL;
- `DB_PASSWORD` → senha utilizada na conexão com o MySQL;
- `DB_DATABASE` → nome do schema criado anteriormente.

### Exemplo

#### Configuração padrão:

```env
JWT_SECRET=mysecretkey
JWT_EXPIRES_IN=3600s
DB_HOST=localhost
DB_PORT=3306
DB_USERNAME=root
DB_PASSWORD=root
DB_DATABASE=quizdb
```

#### Configuração utilizada nos computadores do IFPE Campus Jaboatão dos Guararapes:

```env
JWT_SECRET=mysecretkey
JWT_EXPIRES_IN=3600s
DB_HOST=localhost
DB_PORT=3306
DB_USERNAME=aluno
DB_PASSWORD=ifpecjbg
DB_DATABASE=quizdb
```

---

## 6️⃣ Inicie a aplicação

Após instalar as dependências, execute os seguintes comandos:

### Front-end

```bash
npm start
```

### Back-end

```bash
npm run start:dev
```

---

## 🛑 Encerrando a aplicação

Para parar a execução do projeto, pressione:

```bash
Ctrl + C
```

no terminal correspondente.

---

## ✅ Resumo rápido

```bash
# Front-end
cd quizfront
npm i
npm start

# Back-end
cd quizback
npm i
npm run start:dev
```

Lembre-se de configurar corretamente o arquivo `.env` antes de iniciar o back-end.
