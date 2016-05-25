# Comandos disponíveis na include Excel e como usa-los.

### Declarando a include
```abl
{include_excel.i &debug=N &graph=N}
```
`debug=S/N  - Consiste ou não os parâmetros das funções e cria uma tabela com msgs de erro` <br>
`graph=S/N  - Inclui ou não as funções gráficas `


### excel-start
```abl
excel-start().
```
Inicia arquivo excel com uma planilha e guarda o PID(num processo na memória)

### excel-import
```abl
excel-import(vp,varquivo).
```
Envia o nome da planilha e o caminho completo com nome do arquivo <br>
ex: `'vp = plan1' 'varquivo = c:\temp\arquivo.txt' `

### excel-end
```abl
excel-end(no).
```
Finaliza o processo do excel, parâmetro logico indica se o arquivo deve ser exibido.

### cell-valarray
```abl
cell-valarray(vp,"A1:K1","C",vcabec).
```
Insere um array de dados em um intervalo de células <br>
Recebe como parametro: <br>
```
Nome da planilha Ex: `vp = 'plan1'`
Célula ou intervalo de células 
Orientação C ou R 
Dados separados por pipe `|` 
```


