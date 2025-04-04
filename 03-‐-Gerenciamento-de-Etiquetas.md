# Guia de Gerenciamento de Etiquetas

## Índice
1. [Introdução](#introdução)
2. [Acessando o Gerenciamento de PPN (antiga PLP)](#acessando-o-gerenciamento-de-plp)
3. [Criando uma Nova PPN (antiga PLP)](#criando-uma-nova-plp)
4. [Adicionando Pedidos à PPN (antiga PLP)](#adicionando-pedidos-à-plp)
5. [Enviando a PPN (antiga PLP) para os Correios](#enviando-a-plp-para-os-correios)
6. [Fluxo de Processamento Automatizado](#fluxo-de-processamento-automatizado)
7. [Ações Disponíveis na PPN (antiga PLP)](#ações-disponíveis-na-plp)
8. [Imprimindo Etiquetas de Envio](#imprimindo-etiquetas-de-envio)
9. [Tratamento de Erros](#tratamento-de-erros)
10. [Perguntas Frequentes](#perguntas-frequentes)

## Introdução

O módulo Correios CWS para Magento permite a geração de etiquetas de envio e gerenciamento de PPN (antiga PLP atual Pré-Postagem Nacional) diretamente da sua loja, integrando-se com os serviços dos Correios. Este guia detalha o processo completo de criação, gerenciamento e impressão de etiquetas.

## Acessando o Gerenciamento de PPN (antiga PLP)

Para gerenciar suas PPN (antiga PLP e etiquetas, siga o caminho:

1. Acesse o painel administrativo do Magento
2. Navegue para **Vendas** > **Correios CWS** > **Gerenciamento de PPN (antiga PLP)**

![Acesso ao Gerenciamento de PPN (antiga PLP)](https://github.com/user-attachments/assets/d3e674ba-aa8e-4c32-bb0e-8b572af5ef7e)

*Figura 1: Acesso ao menu de Gerenciamento de PPN (antiga PLP)*

Você será direcionado ao dashboard de gerenciamento, onde poderá visualizar todas as PPN (antiga PLP) existentes e criar novas.

![Dashboard do Gerenciamento de PPN (antiga PLP)](https://github.com/user-attachments/assets/1f89e16d-b4d7-4dd5-be19-7ca47319da3b)

*Figura 2: Dashboard do Gerenciamento de PPN (antiga PLP)*

## Criando uma Nova PPN (antiga PLP)

Para criar uma nova PPN (antiga PLP), siga estes passos:

1. No dashboard de Gerenciamento de PPN (antiga PLP), clique no botão **Adicionar Nova PPN (antiga PLP)** localizado no canto superior direito da tela
2. Preencha as informações básicas da PPN (antiga PLP):
   - Nome (opcional)
   - Data de postagem (geralmente a data atual)
   - Observações (opcional)

![Nova PPN (antiga PLP) Criada](https://github.com/user-attachments/assets/b18c698f-5276-49cc-ac56-7aef874ec67d)

*Figura 3: Formulário de nova PPN (antiga PLP)*

3. Clique em **Salvar** para criar a PPN (antiga PLP)

> **DICA**: Criar PPN (antiga PLP separadas por tipo de serviço (SEDEX, PAC, etc.) pode facilitar o gerenciamento e organização das postagens.

## Adicionando Pedidos à PPN (antiga PLP)

Após criar uma PPN (antiga PLP), você precisa adicionar os pedidos que serão incluídos nesta lista de postagem:

1. Na tela de edição da PPN (antiga PLP), clique em **Selecionar Pedidos**

![Seleção de Pedidos](https://github.com/user-attachments/assets/d04b4d3a-70d8-4666-a095-416554c2a75e)

*Figura 4: Tela de seleção de pedidos*

> **IMPORTANTE**: Apenas pedidos que estejam nos status configurados em "Status Permitidos para Criar Etiquetas" na seção Configurações de PPN (antiga PLP) serão exibidos nesta lista. Se um pedido não aparece, verifique se ele está em um dos status permitidos.

2. Marque as caixas de seleção dos pedidos que deseja adicionar à PPN (antiga PLP)

3. Clique em **Adicionar Pedidos Selecionados**

![Adicionar Pedidos Selecionados](https://github.com/user-attachments/assets/6e0e50d0-b477-4f3c-9b4d-3dac4fb60aa7)
*Figura 5: Adicionando pedidos selecionados à PPN (antiga PLP)*

4. Os pedidos selecionados serão adicionados à lista da PPN (antiga PLP)

![Pedido Associado](https://github.com/user-attachments/assets/52641837-2dee-40c2-98bd-465f84daa7eb)

*Figura 6: PPN (antiga PLP) com um pedido já associado*

## Enviando a PPN (antiga PLP) para os Correios

Quando terminar de adicionar todos os pedidos à PPN (antiga PLP), você deve enviá-la para o serviço web dos Correios:

1. Na seção superior da tela de edição da PPN (antiga PLP), selecione **Sim** na opção **Enviar Para Serviço Web dos Correios**

![Enviar Para Serviço Web](https://github.com/user-attachments/assets/fd7ad179-198b-432f-890d-cb5a8a7a92f6)

*Figura 7: Opção para enviar a PPN (antiga PLP) ao serviço web dos Correios*

2. Clique em **Salvar** para confirmar o envio

3. Aguarde o processamento pelo cron do sistema

> **IMPORTANTE**: Após definir "Enviar Para Serviço Web dos Correios" como "Sim" e salvar a PPN (antiga PLP), o sistema processará o envio automaticamente através do cron. Não é necessário realizar nenhuma ação adicional. O tempo de processamento pode variar dependendo da configuração do seu cron e do número de pedidos na PPN (antiga PLP).

## Fluxo de Processamento Automatizado

O módulo executa automaticamente uma série de processos para completar a geração das etiquetas. A seguir, uma explicação do fluxo que ocorre em segundo plano:

### 1. Coleta de Dados do Pedido

O sistema coleta todos os dados necessários do pedido, incluindo informações do destinatário, endereço de entrega, dimensões e peso do pacote.

![Coleta de Dados](https://github.com/user-attachments/assets/923bd76d-15be-4696-8e7c-151429fdcb89)

*Figura 8: Processo de coleta de dados do pedido*

### 2. Envio dos Dados aos Correios

Os dados coletados são enviados ao webservice dos Correios para validação e processamento inicial.

![Submit dos Dados](https://github.com/user-attachments/assets/3191ee8e-ab48-48a1-bf9e-df3e8182e27f)

*Figura 9: Envio dos dados ao serviço dos Correios*

### 3. Requisição do Recibo do Item

Após o processamento inicial, o sistema solicita o recibo do item aos Correios.

![Request Label](https://github.com/user-attachments/assets/21d56756-dbc3-4efe-963b-a1f52782f241)

*Figura 10: Requisição do recibo do item*

### 4. Download da Etiqueta

Com o recibo disponível, o sistema faz o download da etiqueta de envio.

![Download da Etiqueta](https://github.com/user-attachments/assets/4fa534c9-1ab9-4430-93a6-06d06effdb46)

*Figura 11: Processo de download da etiqueta*

> **NOTA**: Como o processo de criação de etiqueta é assíncrono, pode ser que no momento da solicitação de download, a etiqueta ainda não esteja pronta. Não se preocupe, o módulo tratará isso automaticamente e fará novas tentativas para obtê-la.

### 5. Criação da Entrega no Magento

Finalmente, o sistema cria automaticamente a entrega (shipment) no Magento, associando o código de rastreamento recebido dos Correios.

![Criação da Entrega](https://github.com/user-attachments/assets/297101cf-2127-4bcd-ba01-164de29f3d81)

*Figura 12: Criação da entrega no Magento*

## Ações Disponíveis na PPN (antiga PLP)

Após o processamento completo da PPN (antiga PLP), você pode executar diversas ações a partir do dashboard de gerenciamento:

![Ações da PPN (antiga PLP)](https://github.com/user-attachments/assets/1276d59f-1f53-4ef2-bfc2-f07e5c3ea3e5)

*Figura 13: Ações disponíveis para uma PPN (antiga PLP) processada*

### Documentos Disponíveis

- **Baixar Declaração**: Obtém a declaração de conteúdo solicitada pelos Correios (utilizada em caso de ausência de nota fiscal)
- **Baixar Relatório de Totais de Envio**: Gera um PDF com a descrição de quantos pedidos existem para cada um dos métodos de envio
- **Baixar Relatório de Envio**: Gera um PDF com o relatório de cada pedido, código de rastreamento e nome presentes na PPN (antiga PLP)

> **DICA**: O Relatório de Envio é útil para conferência no momento da postagem física nos Correios, pois contém todos os códigos de rastreamento organizados por pedido.

## Imprimindo Etiquetas de Envio

Existem duas formas de obter e imprimir as etiquetas de envio:

### Método 1: Impressão Individual

1. Acesse **Vendas** > **Pedidos**
2. Abra o pedido desejado
3. Navegue até a aba "Entregas"
4. Clique no botão "Imprimir Etiqueta de Envio"

### Método 2: Impressão em Lote

1. Acesse **Vendas** > **Pedidos** (ou **Vendas** > **Postagens**)
2. Selecione os pedidos para os quais deseja imprimir etiquetas
3. No menu suspenso de ações em massa, selecione "Imprimir Etiquetas de Envio"
4. Clique em "Enviar" para gerar as etiquetas

![Imprimir Etiquetas de Envio](https://github.com/user-attachments/assets/44eef4ae-d37c-42a5-996d-b7d81bc9dc60)

*Figura 14: Opção para imprimir etiquetas de envio em lote*

> **DICA**: A impressão em lote é ideal quando você precisa preparar várias encomendas de uma só vez, economizando tempo no processo de expedição.

## Tratamento de Erros

Em alguns casos, podem ocorrer erros durante o envio dos dados aos Correios. Quando isso acontece:

1. O campo "Mensagem de erro" será preenchido com a informação do erro retornado pelos Correios

![Erro no Submit ao CWS](https://github.com/user-attachments/assets/3eb1a450-d6e7-4539-8209-322e694d9f82)
*Figura 15: Exemplo de mensagem de erro no processo de envio*

2. Analise o erro e realize as correções necessárias (seja no pedido ou na configuração do módulo)

3. Remova o pedido problemático da PPN (antiga PLP) atual clicando no botão "Remover" na coluna "Ação"

4. Após corrigir o problema, adicione o pedido a uma nova PPN (antiga PLP) e siga o fluxo normal de processamento

### Erros Comuns e Soluções

| Erro | Possível Causa | Solução |
|------|----------------|---------|
| Endereço inválido | CEP incorreto ou não encontrado | Verificar e corrigir o CEP do destinatário |
| Peso excedido | Peso do pacote maior que o permitido | Dividir em mais pacotes ou escolher outro serviço |
| Dimensões inválidas | Dimensões fora do padrão aceito | Ajustar embalagem ou escolher outro serviço |
| Contrato não permite serviço | Serviço não contratado | Verificar serviços disponíveis no contrato |
| Dados do remetente incompletos | Configuração incompleta | Completar dados do remetente nas configurações |

## Perguntas Frequentes

**P: Quanto tempo leva para as etiquetas serem geradas após enviar a PPN (antiga PLP)?**  
R: O tempo pode variar dependendo da quantidade de pedidos e da resposta dos servidores dos Correios. Geralmente, em condições normais, o processo completo leva de 5 a 15 minutos.

**P: O que fazer se uma etiqueta não for gerada mesmo após várias horas?**  
R: Verifique os logs de erro do módulo, remova o pedido da PPN (antiga PLP) atual e tente adicionar a uma nova PPN (antiga PLP).

**P: É possível adicionar pedidos com diferentes métodos de envio (SEDEX, PAC) na mesma PPN (antiga PLP)?**  
R: Sim, é possível.

**P: O que acontece se eu não imprimir a etiqueta no mesmo dia da geração?**  
R: As etiquetas geradas ficam armazenadas no sistema e podem ser impressas posteriormente, mas é recomendável que a postagem seja feita dentro do prazo acordado com os Correios para evitar inconsistências de data.

**P: Os pedidos são automaticamente marcados como enviados após a geração da etiqueta?**  
R: Sim, o módulo cria automaticamente a entrega (shipment) no Magento, atualizando o status do pedido conforme a configuração do seu sistema.