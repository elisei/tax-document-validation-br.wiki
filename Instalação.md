# Instalação
> :warning: **Atenção**: esse módulo tem versões específicas para Magento 2.3.x e 2.4.x
Antes de prosseguir com sua instalação recomendamos a verificação da [compatibilidade](Compatibilidades) de sua versão.

## Via composer
<details>
<summary>Magento 2.4.x</summary>
<p>

``` sh
composer require o2ti/tax-document-validation-br:100.1.*
```

</p>
</details>
<details>
<summary>Magento 2.3.x</summary>
<p>

``` sh
composer require o2ti/tax-document-validation-br:100.0.*
```

</p>
</details>

Após a instalação registre o módulo e faça a compilação 
``` sh
bin/magento setup:upgrade
bin/magento setup:di:compile
```
E se seu site estiver em produção faça o deploy de conteúdo
``` sh
bin/magento setup:static:deploy
```
## Instalação Manual (upload de arquivos)
Faça o download do módulo
<details>
<summary>Magento 2.4.x</summary>
<p>

[Clicando aqui](https://github.com/elisei/tax-document-validation-br/archive/refs/heads/Magento@2.4.zip)

</p>
</details>
<details>
<summary>Magento 2.3.x</summary>
<p>

[Clicando aqui](https://github.com/elisei/tax-document-validation-br/archive/refs/heads/Magento@2.3.zip)


</p>
</details>

- Descompacte os arquivos em uma pasta de nome O2TI
- Dentro dessa pasta crie a pasta TaxDocumentValidationBr
Será dentro dessa pasta que ficará o conteúdo do módulo.

Após isso em seu servidor acesse a root do projeto, e então a pasta app, dentro da pasta crie ou acesse a pasta code, para então enviar a pasta O2TI. 
O caminho completo do módulo na sua loja ficará:
app/code/O2TI/TaxDocumentValidationBr


## Compatibilidades

### Magento 2.4.x - Tag's  100.1.*
Módulo testado nas versões 2.4.0 até 2.4.3-p1

### Magento 2.3.x - Tag's  100.0.*
Módulo testado nas versões 2.3.0 até 2.3.7-p2

