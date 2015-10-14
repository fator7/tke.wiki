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