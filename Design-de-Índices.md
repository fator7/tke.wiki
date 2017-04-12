# Design de Índices

0. Abra o Progress puro, sem conectar em nenhum banco

1. Crie um banco local zerado, pelo próprio `Data Dictionary` do `Progress`;

2. Crie uma cópia enxuta da tabela em questão (se achar melhor pode criar uma cópia fiel com um arquivo `df`)

3. Crie um baquinha `.p` com a consulta que você quer fazer. Deve ser bem simples e você pode colocar valores fixos (os valores não importam). Exemplo: `bacaFofinho.p`

```
for each os where
    (os.tps-cod = 1 or os.tps-cod = 5) and
    (os.ors-dtaini >= today            and
     os.ors-dtaini <= today )          and
    (os.ors-sitos = 'Cancelada'        or
     os.ors-sitos = 'Encerrada')       no-lock
     by os.fnr-matriculasap:
    disp os.
end.
```

4. Compile o seu baquinha usando a opção `XREF`. Será criado um arquivo texto detalhando como o `Progress` interpretou a sua consulta. Exemplo:

```
COMPILE baquinhaFofinho.p XREF baquinhaFofinho.txt.
```

5. Verifique o arquivo gerado e busque pelo termo `SEARCH`. No exemplo, veja que não encontrou nenhum índice decente e o Progress fará uma busca utilizando o `WHOLE-INDEX` (que é a leitura da tabela inteira - imagina uma tabela com milhares de registros?).

```
.\bacaFofinho.p .\bacaFofinho.p 1 SEARCH taschetto.os ors01 WHOLE-INDEX
```

6. Crie um índice que atenda às suas necessidades e repita o processo (no exemplo criei o índice `ors99` com os campos `tps-cod`, `ors-dtaini` e `ors-sitos`). Veja a diferença no arquivo gerado pelo `XREF`:

```
.\bacaFofinho.p .\bacaFofinho.p 1 SEARCH taschetto.os ors99
.\bacaFofinho.p .\bacaFofinho.p 1 SEARCH taschetto.os ors99
```

Dá pra ver que agora o Progress está utilizando o índice que eu criei e esta consulta não fará a leitura completa da tabela. Sucesso! \o/

_Observação:_ aparecem duas linhas de `SEARCH` em função dos `OR` utilizados na consulta. É importante notar que o índice é utilizado nas duas buscas.

7. Faça o dump do `df` desta tabelinha e faça ajustes nos nomes dos índices, áreas e campos - caso haja necessidade. E envie pra carga! :)

Maiores informações sobre as informações de índices utilizando o `XREF` vocês encontram aqui: http://knowledgebase.progress.com/articles/Article/21100