### Configurando o programa do GIS para utilizar a tabela de destinatários

Seguidamente, os usuários do GIS pedem para adicionarmos ou retirarmos e-mails de destinatários das listas de envio.
Muitas vezes os endereços de e-mails estão fixos no programa.

Podemos fazer com que o programa leia a tabela tab-destino (_cadastrada no menu 12ED do GIS_):
```ABL
for each tab-destino where
         tab-destino.tde-menu    = "2227" and
         tab-destino.tde-origem  = "q"    and
         tab-destino.dep-apelido = "DPCP" no-lock:
    if vpara <> "" then vpara = vpara + ";".
    vpara = vpara + tab-destino.tde-email.
end.
```
O campo tde-origem tem os seguintes valores possíveis:

* **E** - Elétrica
* **M** - Mecânica
* **Q** - Qualquer
* **C** - Não sei
* **P** - Não sei
* **I** - Não sei
* **S** - Não sei


_Adendo_ -> tab-destino.tde-email tem formatação "x(40)" o que da a impressão ser apenas para um e-mail, mas na verdade, é concatenado na string e o Progress permite. ex: email1 ; email2 ; email3