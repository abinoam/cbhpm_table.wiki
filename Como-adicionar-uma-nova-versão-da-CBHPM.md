**1. Criar um novo branch para as mudanças**

***

**2. Adicionar _hash_ com informações da nova versão**
```
{ 
    file_basename: "CBHPM 2020.xlsx",
    edition_name: "2020",
    header_format: {
        4 => "code",
        5 => "name",
        8 => "cir_size",
        9 => "uco",
        10 => "aux_qty",
        11 => "an_size"
    },
    start_date: "01/01/2020",
    end_date: "" 
}
```
Atentar para o formato do cabeçalho da tabela, assim como, as datas de início e fim de vigência da versão.

***

**3. Adicionar a variável da nova versão ao _hash_ VERSION_FOR_FILE**

Garantir que a chave adicionada seja igual ao nome do arquivo .xlsx da versão.

***

**4. Incrementar a versão da gem**

A versão da gem é definida no arquivo: /lib/cbhpm_table/version.rb

***

**5. Criar um pull request com as mudanças**