# SupplyFlow

Pode acessar o produto através do link [SupplyFlow](https://supply-flow.vercel.app/).

## Objetivo

<p align="justify"> O objetivo principal do SupplyFlow é capacitar as empresas a atingir um nível superior operacional, fornecendo um sistema inteligente para otimizar seus processos de gerenciamento de estoque e cadeia de suprimentos. O software visa simplificar a tomada de decisões, melhorar a visibilidade da cadeia de suprimentos e aumentar a agilidade para enfrentar os desafios em um ambiente de negócios em constante evolução. 

Mantenha o controle completo sobre todos os produtos em seu estoque. O SupplyFlow oferece insights inteligentes sobre quando e o que repor, com base nas demandas reais e nas previsões de consumo. Simplifique o processo de compras, criando listas de compras com base nos níveis de estoque e nas necessidades futuras. Tome decisões e mantenha os custos sob controle.</p>

## Contexto

<p align="justify">A aplicação desempenha um papel complementar ao conhecimento do usuário, sendo essencial que o responsável tenha proficiência em gerenciamento de estoque e suas funcionalidades. Trata-se de uma aplicação web, desenvolvida exclusivamente para este ambiente. Nossa abordagem prioriza características de confiabilidade e facilidade de manutenção, com o objetivo de proporcionar experiências mais satisfatórias no que diz respeito aos negócios e à interação com a aplicação.</p>

## Fornecedores e Produtos Padrões


### Fornecedores

| Nome do Fornecedor | Prazo de Entrega | Email                           |
| ------------------- | ----------------- | ------------------------------- |
| Bebidas             | 7 dias            | supplyflowpedidos@gmail.com     |
| Açougue             | 5 dias            | supplyflowpedidos@gmail.com     |
| Cereais             | 4 dias            | supplyflowpedidos@gmail.com     |
| Enlatados           | 3 dias            | supplyflowpedidos@gmail.com     |
| Frios               | 4 dias            | supplyflowpedidos@gmail.com     |

## Produtos

| Código     | Descrição                              | Nome do Fornecedor |
| ---------- | -------------------------------------- | ------------------- |
| BEB003     | Água Mineral 1,5L                      | Bebidas             |
| BEB004     | Suco de Uva Integral 1L               | Bebidas             |
| BEB005     | Cerveja Artesanal 500ml               | Bebidas             |
| BEB006     | Energético 250ml                       | Bebidas             |
| BEB007     | Chá Gelado de Pêssego 1L              | Bebidas             |
| BEB008     | Água de Coco 330ml                     | Bebidas             |
| BEB009     | Refrigerante de Guaraná 2L             | Bebidas             |
| BEB010     | Suco Detox 500ml                       | Bebidas             |
| ACO003     | Picanha Argentina 1kg                 | Açougue             |
| ACO004     | Linguiça Toscana 500g                  | Açougue             |
| ACO005     | Costela Bovina 1,5kg                   | Açougue             |
| ACO006     | Coxinha da Asa de Frango 800g          | Açougue             |
| ACO007     | Alcatra em Bifes 700g                  | Açougue             |
| ACO008     | Salsicha de Frango 400g                | Açougue             |
| ACO009     | Carne Moída de Patinho 500g            | Açougue             |
| ACO010     | Cordeiro em Cubos 600g                 | Açougue             |
| CER003     | Granola com Castanhas 400g             | Cereais             |
| CER004     | Flocos de Milho 500g                   | Cereais             |
| CER005     | Aveia Instantânea 300g                 | Cereais             |
| CER006     | Barra de Cereal de Frutas 200g         | Cereais             |
| CER007     | Aveia em Flocos Finos 400g             | Cereais             |
| CER008     | Mix de Cereais Integrais 350g          | Cereais             |
| CER009     | Farinha de Quinoa 250g                 | Cereais             |
| CER010     | Muesli com Frutas Secas 500g           | Cereais             |
| ENL003     | Sardinha em Óleo 125g                  | Enlatados           |
| ENL004     | Ervilhas em Conserva 300g              | Enlatados           |
| ENL005     | Atum Sólido em Óleo 170g               | Enlatados           |
| ENL006     | Milho Verde em Conserva 200g           | Enlatados           |
| ENL007     | Feijão Branco Pronto 400g              | Enlatados           |
| ENL008     | Cogumelos em Conserva 250g             | Enlatados           |
| ENL009     | Tomate Pelado em Lata 800g             | Enlatados           |
| ENL010     | Champignon Fatias 150g                 | Enlatados           |
| FRI003     | Queijo Gorgonzola 250g                 | Frios               |
| FRI004     | Salame Italiano 300g                   | Frios               |
| FRI005     | Presunto Parma Fatias Finas 100g       | Frios               |
| FRI006     | Mortadela de Peru 200g                 | Frios               |
| FRI007     | Queijo Brie 150g                       | Frios               |
| FRI008     | Pastrami de Carne Suína 250g           | Frios               |
| FRI009     | Queijo Roquefort 200g                  | Frios               |
| FRI010     | Salame de Chocolate 150g               | Frios               |

## Fluxo de Negócio

SupplyFlow visa um fluxo de negócio simples e prático para promover uma melhor experiência do usuário. Toda a operação inicia-se no pedido de compra, esse que pode ser gerado de forma manual pelo responsável do estoque ou de forma automática através de cálculos de ressuprimento pelo próprio sistema. Segue um diagrama para seu melhor entendimento.

![SupplyFlow FluxoNegocio drawio (1)](https://github.com/Tomasi/SupplyFlow/assets/61890715/74b5b503-2300-472f-8320-57410a5e2dd9)

## Geração Automática de Pedidos de Compra

O produto oferece funcionalidade para melhorar e tornar mais seguro a compra de produtos, usando diversar informações de movimentação e estoque, tirando a necessidade do responsável de aderir a verificação física de seu estoque, possibilitando assim um melhor aproveitamento de seu tempo. 

Após o sistema verificar a necessidade de compra após cada venda gerada, é gerado de forma automática um pedido de compra, esse fica disponível para aprovação na janela de pedidos do sistema, você ainda pode realizar revisões no pedido para gerir de sua forma. Seguindo assim o fluxo de aprovação e envio de e-mail ao fornecedor.

E como funciona o cálculo? Bem, primeiro é feito uma média aritmética dos movimentos de saída nos últimos 30 dias para encontrar o estoque de <i>segurança do produto</i>. Agora que temos o estoque de segurança, precisamos descobrir o ponto de ressuprimento, ou seja, a quantidade limite de estoque para uma nova compra, para isso, primeiro precisamos de tempo entre compras do produto, aqui podemos fazer uma média de dias entre compras no último mês. Agora sim podemos saber o ponto de ressuprimento através da fórmula:

PR = Dm x T + Es

Vamos usar um exemplo prático. Usaremos o Fornecedor de bebidas para esse fim, sabemos que ele possue um tempo de entrega de 7 dias, faremos compras do produto <b>Água Mineral 1,5L</b> com 150 unidades, venderemos 130 unidades. Com um tempo entre compras de 7 dias, ou seja, fazemos uma entrada desse produto a cada 7 dias. Teremos o seguinte resultado:

Média de vendas: 4

Estoque de Segurança: 7 * 4

Tempo entre Compras: 7

Ponto de Ressuprimento: MediaVendas * TempoEntreCompras + EstoqueSeguranca 

Gerando um ponto de ressuprimento de 60 unidades em estoque, se o estoque estiver abaixo dessa quantidade, o próprio sistema gera um novo pedido com a quantidade encontrada no ponto de ressuprimento, assim, gerando um novo pedido de forma automática de 60 unidades.

[Referência para o cálculo ](https://www.linkana.com/blog/como-calcular-ponto-ressuprimento/) 

## Aprovação com Envio Imediato a Fornecedores

Contatos com fornecedores podem atrasar o fluxo de trabalho, ocasionando muitas vezes em esquecimento. Pensando nisso, ao gerar uma nova aprovação de um pedido, este já é automáticamente enviado ao e-mail cadastrado do fornecedor. Tornando a operação mais ágil.

![SupplyFlow Fluxo drawio](https://github.com/Tomasi/SupplyFlow/assets/61890715/bad8c214-8c70-4a31-ac52-fd78df61d60b)

