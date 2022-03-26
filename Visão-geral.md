Por padrão o Magento 2 não atende a necessidade dos lojistas em exibir as opções de parcelamento no catálogo de produtos. Então desenvolvi um módulo que implementa esta funcionalidade...

O módulo foi desenvolvido pensando na praticidade e garantindo o seu funcionamento da maneira mais simples possível, sem esquecer dos padrões e melhores práticas de desenvolvimento na plataforma Magento 2.

## Instalação
> - `composer require backendorf/module-installment`
> - `bin/magento setup:upgrade && bin/magento setup:di:compile`
> - Navegue até "Lojas->Configuração->Backendorf->Installment" e configure as opções.
> - Limpe o cache.

## Funcionalidades do módulo:

### Parcelamento
- Quantidade máxima de parcelas;
- Valor mínimo da parcela;
- Mostrar todas as opções de parcelamento na página de produto;
- Tipo de cálculo de juros (simples ou composto);
- Percentual de juros sobre cada parcela (até a 12º);
- Mostrar sempre a 1º parcela;
- Mostrar a parcela mais baixa no carrinho;
- Notificar o desenvolvedor sobre erros;

### Descontos
- Nome e percentual do desconto;
- Descontos múltiplos;

### Layout de exibição
*"O layout dos preços é facilmente editado via painel."*
- Na página de categoria;
- Nos resultados de busca;
- Na página do produto;
- Template de desconto;
- No carrinho;
- Template para todas as opções de parcelamento;
- Texto com/sem juros;

#### Como é a configuração

![](https://davibackendorf.github.io/assets/images/parcelamento/galeria/config/Geral.jpg)
![](https://davibackendorf.github.io/assets/images/parcelamento/galeria/config/Templates%20parte%201.jpg)
![](https://davibackendorf.github.io/assets/images/parcelamento/galeria/config/Templates%20parte%202.jpg)
![](https://davibackendorf.github.io/assets/images/parcelamento/galeria/config/Juros.jpg)
![](https://davibackendorf.github.io/assets/images/parcelamento/galeria/config/Descontos.jpg)


#### Como fica na loja

![](https://davibackendorf.github.io/assets/images/parcelamento/galeria/frontend/P%C3%A1gina%20do%20Produto.jpg)

![](https://davibackendorf.github.io/assets/images/parcelamento/galeria/frontend/Produto.jpg)

![](https://davibackendorf.github.io/assets/images/parcelamento/galeria/frontend/Carrinho.jpg)

![](https://davibackendorf.github.io/assets/images/parcelamento/galeria/frontend/All%20Installments.jpg)

