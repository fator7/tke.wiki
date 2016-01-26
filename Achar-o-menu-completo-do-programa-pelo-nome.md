def var vprograma as char  format "x(20)"    no-undo. <br>
def var vcaminho  as char  format "x(100)"   no-undo.<br>
def var vparam    as char  no-undo.<br>
def var vcont     as int   no-undo.<br>
def var vmenu     as char  no-undo.<br>

/***** Exemplo programas que usam banco GUS *****<br>
assign <br>
   vprograma = "ait_gusm1.html"<br>
   vparam    = "ait_exppm1".<br>
***********************************************/<br>

assign<br>
   vprograma = "ait_cscm4.html"<br>
   vparam    = "".<br>

find first ait-sisest  where<br> 
           ait-sisest.prg-cod    = vprograma                and <br>
           ait-sisest.xst-param  matches "*" + vparam + "*" no-lock no-error.<br>

if avail ait-sisest and ait-sisest.prg-cod <> "" then do:<br>
   vmenu = ait-sisest.xst-pai + ait-sisest.xst-opc.<br>

   do vcont = 1 to length(vmenu):<br>
      find first ait-sisest  where <br>
                 ait-sisest.xst-pai = substring(vmenu, 1, vcont - 1) and <br>
                 ait-sisest.xst-opc = substring(vmenu, vcont, 1)     no-lock no-error.<br>
      if avail ait-sisest then <br>
         vcaminho = vcaminho + ait-sisest.xst-descr + <br>
                    (if vcont = length(vmenu) then "" else  ">> ").<br>
   end.<br>
end.<br>

MESSAGE vcaminho<br>
   VIEW-AS ALERT-BOX INFO BUTTONS OK.<br>