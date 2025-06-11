## Qual a API usada
O módulo, embora tenha referências do SigepWeb já não faz mais uso dessa API e sim a PPN ou CWS, uma nova API disponível pelos Corrreios.

## Compatibilidade
Por hora apenas Magento ou Adobe Commerce maior ou igual 2.4.

## Como criar regras de frete grátis

<details>
<summary>
<i>Regra geral por preço</i>
</summary>

Para criar uma regra de frete grátis apenas analisando o preço total do carrinho.

Acesse
> Marketing -> Regras de preço do carrinho

![image](https://github.com/user-attachments/assets/d42af863-b8b4-48a8-9f76-8671f47c4277)

Clique em Adicionar nova regra

![image](https://github.com/user-attachments/assets/c0988f0c-ebc7-42d3-8436-75e3f7f143e4)

Em condições coloque maior ou igual a valor que escolher

![image](https://github.com/user-attachments/assets/7e2c1c99-aee4-446d-9e2c-9e428810e62b)

Em ações, defina frete grátis como "Para envio com os itens correspondentes"
![image](https://github.com/user-attachments/assets/c11ccbbd-0e4c-46e9-b536-8cbf38876cdb)

Salve e aplique a regra

</details>


<details>
<summary>
<i>Regra geral por preço mas limitado a faixa de CEP</i>
</summary>

Para criar uma regra de frete grátis apenas analisando o preço total do carrinho.

Acesse
> Marketing -> Regras de preço do carrinho

![image](https://github.com/user-attachments/assets/d42af863-b8b4-48a8-9f76-8671f47c4277)

Clique em Adicionar nova regra

![image](https://github.com/user-attachments/assets/c0988f0c-ebc7-42d3-8436-75e3f7f143e4)

Em condições coloque a faixa inicial e final do CEP e o valor que escolher
![image](https://github.com/user-attachments/assets/c8dec068-6b56-449d-8d47-3ec2c3f4696c)


Em ações, defina frete grátis como "Para envio com os itens correspondentes"
![image](https://github.com/user-attachments/assets/c11ccbbd-0e4c-46e9-b536-8cbf38876cdb)

Salve e aplique a regra

</details>


<details>
<summary>
<i>Para SKU específico</i>
</summary>

Para criar uma regra de frete grátis apenas analisando o preço total do carrinho.

Acesse
> Marketing -> Regras de preço do carrinho

![image](https://github.com/user-attachments/assets/d42af863-b8b4-48a8-9f76-8671f47c4277)

Clique em Adicionar nova regra

![image](https://github.com/user-attachments/assets/c0988f0c-ebc7-42d3-8436-75e3f7f143e4)

Em condições insira seu SKU, limite ou não a quantidade no carrinho

![image](https://github.com/user-attachments/assets/18b2297f-7711-4fa8-87b0-15bf130dffed)

Em ações, defina frete grátis como "Para envio com os itens correspondentes"
![image](https://github.com/user-attachments/assets/c11ccbbd-0e4c-46e9-b536-8cbf38876cdb)

Salve e aplique a regra

</details>

## Aplicação do rastreio
O módulo só irá iniciar a gestão de entrega caso o pedido esteja no status "complete", conforme definido em https://github.com/elisei/sigep-web-carrier/blob/main/etc/di.xml#L35

## Valor divergente

Nosso módulo trabalha com o cálculo para a sua embalagem de envio mais o peso real dos produtos comprados. Por tanto verifique sua embalagem cadastrada no módulo.

Caso ache interessante personalize com caixas de maiores/menores dimensões.

## Como instalar o módulo

Você pode instalar o módulo de três maneiras diferentes:

<details>
<summary>
<i>Via Composer (Recomendado)</i>
</summary>

```sh
composer require o2ti/sigep-web-carrier
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento setup:static-content:deploy -f
bin/magento cache:enable
bin/magento cache:flush
```
</details>

<details>
<summary>
<i>Instalação Manual</i>
</summary>

1. Baixe o arquivo ZIP do módulo no [repositório oficial](https://github.com/o2ti/sigep-web-carrier/releases)
2. Descompacte o arquivo e copie todo o conteúdo para o diretório `app/code/O2TI/SigepWebCarrier/` da sua instalação do Magento
3. Execute os seguintes comandos:

```sh
bin/magento module:enable O2TI_SigepWebCarrier
bin/magento setup:upgrade
bin/magento setup:di:compile
bin/magento setup:static-content:deploy -f
bin/magento cache:enable
bin/magento cache:flush
```
</details>

## Como verificar se o módulo está instalado corretamente

Para verificar se o módulo foi instalado corretamente:

1. Acesse o painel administrativo do Magento
2. Navegue para **Vendas** > **Correios CWS** > **Gerenciamento de PPN (antiga PLP)**
3. Se você conseguir visualizar a página de gerenciamento, o módulo está instalado corretamente

Alternativamente, você pode verificar via linha de comando:

```sh
bin/magento module:status O2TI_SigepWebCarrier
```

## Quanto tempo leva para as etiquetas serem geradas após enviar a PPN (antiga PLP)?

O tempo pode variar dependendo da quantidade de pedidos e da resposta dos servidores dos Correios. Geralmente, em condições normais, o processo completo leva de 5 a 15 minutos.

## O que fazer se uma etiqueta não for gerada mesmo após várias horas?

Verifique os logs de erro do módulo, remova o pedido da PPN (antiga PLP) atual e tente adicionar a uma nova PPN (antiga PLP).

## É possível adicionar pedidos com diferentes métodos de envio (SEDEX, PAC) na mesma PPN (antiga PLP)?

Sim, é possível.

## O que acontece se eu não imprimir a etiqueta no mesmo dia da geração?

As etiquetas geradas ficam armazenadas no sistema e podem ser impressas posteriormente, mas é recomendável que a postagem seja feita dentro do prazo acordado com os Correios para evitar inconsistências de data.

## Os pedidos são automaticamente marcados como enviados após a geração da etiqueta?

Sim, o módulo cria automaticamente a entrega (shipment) no Magento, atualizando o status do pedido conforme a configuração do seu sistema.

## Como resolver o erro de validação de credenciais?

- Verifique se está usando o token correto (não a senha de acesso web)
- Confirme se o ambiente selecionado corresponde às credenciais fornecidas

## Por que os serviços não aparecem após configurar as credenciais?

- Clique em "Atualizar Serviços" para buscar os serviços disponíveis
- Verifique se os serviços estão ativos em seu contrato com os Correios

## O que fazer em caso de falha no cálculo de frete?

- Verifique se os produtos possuem peso e dimensões cadastrados corretamente
- Confirme se o CEP de origem está configurado nas configurações da loja
- Ative o modo debug para analisar os logs de erro

## Por que minhas etiquetas não estão sendo geradas?

- Verifique se todos os dados do remetente estão preenchidos corretamente
- Confirme se o status do pedido está entre os permitidos para geração de etiquetas

## O que é o modo Fallback e quando devo utilizá-lo?

O modo de contingência (Fallback) é utilizado quando a API dos Correios está indisponível. Ele permite que sua loja continue calculando fretes mesmo quando o serviço dos Correios estiver fora do ar, utilizando uma tabela de preços local.

## Como atualizo os serviços disponíveis dos Correios?

Na seção "Configuração de Métodos", clique no botão "Atualizar Serviços" para buscar e atualizar os serviços disponíveis pela API dos Correios. Recomendamos executar esta ação periodicamente para manter os serviços atualizados.

## O pedido não está aparecendo na lista para adicionar à PPN (antiga PLP). O que pode ser?

Apenas pedidos que estejam nos status configurados em "Status Permitidos para Criar Etiquetas" na seção Configurações de PPN (antiga PLP) serão exibidos nesta lista. Se um pedido não aparece, verifique se ele está em um dos status permitidos.

## Como posso imprimir várias etiquetas de uma só vez?

Você pode imprimir etiquetas em lote através de:
1. Acesse **Vendas** > **Pedidos** (ou **Vendas** > **Postagens**)
2. Selecione os pedidos para os quais deseja imprimir etiquetas
3. No menu suspenso de ações em massa, selecione "Imprimir Etiquetas de Envio"
4. Clique em "Enviar" para gerar as etiquetas

## É necessário realizar alguma ação adicional após marcar "Enviar Para Serviço Web dos Correios" como "Sim"?

Não, o sistema processará o envio automaticamente através do cron. Não é necessário realizar nenhuma ação adicional. O tempo de processamento pode variar dependendo da configuração do seu cron e do número de pedidos na PPN (antiga PLP).

## Qual a diferença entre "Valor Declarado", "Mão Própria" e "Aviso de Recebimento"?

- **Valor Declarado**: Quando ativado, o valor do seguro será adicionado automaticamente (recomendado para produtos de maior valor)
- **Mão Própria**: Adiciona o serviço de entrega em mãos ao destinatário
- **Aviso de Recebimento**: Adiciona confirmação de entrega assinada pelo destinatário

## Como resolver problemas com endereços inválidos?

Verifique e corrija o CEP do destinatário. Os Correios possuem uma validação rigorosa de endereços, e é importante que os dados estejam corretos para evitar falhas na geração de etiquetas.

## Como resolver o erro de "peso excedido"?

Divida o pedido em mais pacotes ou escolha outro serviço que suporte pesos maiores. Cada modalidade de envio dos Correios possui um limite de peso específico.

## Como resolver o erro de "dimensões inválidas"?

Ajuste a embalagem ou escolha outro serviço. As dimensões dos pacotes devem estar dentro dos limites aceitos pelos Correios para o serviço escolhido.

## O erro "contrato não permite serviço" apareceu, o que fazer?

Verifique quais serviços estão disponíveis no seu contrato com os Correios. Nem todos os contratos incluem todos os serviços disponíveis.

## Como resolver o erro "dados do remetente incompletos"?

Complete todos os dados do remetente nas configurações do módulo. Todos os campos marcados como obrigatórios precisam ser preenchidos para a geração correta das etiquetas.

## Como é obtido os atributos de altura, largura e comprimento?

Os dados de altura, largura e comprimento são obtidos da CAIXA que cadastrada, ou seja o objeto que você posta é calculado pela caixa que você irá utilizar. Já o calculo da caixa é baseado no Peso do produto.

## Como personalizar o calculo da caixa usada?

Você pode personalizar a seleção da caixa que será enviado o produto para tanto faça um plugin para as funções findPackageByWeight() de https://github.com/elisei/correios-cws/blob/a959d7efd2a07a23da542991793c5df1f6891777/Model/Carrier.php#L736 https://github.com/elisei/correios-cws/blob/a959d7efd2a07a23da542991793c5df1f6891777/Model/Plp/SigepWebDataFormatter.php#L205