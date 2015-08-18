  ```ABL
for first ait-usuario where ait-usuario.usr-login = vsis-usuario no-lock,
    first funcionario where funcionario.fucdchapa = ait-usuario.usr-matr no-lock:

    disp funcionario.fucdfilial. // 5001 = MATRIZ

end.
  ```