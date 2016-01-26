### def var vprograma as char  format "x(20)"    no-undo.
### def var vcaminho  as char  format "x(100)"   no-undo.
### def var vparam    as char  no-undo.
### def var vcont     as int   no-undo.
### def var vmenu     as char  no-undo.

/***** Exemplo programas que usam banco GUS *****
assign 
   vprograma = "ait_gusm1.html"
   vparam    = "ait_exppm1".
***********************************************/

assign
   vprograma = "ait_cscm4.html"
   vparam    = "".  

find first ait-sisest  where 
           ait-sisest.prg-cod    = vprograma                and 
           ait-sisest.xst-param  matches "*" + vparam + "*" no-lock no-error.

if avail ait-sisest and ait-sisest.prg-cod <> "" then do:
   vmenu = ait-sisest.xst-pai + ait-sisest.xst-opc.

   do vcont = 1 to length(vmenu):
      find first ait-sisest  where 
                 ait-sisest.xst-pai = substring(vmenu, 1, vcont - 1) and 
                 ait-sisest.xst-opc = substring(vmenu, vcont, 1)     no-lock no-error.
      if avail ait-sisest then 
         vcaminho = vcaminho + ait-sisest.xst-descr + 
                    (if vcont = length(vmenu) then "" else  ">> ").
   end.
end.

MESSAGE vcaminho
   VIEW-AS ALERT-BOX INFO BUTTONS OK.