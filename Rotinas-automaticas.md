# AIT

No menu: `Administração do sistema > Manutenção de parâmetros do sistema` 

Existe a opção `sis-progs-exec-diaria` onde estão cadastrados os programas que serão executados, ao final do desenvolvimento basta liberar o programa e incluir na lista.

Está opção é executada uma vez por dia.

# GIS / Unix

Se o programa precisa ser executado mais de uma vez por dia é possível cadastra-lo nas rotinas que são executadas no servidor, estes programas devem ser enviados para Carlos Costa: `carlos-augusto.costa@thyssenkrupp.com`.

É possível agendar o dia do mês, dia da semana, vários dias ou todos os dias. Ou por horário, que pode ser uma hora e minuto específicos ou vários.

Os programas executados neste formato devem ser salvos em `.p` e não podem ter nenhuma entrada ou saída de dados (tela teclado) e o ultimo comando deve ser `quit.`.
 