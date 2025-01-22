# Instalação

## Antes de iniciar

É recomendável que faça um backup completo de sua loja e banco de dados antes de iniciar.

## Métodos de instalação

O método recomendado é via Composer, no entanto, caso queira, também é possível fazer uma instalação com upload manual ou ainda via Git clone.

### Via Composer

Na pasta do projeto execute:

<details>
<summary>
<i>Para Magento 2.4+</i>
</summary>

```ssh
composer require o2ti/sigep-web-carrier
```
</details>

Após a instalação pelo Composer, execute os seguintes comandos:

```sh
bin/magento setup:upgrade
bin/magento setup:di:compile
```
