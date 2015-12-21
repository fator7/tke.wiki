```ABL
output to c:\temp\url.txt.
for first ait-usuario no-lock where ait-usuario.usr-login = "freichert":
   put unformatted 
      "Prod:" skip
      replace(substitute("http://stweb.thyssenkruppelevadores.com.br/scripts/gisprod.pl/ait/ait_login2.html?windowscheckaddress=internal%7Cwindowscurrentuser=true%7Cusername=&1%7Cdomain=SUR%7Cobjectguid=&2%7Cflagseguir=true", ait-usuario.usr-login, ait-usuario.nus-objectguid),"|","&") skip(1)
      "Dev: " skip
      replace(substitute("http://stwebdv.thyssenkruppelevadores.com.br/scripts/gisdesenv.pl/ait/ait_login2.html?windowscheckaddress=internal%7Cwindowscurrentuser=true%7Cusername=&1%7Cdomain=SUR%7Cobjectguid=&2%7Cflagseguir=true", ait-usuario.usr-login, ait-usuario.nus-objectguid),"|","&")  skip.
end.
output close.
os-command silent start c:\temp\url.txt.
```

## Gerar em lista
```ABL
/* acampos  diep 
   breis    diei
   fkipper  dipd 
   cbothona dime
   cassiov  dcom
   chubert  dpcp
   danielg  dima
   bdaniel  digq
   acunha  dssm
*/

def var vlista-usr as char no-undo.

def temp-table tt-url no-undo
   field ambiente  as char 
   field usr-login as char
   field url       as char.

vlista-usr = "acampos,breis,fkipper,cbothona,cassiov,chubert,danielg,bdaniel,acunha,giuliano.borowski".

for each ait-usuario no-lock where can-do(vlista-usr,ait-usuario.usr-login):

   create tt-url.
   assign tt-url.ambiente = "Prod"
          tt-url.usr-login = ait-usuario.usr-login
          tt-url.url = substitute("http://stweb.thyssenkruppelevadores.com.br/scripts/gisprod.pl/ait/ait_login2.html?windowscheckaddress=internal%7Cwindowscurrentuser=true%7Cusername=&1%7Cdomain=SUR%7Cobjectguid=&2%7Cflagseguir=true", ait-usuario.usr-login, ait-usuario.nus-objectguid).

   create tt-url.
   assign tt-url.ambiente = "Dev"
          tt-url.usr-login = ait-usuario.usr-login
          tt-url.url = substitute("http://stwebdv.thyssenkruppelevadores.com.br/scripts/gisdesenv.pl/ait/ait_login2.html?windowscheckaddress=internal%7Cwindowscurrentuser=true%7Cusername=&1%7Cdomain=SUR%7Cobjectguid=&2%7Cflagseguir=true", ait-usuario.usr-login, ait-usuario.nus-objectguid).

end.

output to c:\temp\url.txt.
for each tt-url break by tt-url.ambiente:

   if first-of(tt-url.ambiente) then
      put tt-url.ambiente skip.

   put unformatted 
       tt-url.usr-login + ": " format "x(15)"
       replace(tt-url.url,"|","&") skip.

   if last-of(tt-url.ambiente) then put skip(1).
end.
output close.
os-command silent start c:\temp\url.txt.

```
