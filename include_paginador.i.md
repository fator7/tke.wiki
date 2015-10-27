## Página atual

Após a 5ª chamada da include...

```ABL 
{include_paginador.i 5 pag01 890 div_pag_tab01} /* Paginador - finalização */
```

será criado um campo do tipo ``hidden`` com o nome de ``pagina + /*segundo parâmetro da chamada*/``, ou seja, conforme o exemplo o campo terá o nome de ``paginapag01``.

_Obs. campos do tipo hidden podem ter comportamentos diferentes conforme navegador/versão por exemplo: IE11 mesmo em modo de compatibilidade não visualiza este campo na inspeção de elementos_

## Escolher página

Entre a 4ª e a 5ª chamada da include direcionar a página desejada para a variável `vPaginador_pagina_ + segundo paarâmetro da chamada` conforme exemplo `vPaginador_pagina_pag01`

```ABL
{include_paginador.i 4 pag01} /* Paginador - execucao #3 */
vPaginador_pagina_pag01 = 3.
{include_paginador.i 5 pag01 890 div_pag_tab01} /* Paginador - finalizacao */
```