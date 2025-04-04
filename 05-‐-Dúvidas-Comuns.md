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