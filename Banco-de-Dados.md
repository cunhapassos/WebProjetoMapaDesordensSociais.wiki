## Modelagem do Banco de Dados
1. Modelou-se o Banco de Dados por meio da ferramenta **MySQLWorkbench**.
![alt text](https://github.com/cunhapassos/ProjetoMapaDesordensSociais/blob/master/BANCO%20DE%20DADOS/IMGS/01%20MODELO.png)
2. Gerou-se o MySQL script (mapadadesordemMy.sql) clicando no menu "File" > "Export" > "Forward Engineer SQL CREATE script..."
![alt text](https://github.com/cunhapassos/ProjetoMapaDesordensSociais/blob/master/BANCO%20DE%20DADOS/IMGS/02%20EXPORTE%20SCRIPT.png)

![alt text](https://github.com/cunhapassos/ProjetoMapaDesordensSociais/blob/master/BANCO%20DE%20DADOS/IMGS/03%20EXPORTE%20SCRIPT.png)

![alt text](https://github.com/cunhapassos/ProjetoMapaDesordensSociais/blob/master/BANCO%20DE%20DADOS/IMGS/04%20EXPORTE%20SCRIPT.png)

3. Converteu-se o script MySQL para o script PostgreSQL compatível, por meio do script **exporter.py**.  [Fonte: https://code.google.com/p/mysql-workbench-to-postgres ](https://code.google.com/p/mysql-workbench-to-postgres):
```
    ./exporter.py mapadadesordemMy.sql mapadadesordemPg.sql --schema public
```
## Criando o Banco de Dados
1. No **pgAdmin 4** criou-se o banco de dados chamado **projetoMDS**
![alt text](https://github.com/cunhapassos/ProjetoMapaDesordensSociais/blob/master/BANCO%20DE%20DADOS/IMGS/05%20CRIANDO%20BD.png)
![alt text](https://github.com/cunhapassos/ProjetoMapaDesordensSociais/blob/master/BANCO%20DE%20DADOS/IMGS/06%20CRIANDO%20BD.png)

## Acrescentando PostGis ao Banco de Dados

![alt text](https://github.com/cunhapassos/ProjetoMapaDesordensSociais/blob/master/BANCO%20DE%20DADOS/IMGS/07%20POSTGIS.png)

## Importando Script SQL

1. Clique com o botão direito do mouse em cima do banco de dados **projetoMDS** e no menu escolha a opção **CREAT Script**:
![alt text](https://github.com/cunhapassos/ProjetoMapaDesordensSociais/blob/master/BANCO%20DE%20DADOS/IMGS/08%20IMPORTANDO%20SCRIPT.png)


2. Clique no icone de pasta (Open File): 
 
![alt text](https://github.com/cunhapassos/ProjetoMapaDesordensSociais/blob/master/BANCO%20DE%20DADOS/IMGS/09%20IMPORTANDO%20SCRIPT.png)


3. Selecione o script a ser importado (**mapadadesordemPg.sql**) e clique no botão **Select**:

![alt text](https://github.com/cunhapassos/ProjetoMapaDesordensSociais/blob/master/BANCO%20DE%20DADOS/IMGS/10%20IMPORTANDO%20SCRIPT.png)

4. Clique no **icone de raio (Execute/Refresh)**: 
![alt text](https://github.com/cunhapassos/ProjetoMapaDesordensSociais/blob/master/BANCO%20DE%20DADOS/IMGS/11%20IMPORTANDO%20SCRIPT.png)


5. Ao executar o script o **pgAdmin 4** lançará um erro de tipo, que está relacionado ao tipo **BLOB**. Para corrigir esse erro, basta trocar o tipo **BLOB** pelo tipo **BYTEA** e clicar novamente no **icone de raio (Execute/Refresh)**:

![alt text](https://github.com/cunhapassos/ProjetoMapaDesordensSociais/blob/master/BANCO%20DE%20DADOS/IMGS/12%20IMPORTANDO%20SCRIPT.png)