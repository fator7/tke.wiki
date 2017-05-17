Em função de um bug interno do StarWeb Framework, os campos de formulário do tipo `textarea` exigem um tratamento especial para que sejam corretamente salvos e recuperados do banco de dados. Este artigo se resume em três partes:

1. Como tratar o `textarea` antes de submeter o `form`
2. Como salvar o conteúdo recebido do `textarea` utilizando um `get-value`
3. Como exibir o conteúdo do `textarea` ao recuperá-lo do banco de dados

# 1. Como tratar o `textarea` antes de submeter o `form`

É necessário importar um script específico para isto:

    <script type="text/javascript" src="/ait/javascript/URLEncoding.js"></script>

Antes do `submit` do `form`, avalie o ponto mais adequado para inserir este código. Ele irá fazer uma codificação gambiarrenta. Supondo que o `textarea` em questão tenha o `id="parecer"`, o código que deve executar *antes* do `submit` (e possivelmente *depois* das validações) é:

    var value = $("#parecer").val();
    value = EncodeURL('urlenc', value);
    value = encodeURIComponent(value);
    $("#parecer").val(value);

> Não me pergunte o que isto está fazendo que eu não sei! Só sei que é assim! 😆 (Chicó)

# 2. Como salvar o conteúdo recebido do `textarea` utilizando um `get-value` 

É necessário fazer o `URL-DECODE` do conteúdo recebido. Supondo que queiramos salvar o conteúdo do campo `parecer` na tabela `incidente`:

    assign incidente.parecer = URL-DECODE(trim(get-value("parecer"))).

# 3. Como exibir o conteúdo do `textarea` ao recuperá-lo do banco de dados

Para recuperar os dados salvos no banco de dados e exibir novamente no `textarea`, podemos usar o seguinte comando:

    replace(URL-DECODE(incidente.parecer), "ÏA", chr(10))

Ou se quiser exibir o conteúdo diretamente no `HTML`:

    replace(URL-DECODE(incidente.parecer), "ÏA", '<br>')

> Aparentemente aquele JavaScript do além codifica as quebras de linha como `ÏA`. Por quê? Num sei. 😞
> É isto! Tchau! 😀