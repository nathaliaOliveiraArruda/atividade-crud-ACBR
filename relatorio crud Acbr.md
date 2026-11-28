# Relatório --- Projeto CRUD de vagas com SQLite

**Integrantes:**
\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ e
\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

**Turma:** \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_

**Data:** \_\_\_\_/\_\_\_\_/\_\_\_\_\_\_\_\_

## 1. Como o projeto funciona

### 1.1 Objetivo da aplicação e o que é CRUD

O objetivo desse projeto é criar um programa para cadastrar e organizar
vagas de estágio. Ele funciona pelo terminal do computador e utiliza um
banco de dados chamado SQLite para guardar as informações.

CRUD é o nome dado a quatro operações que podem ser feitas em um banco
de dados:

-   **Create (Criar):** cadastrar uma nova vaga.
-   **Read (Ler):** visualizar as vagas cadastradas.
-   **Update (Atualizar):** alterar as informações de uma vaga.
-   **Delete (Excluir):** apagar uma vaga cadastrada.

Cada vaga possui um ID, um título, o nome da empresa e um telefone.

### 1.2 Como os dados chegam até o banco de dados

Quando o usuário abre o programa, aparece um menu com algumas opções.
Quando ele escolhe a opção 1 para cadastrar uma vaga, o arquivo `app.py`
pede o título, o nome da empresa e o telefone.

Depois disso, os dados são enviados para o arquivo `crud.py`, que
prepara o comando SQL para salvar as informações no banco de dados.

O SQLite recebe os dados e verifica se eles estão de acordo com as
regras definidas no arquivo `schema.sql`. Se estiver tudo certo, a vaga
é salva no arquivo `vagas.db`. Depois, o programa mostra uma mensagem
confirmando o cadastro.

O caminho funciona assim:

1.  O usuário escolhe uma opção no terminal.
2.  O arquivo `app.py` recebe as informações.
3.  O arquivo `crud.py` prepara e executa o comando SQL.
4.  O SQLite verifica os dados.
5.  Se estiverem corretos, são salvos no `vagas.db`.
6.  O programa mostra o resultado na tela.

### 1.3 Para que serve cada arquivo

-   **app.py:** é a parte que aparece para o usuário. Mostra o menu,
    recebe os dados e apresenta as mensagens.
-   **crud.py:** é responsável por fazer as operações no banco de dados,
    como cadastrar, listar, atualizar e excluir vagas.
-   **schema.sql:** cria a tabela e define as regras que os dados
    precisam seguir.
-   **dados_exemplo.sql:** possui alguns cadastros prontos para serem
    colocados no banco.
-   **exercicios.sql:** contém alguns exercícios para praticar comandos
    SQL.
-   **vagas.db:** é o arquivo onde ficam guardadas as vagas cadastradas.

## 2. Exemplo de execução

Para iniciar o programa, foi utilizado o seguinte comando no terminal:

``` bash
python src/app.py
```

### 2.1 Cadastrando a primeira vaga

``` text
=== Vagas de Estágio ===
1 - Cadastrar
2 - Listar
3 - Detalhar
4 - Atualizar
5 - Remover
0 - Sair
Opção: 1
Título: Estagiário Python
Empresa: Tech Campinas
Telefone (DDD 19): 19 3333-1000
Vaga cadastrada com o id 1.
```

Nesse primeiro passo, cadastrei uma vaga para estagiário de Python na
empresa Tech Campinas.

### 2.2 Cadastrando a segunda vaga

``` text
Opção: 1
Título: Suporte de TI
Empresa: Inova Sistemas
Telefone (DDD 19): 19 4444-2000
Vaga cadastrada com o id 2.
```

Aqui cadastrei uma segunda vaga, dessa vez para suporte de TI.

### 2.3 Listando as vagas

``` text
Opção: 2
[1] ESTAGIÁRIO PYTHON | Tech Campinas | 19 3333-1000
[2] SUPORTE DE TI | Inova Sistemas | 19 4444-2000
```

Nessa parte, escolhi a opção de listar e o programa mostrou as duas
vagas que estavam salvas no banco.

### 2.4 Atualizando uma vaga

``` text
Opção: 4
ID da vaga: 1
Título: Desenvolvedor Python
Empresa: Tech Campinas
Telefone (DDD 19): 19 9999-0000
Vaga atualizada.
```

Aqui alterei a primeira vaga, mudando o título para Desenvolvedor Python
e atualizando o telefone.

### 2.5 Removendo uma vaga

``` text
Opção: 5
ID da vaga: 2
Vaga removida.
```

Nesse passo, escolhi o ID 2 e removi a segunda vaga do banco de dados.

### 2.6 Conferindo o resultado

``` text
Opção: 2
[1] DESENVOLVEDOR PYTHON | Tech Campinas | 19 9999-0000
```

Depois de listar novamente, apareceu somente a primeira vaga, mostrando
que a atualização e a remoção funcionaram.

## 3. Explicação de uma função do crud.py

A função que escolhi foi a `criar_vaga()`, que serve para cadastrar uma
nova vaga no banco de dados.

O código dela é:

``` python
def criar_vaga(conexao, titulo, empresa, telefone):
    sql = 'INSERT INTO vaga (titulo, empresa, telefone) VALUES (?, ?, ?)'
    cursor = conexao.execute(sql, (titulo.upper(), empresa, telefone))
    conexao.commit()
    return cursor.lastrowid
```

### 3.1 Como funciona o comando SQL

O comando utilizado é:

``` sql
INSERT INTO vaga (titulo, empresa, telefone) VALUES (?, ?, ?)
```

Cada parte tem uma função:

-   `INSERT INTO vaga`: informa que será colocado um novo registro na
    tabela vaga.
-   `(titulo, empresa, telefone)`: indica quais campos vão receber os
    dados.
-   `VALUES`: indica os valores que serão colocados na tabela.
-   `?`: representa o lugar onde cada informação será colocada.

Na hora de executar o comando, o programa envia o título, a empresa e o
telefone nessa ordem.

Também é utilizado `upper()` para deixar o título da vaga em letras
maiúsculas.

### 3.2 Por que são usados os pontos de interrogação?

Os pontos de interrogação são usados para colocar os valores separados
do comando SQL.

Isso é importante porque evita que o texto digitado pelo usuário seja
entendido como parte de um comando do banco de dados.

Também ajuda a evitar um problema chamado SQL Injection, que acontece
quando alguém tenta usar os dados digitados para alterar ou executar
comandos indevidos no banco.

### 3.3 O que a função devolve?

Depois de cadastrar a vaga, a função utiliza `commit()` para confirmar
que os dados foram salvos.

Em seguida, utiliza `cursor.lastrowid` para pegar o ID que foi criado
para aquela vaga.

No arquivo `app.py`, esse ID é recebido e mostrado na tela:

``` python
novo_id = crud.criar_vaga(conexao, *ler_dados())
print(f'Vaga cadastrada com o id {novo_id}.')
```

Assim, o usuário consegue saber qual foi o número da vaga que acabou de
cadastrar.

## 4. Easter egg: quando o banco recusa uma vaga

Durante os testes, descobri que existem algumas regras no banco de dados
que impedem o cadastro de certas vagas.

Essas regras estão no arquivo `sql/schema.sql`, que define como a tabela
deve funcionar.

### 4.1 Regra do campo empresa

No arquivo aparece o seguinte código:

``` sql
empresa TEXT NOT NULL CHECK (length(empresa) >= 3)
```

Essa regra exige que o nome da empresa tenha pelo menos três caracteres.

Por exemplo:

-   `AB`: não pode cadastrar, porque tem somente dois caracteres.
-   `IBM`: pode cadastrar, porque tem três caracteres.
-   `Tech Campinas`: pode cadastrar normalmente.

O `NOT NULL` também significa que o campo não pode ficar sem um valor
nulo.

Quando tentei cadastrar uma empresa com apenas duas letras, apareceu a
seguinte mensagem:

``` text
O banco recusou os dados: CHECK constraint failed: length(empresa) >= 3
```

### 4.2 Regra do campo telefone

Também encontrei uma regra para o telefone:

``` sql
telefone TEXT NOT NULL CHECK (telefone LIKE '19%')
```

Essa regra exige que o telefone comece com os números 19.

O símbolo `%` significa que depois do número 19 pode vir qualquer
sequência de caracteres.

Exemplos:

-   `19 3333-1000`: aceito.
-   `19 9999-0000`: aceito.
-   `11 3333-1000`: recusado.
-   `21 9999-0000`: recusado.

Quando tentei cadastrar um telefone começando com 11, apareceu:

``` text
O banco recusou os dados: CHECK constraint failed: telefone LIKE '19%'
```

### 4.3 O que acontece quando uma regra é desrespeitada?

Quando uma informação não segue as regras, o próprio SQLite impede que
ela seja salva.

O erro aparece como `sqlite3.IntegrityError`, que é uma exceção gerada
pela biblioteca SQLite do Python quando alguma regra de integridade do
banco é desrespeitada.

No arquivo `app.py`, existe um `try` e `except` que serve para capturar
esse erro:

``` python
try:
    OPCOES[escolha][1](conexao)
except sqlite3.IntegrityError as erro:
    print(f'O banco recusou os dados: {erro}')
```

Dessa forma, o programa mostra o motivo da recusa e continua
funcionando, voltando para o menu em vez de fechar.

### 4.4 Por que essas regras são importantes?

Na minha opinião, essas regras são importantes porque ajudam a evitar
informações erradas no banco de dados.

Se as regras existissem somente no código do programa, alguém poderia
acessar o banco de outra maneira e cadastrar informações inválidas.

Quando as regras ficam dentro do próprio banco, ele mesmo consegue
verificar os dados antes de salvar, mesmo que sejam enviados por outro
programa.

Assim, os dados ficam mais organizados e diminui a chance de acontecerem
erros nos cadastros.
