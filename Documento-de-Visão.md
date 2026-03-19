# [cite_start]Documento de Visão - Garago [cite: 1, 2]

**Grupo:** 3 | [cite_start]**Data:** 20/03/2026 [cite: 1]

---

## [cite_start]1. Introdução [cite: 3, 4]

[cite_start]Este documento tem como objetivo apresentar o projeto "Garago", um software que será desenvolvido pelos integrantes: Arthur Ferreira Mendes, Daniela Silva Valadares Carvalho, Erick Tavares Nunes, Estevão Lins Maia, Gustavo Jesus de Souza e Israel Lacerda Gomes Santos. [cite: 5] 

[cite_start]Trata-se da construção da versão 1.0 de um novo software multicliente voltado para o mercado de aluguel de vagas e espaços residenciais, sem um cliente externo específico. [cite: 6] [cite_start]Ele é destinado a condomínios residenciais que enfrentam dificuldades na gestão e na logística de aluguel de espaços, especificamente vagas de garagem e armários, entre os próprios moradores. [cite: 7] 

[cite_start]A motivação principal para o desenvolvimento desta solução é a necessidade de melhorar a logística prática e a convivência na hora de negociar esses espaços dentro dos condomínios. [cite: 8] [cite_start]A importância do projeto está em oferecer aos condôminos uma maneira muito mais simples, segura e organizada de obter uma renda extra alugando suas vagas de garagem ou armários ociosos, resolvendo um problema real de espaço e evitando dores de cabeça entre vizinhos. [cite: 9]

---

## [cite_start]2. Contexto de negócio [cite: 10, 11]

[cite_start]Atualmente, há uma ineficiência na logística e no aproveitamento de espaços dentro de condomínios residenciais. [cite: 12] [cite_start]Muitas pessoas possuem vagas de estacionamento ou armários ociosos em suas garagens e desejam utilizá-los para gerar uma renda extra. [cite: 13] [cite_start]Por outro lado, muitos outros moradores possuem mais de um carro e uma quantidade maior de itens pessoais para guardar, necessitando deste espaço adicional, seja por meses ou apenas por alguns dias. [cite: 14] 

[cite_start]A forma como esses espaços são negociados atualmente gera um alto custo social e emocional. [cite: 15] [cite_start]Os moradores lidam constantemente com a timidez de solicitar ou oferecer vagas em grupos de WhatsApp. [cite: 16] [cite_start]Além disso, sofrem com a insegurança das negociações informais, a falta de confiança entre as partes, a dúvida sobre qual preço deve ser estipulado para o espaço e o estresse de procurar estacionamento nas ruas diariamente. [cite: 17]

* [cite_start]**Mercado-alvo e Endereçável:** O mercado-alvo abrange condomínios, condôminos e empresas gerenciadoras de condomínios. [cite: 18] [cite_start]O mercado endereçável total engloba todos os condomínios ao redor do mundo que possuem vagas, tendo como foco inicial os condomínios de Brasília e entorno. [cite: 19]
* [cite_start]**Dores dos Clientes e Ferramentas Atuais:** Como resultado da pesquisa com o público-alvo, descobrimos que os clientes buscam por transparência nos preços e menos burocracia no processo de aluguel. [cite: 20] Adicionalmente, as ferramentas utilizadas hoje em dia são limitadas. [cite_start]Métodos indiretos como WhatsApp, OLX e Booking são bastante utilizados, mas não oferecem segurança focada no condomínio. [cite: 21]
* [cite_start]**Concorrência:** Vale destacar também que muitos condomínios possuem sistemas de gestão próprios; [cite: 22] [cite_start]entretanto, nenhum deles dispõe de uma funcionalidade dedicada ao aluguel de espaços. [cite: 23] [cite_start]Concorrentes diretos, como os aplicativos Wakar ou até mesmo a rede Estapar, permitem o aluguel entre pessoas de diferentes condomínios, o que difere da proposta do Garago de criar um ambiente fechado e seguro apenas para os moradores do mesmo local. [cite: 24]

---

## [cite_start]3. Posicionamento [cite: 28, 29]

### [cite_start]3.1 Declaração do problema [cite: 30, 31]

| Elemento | Descrição |
| :--- | :--- |
| [cite_start]**O problema de** | falta de organização e da dificuldade de comunicação e negociação no aluguel interno de vagas de garagem e armários. [cite: 32] |
| [cite_start]**afeta** | os moradores de condomínios residenciais, tanto os que precisam de mais espaço quanto os que possuem espaços ociosos. [cite: 32] |
| [cite_start]**cujo impacto é** | a ocorrência de negociações informais desgastantes e inseguras, além da perda de oportunidades para os moradores gerarem uma renda extra de forma prática. [cite: 32] |
| **uma solução de sucesso deveria** | Centralizar as buscas e ofertas de vagas e armários em um único aplicativo; [cite_start]Oferecer um ambiente prático, transparente e seguro para a negociação direta entre os vizinhos. [cite: 32] |

### [cite_start]3.2 Declaração da visão do software [cite: 33]

| Elemento | Descrição |
| :--- | :--- |
| **Para** | [cite_start]Moradores de condomínios residenciais. [cite: 34] |
| **Que** | [cite_start]Enfrentam dores de cabeça e desorganização na hora de alugar ou encontrar vagas de garagem e armários extras. [cite: 34] |
| **O** | [cite_start]Garago. [cite: 34] |
| **É um** | [cite_start]Marketplace de economia compartilhada e gestão de espaços. [cite: 34] |
| **Que** | [cite_start]Centraliza buscas, ofertas e organiza de forma prática e segura o aluguel interno desses espaços. [cite: 34] |
| **Diferente de** | [cite_start]Grupos de WhatsApp bagunçados ou murais de avisos no elevador. [cite: 34] |
| **Nosso produto** | Centraliza as ofertas de aluguel de forma exclusiva dentro do próprio condomínio. [cite_start]Ele atua como uma extensão digital do ambiente residencial, focando na experiência do usuário para transmitir exclusividade, confiança e compromisso, eliminando a ineficiência e a insegurança das negociações informais. [cite: 34] |

---

## [cite_start]4. Descrição das partes interessadas [cite: 35, 36]

| Nome | Descrição | Responsabilidades |
| :--- | :--- | :--- |
| **Moradores (condôminos)** | [cite_start]Residentes dos condomínios que oferecem ou buscam vagas e armários. [cite: 37] | [cite_start]Usar o app para alugar e oferecer espaços, garantir transações seguras e cumprir regras internas. [cite: 37] |
| **Síndico ou Administração** | [cite_start]Gestor oficial do condomínio. [cite: 41] | [cite_start]Aprovar uso do app no condomínio, monitorar conformidade e resolver conflitos. [cite: 41] |
| **Empresas gerenciadoras** | [cite_start]Empresas que administram múltiplos condomínios. [cite: 41] | [cite_start]Integrar o app em seus condomínios, garantir demanda e monitorar desempenho. [cite: 41] |
| **Equipe de desenvolvimento** | [cite_start]Grupo Garago (Arthur Ferreira Mendes, Daniela Silva Valadares Carvalho, Erick Tavares Nunes, Estevão Lins Maia, Gustavo Jesus de Souza e Israel Lacerda Gomes Santos). [cite: 41] | [cite_start]Desenvolver, manter e atualizar o software para atender às necessidades do mercado. [cite: 41] |

---

## [cite_start]5. Visão geral do produto [cite: 42]

### [cite_start]5.1 Necessidades e funcionalidades [cite: 43, 44]

| Necessidade | Funcionalidade | Prioridade | Responsável |
| :--- | :--- | :--- | :--- |
| [cite_start]Facilitar a divulgação de vagas de garagem disponíveis no condomínio [cite: 45] | [cite_start]Permitir que moradores possam cadastrar/divulgar vagas/armários disponíveis de garagem. [cite: 45] | [cite_start]Alta [cite: 45] | [cite_start]Israel Lacerda Gomes Santos [cite: 45] |
| [cite_start]Oferecer transparência nas negociações de aluguel [cite: 45] | [cite_start]Exibição de preços, tempo de aluguel e condições da vaga/armário anunciado. [cite: 45] | [cite_start]Alta [cite: 45] | [cite_start]Daniela Silva Valadares Carvalho [cite: 45] |
| [cite_start]Permitir que moradores busquem vagas de condomínio [cite: 45] | [cite_start]Permitir que o aplicativo tenha uma aba de busca, filtro e seleção de vagas/armários disponíveis. [cite: 45] | [cite_start]Alta [cite: 45] | [cite_start]Israel Lacerda Gomes Santos [cite: 45] |
| [cite_start]Permitir que moradores responsáveis pelas suas vagas possam gerenciá-las. [cite: 45] | [cite_start]Área de gestão da vaga/armário, onde o morador pode visualizar, editar e excluir. [cite: 45] | [cite_start]Alta [cite: 45] | [cite_start]Gustavo Jesus de Souza [cite: 45] |
| [cite_start]Permitir controle e gestão analítica por parte do condomínio [cite: 45] | [cite_start]Gestão do apartamento (Síndico, gerentes, etc) possam visualizar o andamento do aplicativo. [cite: 45] | [cite_start]Alta [cite: 45] | [cite_start]Gustavo Jesus de Souza [cite: 45] |
| [cite_start]Boa experiência de uso do usuário [cite: 45] | [cite_start]Ter uma interface intuitiva, simples e moderna para navegação tranquila no app. [cite: 45] | [cite_start]Alta [cite: 45] | [cite_start]Daniela Silva Valadares Carvalho [cite: 45] |
| [cite_start]Implementar recursos essenciais de acessibilidade [cite: 49] | [cite_start]O sistema deve oferecer suporte a diferentes tamanhos de fonte e modos de alto contraste para garantir a inclusão de usuários com baixa visão. [cite: 49] | [cite_start]Alta [cite: 49] | [cite_start]Israel Lacerda Gomes Santos [cite: 49] |
| [cite_start]Criar fontes de receita para o projeto [cite: 49] | [cite_start]Cobrança automática de uma taxa percentual sobre cada transação de aluguel realizada dentro do aplicativo [cite: 49] | [cite_start]Média [cite: 49] | [cite_start]Estevão Lins Maia [cite: 49] |
| [cite_start]Manter os usuários informados sobre novas vagas ou alterações [cite: 49] | [cite_start]Sistema de notificações das vagas/armários dentro do aplicativo [cite: 49] | [cite_start]Média [cite: 49] | [cite_start]Erick Tavares Nunes [cite: 49] |

### [cite_start]5.2 Requisitos não funcionais preliminares [cite: 50, 51]

| Requisito não funcional | Prioridade |
| :--- | :--- |
| [cite_start]**Segurança:** O sistema deve garantir segurança nas transações financeiras realizadas dentro da plataforma, utilizando da confiabilidade de cartões de crédito, pagamentos com tempo para finalização tanto para formato Pix, quanto em cartão. [cite: 52] | [cite_start]Alta [cite: 52] |
| [cite_start]**Segurança:** O sistema deve proteger os dados pessoais dos usuários de acordo com a LGPD, CPF, número de telefone, formas de pagamento cadastradas, receita gerada com o aplicativo e email para contato. [cite: 52] | [cite_start]Alta [cite: 52] |
| [cite_start]**Segurança:** O sistema deve restringir o acesso às vagas apenas para moradores vinculados ao condomínio correspondente, de forma com que o usuário receba um token ao garantir a veracidade de informações como Cep, Número do Apartamento, Torre(se houver), assim sendo acessado somente o seu condominio vinculado ao aplicativo. [cite: 52] | [cite_start]Alta [cite: 52] |
| [cite_start]**Desempenho:** O aplicativo deve apresentar tempo de resposta rápido de milissegundos nas principais funcionalidades, como a busca de vagas, cadastro de vagas e filtragem, carregamento de anúncios. [cite: 52] | [cite_start]Alta [cite: 52] |
| [cite_start]**Disponibilidade:** O sistema deve garantir disponibilidade mínima de 99% do tempo para acesso dos usuários assim mantendo 1% restante para períodos de manutenção. [cite: 52] | [cite_start]Alta [cite: 52] |
| [cite_start]**Usabilidade:** O aplicativo deve possuir interface intuitiva segmentada por abas autodescritivas e fácil de utilizar para usuários com diferentes níveis de familiaridade com tecnologia, sendo possível que até mesmo idosos possam fazer bom uso da aplicação. [cite: 52] | [cite_start]Alta [cite: 52] |
| [cite_start]**Usabilidade:** O aplicativo deve seguir boas práticas de design com experiência de usuário, garantir contraste, tamanho de tipografia. [cite: 52] | [cite_start]Média [cite: 52] |
| [cite_start]**Compatibilidade:** O aplicativo deve garantir compatibilidade com serviços externos de pagamento utilizados pela plataforma, inicialmente com opção de uso com a Abacate Pay. [cite: 52] | [cite_start]Alta [cite: 52] |
| [cite_start]**Escalabilidade:** O sistema deve ser capaz de suportar o crescimento gradual de usuários de forma diárias e os picos de altos acessos de usuários sem perda significativa de desempenho, para isso ter um monitoramento com observabilidade. [cite: 52] | [cite_start]Média [cite: 52] |
| [cite_start]**Escalabilidade:** O sistema deve permitir a expansão para novos condomínios sem necessidade de grandes alterações na arquitetura. [cite: 52] | [cite_start]Média [cite: 52] |
| **Confiabilidade:** O aplicativo deve garantir tolerância a falhas básicas, como problemas ao cadastrar vaga, alugar vaga, fazer pagamento, confirmar o pagamento assim garantindo que a vaga teve êxito no pagamento do aluguel. [cite_start]Assim garantindo a confiabilidade do aplicativo. [cite: 52] | [cite_start]Média [cite: 52] |
| [cite_start]**Manutenibilidade:** O sistema deve permitir atualizações e melhorias sem comprometer o funcionamento geral da aplicação, gerando avisos via notificação, para que a regra de disponibilidade de até 99% seja mantida. [cite: 56] | [cite_start]Média [cite: 56] |