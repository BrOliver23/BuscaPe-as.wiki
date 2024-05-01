# REQUISITOS DE USUÁRIOS

## Must have

>UR-1 Como um usuário, quero uma interface com instruções claras sobre como comparar as peças, para que eu possa utilizar o aplicativo sem dificuldades.<br />
>UR-2 Como um profissional da área automotiva, quero poder acessar informações técnicas detalhadas sobre as peças, como especificações e compatibilidade, para que eu possa garantir a precisão e adequação das peças escolhidas.<br />
>UR-3 Como funcionário, eu quero facilidade na manuntenção do site, para maior facilidade de cuidar do mesmo.<br />
>UR-4 Como usuário, quero uma experiência de navegação simples, com categorias claras e uma barra de pesquisa proeminente para melhor usabilidade.<br />


## Should have

>UR-5 Como um usuário, quero ter acesso a avaliações de outros usuários sobre as peças, para que eu possa tomar decisões informadas com base na experiência de outros consumidores.<br />
>UR-6 Como usuário, quero que seja compatível a dispositivos móveis, para melhores chances de acessá-lo.<br />
>UR-7 Como usuário, quero uma funcionalidade de comparação fácil de usar, permitindo que os usuários comparem várias peças lado a lado.<br />
>UR-8 Como um usuário, quero ter acesso a feedback para que possa ler as experiências dos outros usuários com as peças e os vendedores.<br />
>UR-9 Como usuário, quero poder filtrar os resultados por marca, modelo e ano do veículo para melhor uso do tempo.<br />
>UR-10 Como usuário, quero ter a opção de escolher entre diferentes métodos de pagamento para melhor gerenciamento de financias.<br />



## Could have

>UR-11 Como um usuário, quero receber notificações sobre promoções e descontos, para que eu possa aproveitar oportunidades vantajosas no momento certo.<br />
>UR-12 Como usuário, eu quero segurança do site, para me sentir confiante ao usá-lo.<br />
>UR-13 Como usuário, quero quando precisar de suporte ou assistência técnica ter acesso a um chat ou canal de comunicação direta com especialistas em peças automotivas para sanar as minhas dúvidas.<br />
>UR-14 Como usuário, quero ao finalizar uma compra, gostaria de receber um resumo detalhado do pedido e informações sobre o acompanhamento da entrega da peça para melhor organização.<br />



## Would have

>UR-15 Como um usuário, quero receber atualizações relevantes sobre as peças que estou comparando, para que eu possa aprender sobre o assunto de forma clara.
>UR-16 Como usuário, eu quero uma comunidade, para ter melhor interação sobre
usuários do site.<br />
>UR-17 Como cliente frequente, desejo acumular pontos ou descontos especiais para compras futuras no aplicativo.<br />


# REQUISITOS FUNCIONAIS

| UQF-1 | Avaliação de usuários |
|------|-----------------------|
| Função | Registrar as avaliações do usuário |
|Descrição|Ao finalizar uma compra o usuário deve avaliar(0 á 5 estrelas) sua experiência com o sofware, a compra e como foi a entrega da peça comprada|
|Entradas|Avaliação do serviço do sofware, avaliação da peça recebida e avaliação da entrega|
|Origem|site|
|Saídas|identificação do equipamento, avaliação do software, equipamento e entrega|
|Destino|Área destinada a avaliação da peça solicitada|
|Ação|O usuário recebe a sua peça e confirma o seu recebimento, entrando na seção avaliações e a registrando|
|Pré-condição|Aviso de recebimento de encomenda|
|Pós-condição|Notificação com avaliação registrada|
|Efeitos Colaterais|Avaliações negativas podem influenciar as futuras decisões de compra do usuário e impactar na repetução do produto e do software|


| UQF-2 | Cadastro para conta |
|------|-----------------------|
| Função | Cadastro de conta do site|
|Descrição|O cliente deverá realizar cadastro no site para melhor perfomance|
|Entradas|Identificação do cliente, identificação da marca, modelo e ano do carro|
|Origem|Registro de dados do cliente e do carro|
|Saídas|Registro das necessidades do cliente|
|Destino|Registro geral de conta do usuário|
|Ação|O Cliente colocará suas informações no site|
|Pré-condição|Colocar informações e clicar em salvar|
|Pós-condição|Ter suas informações salvas no site|
|Efeitos Colaterais|Nenhum|


| UQF-3 | Pesquisar |
|------|-----------------------|
| Função | Pesquisar para saber sobre a peça desejada|
|Descrição|O cliente deverá realizar a pesquisa na aba pesquisar no site, digitar a peça desejada, apertar na lupa ou apertar enter no seu teclado|
|Entradas|Nome da peça|
|Origem|Usuário (Através de prestadores de serviços)|
|Saídas|informações sobre as peças pesquisada, como marcas comparativas, valores, revendedores e informaçoes técnicas|
|Destino|conta do usuário|
|Ação|O Cliente realizará pesquisas no site|
|Pré-condição|Colocar informações e clicar na lupa ou na tecla enter|
|Pós-condição|Ter o nome da peça|
|Efeitos Colaterais|Nenhum|

| UQF-4 | Fazer compras no site |
|------|-----------------------|
| Função | Comprar item |
|Descrição|O cliente deve selecionar a peça e adicionar no carrinho |
|Entradas|Identificação do cliente, identificação da marca, modelo e ano do carro|
|Origem|Registro de dados do cliente e do carro|
|Saídas|Informações da peça para o cliente|
|Destino|Base de dados de peças|
|Ação|O cliente deve comprar a peça|
|Pré-condição|Colocar endereço de entrega e informações para pagamento|
|Pós-condição|Ter suas informações salvas no site|
|Efeitos Colaterais|Nenhum|


# REQUISITOS NÃO FUNCIONAIS

### Segurança
>UNF-1 Todas as transações financeiras realizadas devem ser protegidas por criptografia.<br />
>UNF-2 Os sistemas de backup e recuperação devem estar em vigor para minimizar o tempo de inatividade em caso de falhas inesperadas.<br />
>UNF-3 A política de uso aceitável do aplicativo deve estabelecer diretrizes claras sobre comportamentos proibidos, condutas inadequadas ou uso indevido da plataforma.<br />
>UNF-4 A integração com APIs externas de fornecedores de peças automotivas deve ser segura e eficiente, garantindo a atualização constante dos dados.<br />

### Privacidade
>UNF-5 O aplicativo deve garantir que todas as informações pessoais dos usuários sejam coletadas e utilizadas de acordo com as leis de proteção de dados vigentes.<br />
>UNF-6 O site deve estar em conformidade com as regulamentações locais e internacionais relacionadas a comércio eletrônico, proteção ao consumidor e direitos digitais.<br />


### Desempenho
>UNF-7 O aplicativo deve carregar a página de comparação de preços em menos de 3 segundos.<br />
>UNF-8 O aplicativo deve ser constantemente atualizado.<br />

### Usabilidade
>UNF-9 O site deve ter uma comunidade, onde os usuários e entusiastas do assunto podem vir a se comunicar e acabar porassim se auxiliarem.<br />
>UNF-10 O site deve ser desenvolvido de forma modular e com código limpo, facilitando a manutenção e a implementação de atualizações futuras.<br />
>UNF-11 O aplicativo deve estar em conformidade com os padrões de SEO (Search Engine Optimization) para facilitar a descoberta e indexação por motores de busca.<br />
>UNF-12 O sistema de recomendação de peças automotivas no site deve levar em consideração critérios como preço, qualidade e compatibilidade com o veículo do usuário.<br />
>UNF-13 O aplicativo deve oferecer opções de personalização da experiência do usuário, como temas, preferências de exibição e notificações.<br />


### Portabilidade
>UNF-14 O site deve ser totalmente responsivo e otimizado para dispositivos móveis, garantindo uma experiência consistente e funcional em smartphones e tablets.<br />
>UNF-15 O design e layout do aplicativo devem ser responsivos, adaptando-se automaticamente a diferentes tamanhos de tela e dispositivos móveis.<br />


### Escalabilidade
>UNF-16  o site deve permitir escalabilidade fácil e eficiente para lidar com um aumento no número de usuários e volume de dados.<br />



# Matriz de Rastreabilidade

| | UR-01 | UR-02 | UR-03 | UR-04 | UR-05 | UR-06 | UR-07 | UR-08 | UR-09 | UR-10 | UR-11 | UR-12| UR-13 | UR-14 | UR-15 | UR-16 | UR-17 |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| RQF-1 | | | | | | | | | | | | | | | | | | 
| RQF-2 | | | | | | | | | | | | | | | | | |
| RQF-3 | | | | | | | | | | | | | | | | | | 
| RQF-4 | | | | | | | | | | | | | | | | | | 
| RQF-5 | | | | | | | | | | | | | | | | | | 
| UNF-1 | | | | | | | | | | | | | | | | | | 
| UNF-2 | | | | | | | | | | | | | | | | | | 
| UNF-3 | | | | | | | | | | | | | | | | | | 
| UNF-4 | | | | | | | | | | | | | | | | | | 
| UNF-5 | | | | | | | | | | | | | | | | | | 
| UNF-6 | | | | | | | | | | | | | | | | | | 
| UNF-7 | | | | | | | | | | | | | | | | | | 
| UNF-8 | | | | | | | | | | | | | | | | | | 
| UNF-9 | | | | | | | | | | | | | | | | | | 
| UNF-10 | | | | | | | | | | | | | | | | | | 
| UNF-11 | | | | | | | | | | | | | | | | | | 
| UNF-12 | | | | | | | | | | | | | | | | | | 
| UNF-13 | | | | | | | | | | | | | | | | | | 
| UNF-14 | | | | | | | | | | | | | | | | | | 
| UNF-15 | | | | | | | | | | | | | | | | | | 
| UNF-16 | | | | | | | | | | | | | | | | | | 

| | US001 | US002 | US003 | US004 | US005 | US006 | US007 | US008 | US009 | US010 | US011 | US012 | US013 | US014 | US015 | US016 | US017 | US018 | US019 | US020 | US021 | US022 | US023 | US024 |
|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|-|
| RQF-01 | | | |x| | | | | | | | | | | | | | | | | | | | |
| RQF-02 |x| | | | | | | | | | | | | | | | | | | | | | | |
| RQF-03 | |x| | | | | | | | | | | | | | | | | | | | | | |
| RQF-04 | | |x| | | | | | | | | | | | | | | | | | | | | |
| RQF-05 | | | | |x| | | | | | | | | | | | | | | | | | | |
| RQF-06 | | | | | | | | |x| | | | | | | | | | | | | | | |
| RQF-07 | | | | | | | | | |x| | | | | | | | | | | | | | |
| RQF-08 | | | | | | | | | | |x| | | | | | | | | | | | | |
| RQF-09 | | | | | | | | | | | |X| | | | | | | | | | | | |
| RQF-10 | | | | | |X| | | | | | | | | | | | | | | | | | |
| RQF-11 | | | | | | |X| | | | | | | | | | | | | | | | | |
| RQF-12 | | | | | | | |X| | | | | | | | | | | | | | | | |
| RQF-13 | | | | | | | | | | | | |x| | | | | | | | | | | |
| RQF-14 | | | | | | | | | | | | | |x| | | | | | | | | | |
| RQF-15 | | | | | | | | | | | | | | |x| | | | | | | | | |
| RQF-16 | | | | | | | | | | | | | | | |x| | | | | | | | |
| RQF-17 | | | | | | | | | | | | | | | | |x| | | | | | | |
| RQF-18 | | | | | | | | | | | | | | | | | |x| | | | | | |
| RQF-19 | | | | | | | | | | | | | | | | | | |x| | | | | |
| RQF-20 | | | | | | | | | | | | | | | | | | | |x| | | | |
| RQF-20 | | | | | | | | | | | | | | | | | | | | |x| | | |
| RQF-20 | | | | | | | | | | | | | | | | | | | | | |x| | |
| RQF-20 | | | | | | | | | | | | | | | | | | | | | | |x| |
| RQF-20 | | | | | | | | | | | | | | | | | | | | | | | |x|
| RQNF-01 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-02 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-03 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-04 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-05 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-06 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-07 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-08 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-09 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-10 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-11 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-12 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-13 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-14 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-15 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-16 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-17 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-18 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-19 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-20 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-21 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-22 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-23 | | | | | | | | | | | | | | | | | | | | | | | |
| RQNF-24 | | | | | | | | | | | | | | | | | | | | | | | |
