```
for first ait-usuario where ait-usuario.usr-login = vsis-usuario no-lock,
   first net-usr where net-usr.nus-objectguid = ait-usuario.nus-objectguid no-lock,
   first funcionario where funcionario.fucdchapa = netusr.nus-matricula no-lock,
   first depto where depto.dep-apelido = funcionario.ducddepto no-lock:
   display depto.dep-cod.
end.
```

**Pode ser feito como está acima, mas está forma era utilizada antes de existir o campo ait-usuario.usr-matr**

**Atualmente não precisa do net-usr**
```
for first ait-usuario where ait-usuario.usr-login = vsis-usuario no-lock,
   first funcionario where funcionario.fucdchapa = ait-usuario.usr-matr no-lock,
   first depto where depto.dep-apelido = funcionario.ducddepto no-lock:
   display depto.dep-cod.
end.
```


