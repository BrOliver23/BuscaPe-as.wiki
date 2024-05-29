



![image](https://github.com/BrOliver23/BuscaPe-as/assets/159495601/eaf3bfad-6e6a-4e17-8a58-c3a169a1fbc1)



## Caso de uso: UC02 - Pesquisar para saber sobre a peça desejada
| Campo| Descrição |
|------|-----------------------|
| Requisitos Relacionados | UR-2 Como um Usuário, quero poder acessar informações técnicas detalhadas sobre as peças, como especificações e compatibilidade, para que eu possa garantir a precisão e adequação das peças escolhidas. |
|Descrição Detalhada| O usuário realiza uma pesquisa na aba de pesquisa do site para obter informações detalhadas sobre uma peça específica. |
|Pré-Condições|  O usuário deve inserir informações na barra de pesquisa e pressionar a lupa ou a tecla “Enter”.|
|Pós-Condição de Sucesso| O usuário obtém informações relevantes sobre a peça pesquisada.|
|Pós-Condição de Falha| Caso a pesquisa não retorne resultados, o cliente não terá informações sobre a peça.|
|Atores Principais| usuário, Profissional|
|Atores Secundários| Lojas parceiras|
|Gatilho| O usuário inicia a pesquisa na aba de pesquisa.|
|Casos Incluídos| UC05 - Informações técnicas da peça, UC03 - Comparação de peças|

### Fluxo Principal

| Passo| Ação |
|------|-----------------------|
| 1|  O usuário acessa a aba de pesquisa no site.|
| 2|  O usuário digita o nome da peça desejada na barra de pesquisa.|
| 3|  O usuário pressiona a lupa ou a tecla “Enter” para iniciar a pesquisa.|
| 4|  O sistema processa a pesquisa e exibe os resultados relevantes relacionados à peça.|
| 5|  O usuário analisa as informações exibidas, incluindo marcas comparativas, valores, revendedores e detalhes técnicos.|
| 6|  O usuário obtém as informações necessárias sobre a peça pesquisada.|

### Fluxos Alternativos

| Passo| Ação |
|------|-----------------------|
| 4.1|  Se a pesquisa não retornar resultados, o cliente recebe uma mensagem informando que a peça não foi encontrada.|
| 4.2|  O usuário pode refinar a pesquisa ou tentar novamente com termos diferentes.|
| 4.3|  Caso o sistema apresente erros durante a pesquisa, o cliente pode tentar novamente mais tarde.|


## Caso de uso: UC03 - Comparação de Peças
| Campo| Descrição |
|------|-----------------------|
| Requisitos Relacionados | UR-7 Como usuário, quero uma funcionalidade de comparação fácil de usar, permitindo que os usuários comparem várias peças lado a lado |
|Descrição Detalhada| Os usuários podem comparar várias peças lado a lado de forma fácil |
|Pré-Condições|  O usuário deve estar logado no sistema e ter acesso à funcionalidade de pesquisa.|
|Pós-Condição de Sucesso| O usuário visualiza uma comparação detalhada entre as peças selecionadas.|
|Pós-Condição de Falha| Se não houver peças selecionadas para comparação, o usuário não verá resultados..|
|Atores Principais| usuário, Profissional|
|Atores Secundários| Lojas parceiras|
|Gatilho| O usuário inicia a funcionalidade de comparação.|
|Casos Incluídos| UC02 - Pesquisar sobre a peça desejada|

### Fluxo Principal

| Passo| Ação |
|------|-----------------------|
| 1|  O usuário acessa a funcionalidade de comparação no site.|
| 2|  O usuário seleciona as peças que deseja comparar.|
| 3|  O sistema exibe uma visualização lado a lado das peças selecionadas.|
| 4|  O usuário analisa as informações comparativas, como especificações, preços e disponibilidade.|
| 5|  O usuário pode ajustar os critérios de comparação conforme necessário.|
| 6|  O usuário conclui a comparação e toma decisões informadas com base nas informações apresentadas.|

### Fluxos Alternativos

| Passo| Ação |
|------|-----------------------|
| 2.1|  Se o usuário não selecionar nenhuma peça para comparação, o sistema exibe uma mensagem informando que nenhuma peça foi escolhida.|
| 2.2|  O usuário pode adicionar ou remover peças da comparação durante o processo.|
| 2.3|  Caso ocorram erros técnicos durante a comparação, o usuário pode tentar novamente mais tarde.|

## Caso de uso: UC06 - Realizar compras
| Campo| Descrição |
|------|-----------------------|
| Requisitos Relacionados |  UR-14 Como usuário, quero ao finalizar uma compra, gostaria de receber um resumo detalhado do pedido e informações sobre o acompanhamento da entrega da peça para melhor organização.|
|Descrição Detalhada| O cliente seleciona uma peça, adiciona-a ao carrinho e finaliza a compra.|
|Pré-Condições| O cliente deve estar logado no sistema e ter realizado uma pesquisa ou navegação para encontrar a peça desejada.|
|Pós-Condição de Sucesso| A peça é adicionada ao carrinho e a compra é concluída com sucesso.|
|Pós-Condição de Falha| Se ocorrerem erros técnicos durante a operação, a peça não será adicionada ao carrinho ou a compra não será finalizada.|
|Atores Principais| usuário, Profissional|
|Atores Secundários| Lojas parceiras|
|Gatilho| O usuário seleciona a opção para adicionar a peça ao carrinho e finalizar a compra|
|Casos Incluídos| Nenhum|

### Fluxo Principal

| Passo| Ação |
|------|-----------------------|
| 1|  O usuário encontra a peça desejada através de pesquisa ou navegação.|
| 2|  O usuário seleciona a peça.|
| 3|  O usuário escolhe a opção para adicionar a peça ao carrinho.|
| 4|  O sistema processa a operação e confirma que a peça foi adicionada ao carrinho.|
| 5|  O usuário prossegue para finalizar a compra.|
| 6|  O usuário fornece informações de pagamento, endereço de entrega e conclui a compra.|

### Fluxos Alternativos

| Passo| Ação |
|------|-----------------------|
| 1.1| Se o cliente não estiver logado, o sistema solicita que ele faça login antes de adicionar a peça ao carrinho.|
| 5.1| Caso ocorram erros técnicos durante a operação, o cliente pode tentar novamente mais tarde.|



## Caso de uso: UC04 - Notificações de promoções
| Campo| Descrição |
|------|-----------------------|
| Requisitos Relacionados | UR-11 Como um usuário, quero receber notificações sobre promoções e descontos, para que eu possa aproveitar oportunidades vantajosas no momento certo.|
|Descrição Detalhada| O sistema envia notificações de promoção ao usuário.|
|Pré-Condições| O usuário deve estar registrado no sistema e ter concordado em receber notificações.|
|Pós-Condição de Sucesso| O usuário recebe a notificação de promoção.|
|Pós-Condição de Falha| Se ocorrerem erros técnicos durante o envio da notificação, o usuário não receberá a promoção.|
|Atores Principais| usuário, Profissional|
|Atores Secundários| Nenhum|
|Gatilho| O sistema detecta uma promoção válida.|
|Casos Incluídos| Nenhum|

### Fluxo Principal

| Passo| Ação |
|------|-----------------------|
| 1|  O sistema identifica uma promoção válida (por exemplo, desconto em peças).|
| 2|  O sistema seleciona os usuários elegíveis para receber a notificação de promoção.|
| 3|  O sistema envia a notificação de promoção para os usuários selecionados.|
| 4|  O usuário recebe a notificação em seu dispositivo (por exemplo, aplicativo ou e-mail).|
| 5|  O usuário pode aproveitar a promoção conforme desejado.|
| 6|  O sistema registra o envio da notificação.|

### Fluxos Alternativos

| Passo| Ação |
|------|-----------------------|
|3.1| Se o usuário não estiver registrado ou não tiver concordado em receber notificações, o sistema não enviará a promoção.|
|3.2| Caso ocorram erros técnicos durante o envio da notificação, o sistema pode tentar novamente ou registrar o erro para análise posterior.|


