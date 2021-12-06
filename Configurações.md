## Acesse a o painel de configurações
Após logar-se em seu painel administrativo acesse "Lojas > Configurações"

![Configuração](https://user-images.githubusercontent.com/1786389/144750767-b586ed33-fba5-47f2-a79c-a97b8e6471b9.png)

## Acesse na guia O2TI o módulo

![Validação de CPF/CNPJ](https://user-images.githubusercontent.com/1786389/144750812-90a99e8c-ebae-422e-a4ec-cadeceb55699.png)

## Escolha em qual campo deseja validar
Por padrão o módulo irá oferecer suporte a 2 campos nativos da Magento, o VatId que é um campo presente no checkout e o Taxvat que é um campo presente somente no formulário de criação de conta das páginas de clientes (customer/account).

## Em qual campo é recomendado implementar a validação?
Nossa recomendação é para uso do campo VatId, esse campo está presente em todas as etapas do checkout além disso por ser um campo atrelado a entidades de endereço seu cliente pode utilizar um login social para efetuar o cadastro.

## Configurando o VatId
- Coletar o CPF/CNPJ no formulário de endereço
  - Defina como sim para fazer uso do campo
- Verificar se é um CPF válido
  - Defina como sim para validar uma entrada do tipo CPF
- Verificar se é um CNPJ válido
  - Defina como sim para validar uma entrada do tipo CPF
> :warning: **Atenção**: Ao definir a validação de CPF e também a de CNPJ como sim ambos os valores serão permitidos no seu cadastro.

![Configuração _](https://user-images.githubusercontent.com/1786389/144839436-2b17b955-35f7-4e4f-9bde-2c7990cd59f7.png)

## Configurando o Taxvat
- Coletar o CPF/CNPJ no formulário de endereço
  - Defina como obrigatório ou opcional para fazer uso do campo
- Verificar se é um CPF válido
  - Defina como sim para validar uma entrada do tipo CPF
- Verificar se é um CNPJ válido
  - Defina como sim para validar uma entrada do tipo CPF
> :warning: **Atenção**: Ao definir a validação de CPF e também a de CNPJ como sim ambos os valores serão permitidos no seu cadastro.

![Configuração _ (1)](https://user-images.githubusercontent.com/1786389/144840356-28e493d7-2af8-4ed5-bbc1-8c0051fcba42.png)
