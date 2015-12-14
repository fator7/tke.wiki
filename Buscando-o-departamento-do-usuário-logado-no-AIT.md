```
for first ait-usuario where ait-usuario.usr-login = vsis-usuario no-lock,
   first funcionario where funcionario.fucdchapa = ait-usuario.usr-matr no-lock,
   first depto where depto.dep-apelido = funcionario.fucddepto no-lock:
   display depto.dep-cod.
end.
```

A forma antiga, antes de existir o campo `campo ait-usuario.usr-matr`:

```
for first ait-usuario where ait-usuario.usr-login = vsis-usuario no-lock,
   first net-usr where net-usr.nus-objectguid = ait-usuario.nus-objectguid no-lock,
   first funcionario where funcionario.fucdchapa = netusr.nus-matricula no-lock,
   first depto where depto.dep-apelido = funcionario.fucddepto no-lock:
   display depto.dep-cod.
end.
```