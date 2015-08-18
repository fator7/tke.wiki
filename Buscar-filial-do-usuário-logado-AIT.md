  ```ABL
for first ait-usuario where ait-usuario.usr-login = vsis-usuario no-lock,
    first  filial where filial.fil-cod = ait-usuario.fil-cod no-lock:

    disp filial.fil-codsap. // 5001 = MATRIZ

end.

  ```