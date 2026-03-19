# Documento de Visão - Garago

---

## 1. Introdução

Este documento tem como objetivo apresentar o projeto "Garago", um software que será desenvolvido pelos integrantes: Arthur Ferreira Mendes, Daniela Silva Valadares Carvalho, Erick Tavares Nunes, Estevão Lins Maia, Gustavo Jesus de Souza e Israel Lacerda Gomes Santos. 

Trata-se da construção da versão 1.0 de um novo software multicliente voltado para o mercado de aluguel de vagas e espaços residenciais, sem um cliente externo específico. Ele é destinado a condomínios residenciais que enfrentam dificuldades na gestão e na logística de aluguel de espaços, especificamente vagas de garagem e armários, entre os próprios moradores. 

A motivação principal para o desenvolvimento desta solução é a necessidade de melhorar a logística prática e a convivência na hora de negociar esses espaços dentro dos condomínios. A importância do projeto está em oferecer aos condôminos uma maneira muito mais simples, segura e organizada de obter uma renda extra alugando suas vagas de garagem ou armários ociosos, resolvendo um problema real de espaço e evitando dores de cabeça entre vizinhos.

---

## 2. Contexto de negócio

Atualmente, há uma ineficiência na logística e no aproveitamento de espaços dentro de condomínios residenciais. Muitas pessoas possuem vagas de estacionamento ou armários ociosos em suas garagens e desejam utilizá-los para gerar uma renda extra. Por outro lado, muitos outros moradores possuem mais de um carro e uma quantidade maior de itens pessoais para guardar, necessitando deste espaço adicional, seja por meses ou apenas por alguns dias. 

A forma como esses espaços são negociados atualmente gera um alto custo social e emocional. Os moradores lidam constantemente com a timidez de solicitar ou oferecer vagas em grupos de WhatsApp. Além disso, sofrem com a insegurança das negociações informais, a falta de confiança entre as partes, a dúvida sobre qual preço deve ser estipulado para o espaço e o estresse de procurar estacionamento nas ruas diariamente.

* **Mercado-alvo e Endereçável:** O mercado-alvo abrange condomínios, condôminos e empresas gerenciadoras de condomínios. O mercado endereçável total engloba todos os condomínios ao redor do mundo que possuem vagas, tendo como foco inicial os condomínios de Brasília e entorno.
* **Dores dos Clientes e Ferramentas Atuais:** Como resultado da pesquisa com o público-alvo, descobrimos que os clientes buscam por transparência nos preços e menos burocracia no processo de aluguel. Adicionalmente, as ferramentas utilizadas hoje em dia são limitadas. Métodos indiretos como WhatsApp, OLX e Booking são bastante utilizados, mas não oferecem segurança focada no condomínio.
* **Concorrência:** Vale destacar também que muitos condomínios possuem sistemas de gestão próprios; entretanto, nenhum deles dispõe de uma funcionalidade dedicada ao aluguel de espaços. Concorrentes diretos, como os aplicativos Wakar ou até mesmo a rede Estapar, permitem o aluguel entre pessoas de diferentes condomínios, o que difere da proposta do Garago de criar um ambiente fechado e seguro apenas para os moradores do mesmo local.

---

## 3. Posicionamento

### 3.1 Declaração do problema

| Elemento | Descrição |
| :--- | :--- |
| **O problema de** | falta de organização e da dificuldade de comunicação e negociação no aluguel interno de vagas de garagem e armários. |
| **afeta** | os moradores de condomínios residenciais, tanto os que precisam de mais espaço quanto os que possuem espaços ociosos. |
| **cujo impacto é** | a ocorrência de negociações informais desgastantes e inseguras, além da perda de oportunidades para os moradores gerarem uma renda extra de forma prática. |
| **uma solução de sucesso deveria** | Centralizar as buscas e ofertas de vagas e armários em um único aplicativo; Oferecer um ambiente prático, transparente e seguro para a negociação direta entre os vizinhos. |

### 3.2 Declaração da visão do software

| Elemento | Descrição |
| :--- | :--- |
| **Para** | Moradores de condomínios residenciais. |
| **Que** | Enfrentam dores de cabeça e desorganização na hora de alugar ou encontrar vagas de garagem e armários extras. |
| **O** | Garago. |
| **É um** | Marketplace de economia compartilhada e gestão de espaços. |
| **Que** | Centraliza buscas, ofertas e organiza de forma prática e segura o aluguel interno desses espaços. |
| **Diferente de** | Grupos de WhatsApp bagunçados ou murais de avisos no elevador. |
| **Nosso produto** | Centraliza as ofertas de aluguel de forma exclusiva dentro do próprio condomínio. Ele atua como uma extensão digital do ambiente residencial, focando na experiência do usuário para transmitir exclusividade, confiança e compromisso, eliminando a ineficiência e a insegurança das negociações informais. |

---

## 4. Descrição das partes interessadas

| Nome | Descrição | Responsabilidades |
| :--- | :--- | :--- |
| **Moradores (condôminos)** | Residentes dos condomínios que oferecem ou buscam vagas e armários. | Usar o app para alugar e oferecer espaços, garantir transações seguras e cumprir regras internas. |
| **Síndico ou Administração** | Gestor oficial do condomínio. | Aprovar uso do app no condomínio, monitorar conformidade e resolver conflitos. |
| **Empresas gerenciadoras** | Empresas que administram múltiplos condomínios. | Integrar o app em seus condomínios, garantir demanda e monitorar desempenho. |
| **Equipe de desenvolvimento** | Grupo Garago (Arthur Ferreira Mendes, Daniela Silva Valadares Carvalho, Erick Tavares Nunes, Estevão Lins Maia, Gustavo Jesus de Souza e Israel Lacerda Gomes Santos). | Desenvolver, manter e atualizar o software para atender às necessidades do mercado. |

---

## 5. Visão geral do produto

### 5.1 Necessidades e funcionalidades

| Necessidade | Funcionalidade | Prioridade | Responsável |
| :--- | :--- | :--- | :--- |
| Facilitar a divulgação de vagas de garagem disponíveis no condomínio | Permitir que moradores possam cadastrar/divulgar vagas/armários disponíveis de garagem. | Alta | Israel Lacerda Gomes Santos |
| Oferecer transparência nas negociações de aluguel | Exibição de preços, tempo de aluguel e condições da vaga/armário anunciado. | Alta | Daniela Silva Valadares Carvalho |
| Permitir que moradores busquem vagas de condomínio | Permitir que o aplicativo tenha uma aba de busca, filtro e seleção de vagas/armários disponíveis. | Alta | Israel Lacerda Gomes Santos |
| Permitir que moradores responsáveis pelas suas vagas possam gerenciá-las. | Área de gestão da vaga/armário, onde o morador pode visualizar, editar e excluir. | Alta | Gustavo Jesus de Souza |
| Permitir controle e gestão analítica por parte do condomínio | Gestão do apartamento (Síndico, gerentes, etc) possam visualizar o andamento do aplicativo. | Alta | Gustavo Jesus de Souza |
| Boa experiência de uso do usuário | Ter uma interface intuitiva, simples e moderna para navegação tranquila no app. | Alta | Daniela Silva Valadares Carvalho |
| Implementar recursos essenciais de acessibilidade | O sistema deve oferecer suporte a diferentes tamanhos de fonte e modos de alto contraste para garantir a inclusão de usuários com baixa visão. | Alta | Israel Lacerda Gomes Santos |
| Criar fontes de receita para o projeto | Cobrança automática de uma taxa percentual sobre cada transação de aluguel realizada dentro do aplicativo | Média | Estevão Lins Maia |
| Manter os usuários informados sobre novas vagas ou alterações | Sistema de notificações das vagas/armários dentro do aplicativo | Média | Erick Tavares Nunes |

### 5.2 Requisitos não funcionais preliminares

| Requisito não funcional | Prioridade |
| :--- | :--- |
| **Segurança:** O sistema deve garantir segurança nas transações financeiras realizadas dentro da plataforma, utilizando da confiabilidade de cartões de crédito, pagamentos com tempo para finalização tanto para formato Pix, quanto em cartão. | Alta |
| **Segurança:** O sistema deve proteger os dados pessoais dos usuários de acordo com a LGPD, CPF, número de telefone, formas de pagamento cadastradas, receita gerada com o aplicativo e email para contato. | Alta |
| **Segurança:** O sistema deve restringir o acesso às vagas apenas para moradores vinculados ao condomínio correspondente, de forma com que o usuário receba um token ao garantir a veracidade de informações como Cep, Número do Apartamento, Torre(se houver), assim sendo acessado somente o seu condominio vinculado ao aplicativo. | Alta |
| **Desempenho:** O aplicativo deve apresentar tempo de resposta rápido de milissegundos nas principais funcionalidades, como a busca de vagas, cadastro de vagas e filtragem, carregamento de anúncios. | Alta |
| **Disponibilidade:** O sistema deve garantir disponibilidade mínima de 99% do tempo para acesso dos usuários assim mantendo 1% restante para períodos de manutenção. | Alta |
| **Usabilidade:** O aplicativo deve possuir interface intuitiva segmentada por abas autodescritivas e fácil de utilizar para usuários com diferentes níveis de familiaridade com tecnologia, sendo possível que até mesmo idosos possam fazer bom uso da aplicação. | Alta |
| **Usabilidade:** O aplicativo deve seguir boas práticas de design com experiência de usuário, garantir contraste, tamanho de tipografia. | Média |
| **Compatibilidade:** O aplicativo deve garantir compatibilidade com serviços externos de pagamento utilizados pela plataforma, inicialmente com opção de uso com a Abacate Pay. | Alta |
| **Escalabilidade:** O sistema deve ser capaz de suportar o crescimento gradual de usuários de forma diárias e os picos de altos acessos de usuários sem perda significativa de desempenho, para isso ter um monitoramento com observabilidade. | Média |
| **Escalabilidade:** O sistema deve permitir a expansão para novos condomínios sem necessidade de grandes alterações na arquitetura. | Média |
| **Confiabilidade:** O aplicativo deve garantir tolerância a falhas básicas, como problemas ao cadastrar vaga, alugar vaga, fazer pagamento, confirmar o pagamento assim garantindo que a vaga teve êxito no pagamento do aluguel. Assim garantindo a confiabilidade do aplicativo. | Média |
| **Manutenibilidade:** O sistema deve permitir atualizações e melhorias sem comprometer o funcionamento geral da aplicação, gerando avisos via notificação, para que a regra de disponibilidade de até 99% seja mantida. | Média |