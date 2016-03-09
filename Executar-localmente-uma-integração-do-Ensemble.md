Não execute isto em produção. :P

```
def new shared var vkey       as char no-undo format "x(50)" label "Key".
def new shared var vinterface as char no-undo format "x(15)" label "Interface" init "OportunidadeCarreira".

/* Cria uma chave (provavelmente) única para a interface */
assign vkey = string(year(today)) + string(month(today)) + string(day(today)) + string(time) + "_" + vinterface.

/* Cria o registro de FIM na ensemblein (isso parece ser obrigatório :P) */
create ensemblein.
assign ensemblein.ensseq         = 0
       ensemblein.enskeyin       = vkey
       ensemblein.ensinterfacein = "FIM".

/* Cria o registro de entrada de parâmetros na ensemblein */
create ensemblein.
assign ensemblein.ensseq          = 1
       ensemblein.enskeyin        = vkey
       ensemblein.ensinterfacein  = vinterface
       ensemblein.ensrecordtypein = "Consultar"
       ensemblein.enstextin       = "1||RS||Porto Alegre||Não||Sim||".

/* Executa o programa */
run \\stwebdv\sisweb\desenv\ait\Oportunidades.p.

/* Lista o que o programa produziu */
for each ensembleout where
         ensembleout.enskey       = vkey        and
         ensembleout.ensinterface = vinterface  no-lock:
   disp ensembleout.ensrecordtype format "x(10)"
        ensembleout.enstext format "x(100)"
        with width 320.
end.
```