
Adicionando data e hora da atualização do arquivo

1. No menu **PÁGINA INICIAL** vá em **OBTER DADOS** e **CONSULTA EM BRANCO**

2. No Power Query vá em **PAGINA INICIAL** e **EDITOR AVANÇADO** e insira o seguinte código:

`
let
    

Source = Table.FromRows(Json.Document(Binary.Decompress(Binary.FromText("i44FAA==", BinaryEncoding.Base64), Compression.Deflate)), 

let _t = ((type nullable text) meta [Serialized.Text = true]) in type table [Column1 = _t]),
    
#"Changed Type" = DateTime.LocalNow()


in
    #"Changed Type"



***

## Esse código adiciona a data e hora de atualização do arquivo, independentemente da tabela calendário 
`