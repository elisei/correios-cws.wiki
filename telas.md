![Seção Loja -> Configuração](https://github.com/user-attachments/assets/757f653a-8121-45ec-a035-0ebca7cc58a2)

![Seção Loja -> Configuração -> Métodos de Entrega](https://github.com/user-attachments/assets/f4ee6947-b930-475b-a4ec-a6f36a4c0f67)

![Correios -> Credencias (1º acesso)](https://github.com/user-attachments/assets/fbc10f7d-a8ab-451b-9ddb-8c1cb630d71e)

![Correios -> Credencias (Visão após salvar dados de credenciais)](https://github.com/user-attachments/assets/5fc9cd2d-85ee-443c-9de5-fb69c3d54e8f)

![Correios -> Credencias (Visão após após testar a credencial, cenário de sucesso)(https://github.com/user-attachments/assets/c5b3b669-e50e-47d7-afb8-61138a2742d0)

![Correios (Novas opções de configuração são habilitadas após validar sua credencial)](https://github.com/user-attachments/assets/9af416bc-39cd-4c89-a77a-291c3b3dbfd4)

![Correios -> Configuração Básica](https://github.com/user-attachments/assets/99e7e8b2-166c-454b-bedd-09330d63f907)

![Correios -> Configurações de Método - Antes de Atualizar serviços](https://github.com/user-attachments/assets/b9bb1361-4afa-48b5-bd14-d78e35c8c0e6)

![Correios -> Configurações de Método - Tela de Sucesso após Atualizar serviços]](https://github.com/user-attachments/assets/7430ac49-05eb-4aa8-a4ec-9b09587caf5b)

![Correios -> Configurações de Método - Dados de serviços carregados](https://github.com/user-attachments/assets/e07ef8e4-2980-41e8-bf05-f7e703f36d10)

![Correios -> Configurações de Serviços](https://github.com/user-attachments/assets/c4f2aeef-961b-4905-bdf9-f026e8aaa8be)

![[Correios -> FallBack](https://github.com/user-attachments/assets/00979cd8-36c7-48c0-806e-6be1a271d5c7)

![Correios -> Configurações de PLP](https://github.com/user-attachments/assets/63606bfd-5b87-49f1-b8b7-b9e4a1eee4c5)

![Correios -> Configurações de PLP dados do Rementente](https://github.com/user-attachments/assets/c4fed868-5bde-455b-b663-2ebdf79a8a2e)

## Gerenciando Etiquetas

![Vendas -> Correios CWS -> Gerenciamento de PLP](https://github.com/user-attachments/assets/d3e674ba-aa8e-4c32-bb0e-8b572af5ef7e)

![Vendas -> Correios CWS -> Gerenciamento de PLP -> Dashboard](https://github.com/user-attachments/assets/1f89e16d-b4d7-4dd5-be19-7ca47319da3b)

![Vendas -> Correios CWS -> Gerenciamento de PLP -> Dashboard](https://github.com/user-attachments/assets/1f89e16d-b4d7-4dd5-be19-7ca47319da3b)

![Gerenciamento de PLP -> Nova PLP criada](https://github.com/user-attachments/assets/b18c698f-5276-49cc-ac56-7aef874ec67d)

![Gerenciamento de PLP -> Seleção de Pedidos](https://github.com/user-attachments/assets/d04b4d3a-70d8-4666-a095-416554c2a75e)
(aqui colocar nota para explicar que apenas pedidos que estejam no status que selecionou será exibido)

![Gerenciamento de PLP -> Seleção de Pedidos -> Adicionar Pedidos Selecionados](https://github.com/user-attachments/assets/6e0e50d0-b477-4f3c-9b4d-3dac4fb60aa7)

![Gerenciamento de PLP -> Exemplo com um Pedido já associado](https://github.com/user-attachments/assets/52641837-2dee-40c2-98bd-465f84daa7eb)

![Gerenciamento de PLP -> Enviar Para Serviço Web dos Correios](https://github.com/user-attachments/assets/fd7ad179-198b-432f-890d-cb5a8a7a92f6)
Esse processo deve ser feito quando terminar de criar sua plp, após definir o "Enviar Para Serviço Web dos Correios" como sim, deve salvar o a PLP e aguarda o cron atuar.

## Acompanhando etapas do cron
Todos os processos aqui descritos são automatizados, isso é apenas uma explicação do fluxo.

O primeiro processo é coletar os detalhes de envio do pedido
![Coleta de dados](https://github.com/user-attachments/assets/923bd76d-15be-4696-8e7c-151429fdcb89)

Após coleta, é feito o envio dos dados aos correios e recebimento de algumas informações
![Submit](https://github.com/user-attachments/assets/3191ee8e-ab48-48a1-bf9e-df3e8182e27f)

Após o submit, é feita a requisição para obter o recibo do item
![Request Label](https://github.com/user-attachments/assets/21d56756-dbc3-4efe-963b-a1f52782f241)

Obtido o recibo é feito o download da etiqueta
![image](https://github.com/user-attachments/assets/4fa534c9-1ab9-4430-93a6-06d06effdb46)
Colocar nota sobre: atenção como o processo de criação de etiqueta é assincrono, pode ser que no momento que faça a solicitação de download a etiqueta pode ainda não estar pronta. Não se preocupe se isso ocorrer o módulo já trata isso e fará novas tentativas para a obter.

Feito o download, o próximo processo executado pelo cron é criar a entrega na Magento
![image](https://github.com/user-attachments/assets/297101cf-2127-4bcd-ba01-164de29f3d81)

### Ações da PLP
Após o processamento da PLP você poderá executar algumas ações
![Ações da PLP](https://github.com/user-attachments/assets/1276d59f-1f53-4ef2-bfc2-f07e5c3ea3e5)
- Baixar Declaração (é a declaração de conteúdo solicitada pelos correios em caso de ausência de nota fiscal)
- Baixar Relatório de Totais de Envio (PDF com descriação de quantos pedidos tem para cada um dos métodos)
- Baixar Relatório de Envio (PDF com relatório de cada pedido, tracking code e nome presentes na PLP)

### Como obter a etiqueta
Você poderia fazer individualizado entrando na entrega criada ou, indo para a seção vendas -> pedidos (ou ainda vendas -> postagens) selecionar os pedidos e em ações clicar em imprimir etiquetas de envio
![imprimir etiquetas de envio](https://github.com/user-attachments/assets/44eef4ae-d37c-42a5-996d-b7d81bc9dc60)


### Erros e tratamentos
Após a coleta os dados são enviados aos correios que analisam e retorna, em caso de erro o campo Mensagem de erro, será populado com a informação.
![Submit ao CWS](https://github.com/user-attachments/assets/3eb1a450-d6e7-4539-8209-322e694d9f82)



Você deve analisar o erro então editar o pedido ou a configuração do módulo então remover esse pedido da PLP clicando no botão "Remover" da última coluna ("Ação") dos pedidos associados.


Após tratar o erro você deve abrir uma nova PLP e adicionar o pedido já tratado e então seguir o fluxo normal.
