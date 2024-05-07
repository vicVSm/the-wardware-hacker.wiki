Welcome to the the-wardware-hacker wiki!

LOUVOR PARA
O hacker de hardware
“O hardware, diz Bunnie, é um mundo sem segredos: se você se aprofundar o suficiente, até a chave mais importante será 
expressa em silício ou em fusíveis. Bunnie's é um mundo sem mistérios, apenas espaços inexplorados. Este é um olhar para 
dentro de uma mente sem igual.”
-EANÃOSAGORA
“Um tour de force que combina as muitas carreiras geniais de um dos maiores comunicadores hackers do 
mundo: práticas, teóricas, filosóficas e muitas vezes alucinantes.”
-CÓRIADOUTUBRO, AUTOR DEeuITTLEBROTEIROE ATIVISTA DE TECNOLOGIA
“bunnie vive no mundo do hardware onde a solda encontra o PCB. Ele tem mais experiência prática e é um melhor 
professor de como funciona o ecossistema de hardware do que qualquer outra pessoa que já conheci, e conheço 
muitas pessoas nesta área. Ele transformou essa experiência e conhecimento em um livro incrível – uma bíblia do 
ponto de vista do hacker para qualquer pessoa que tente trabalhar ou entender e trabalhar no mundo emergente e 
em evolução do hardware.”
- J.OIEUPARA, DDIRETOR,MIT M.EDIAeuAB
“bunnie é o guia turístico definitivo sobre hacking de hardware tal como existe hoje, com um olhar voltado para 
a arte sublime de como as coisas sãorealmentefeito.O hacker de hardwareirá levá-lo numa viagem pelas 
fábricas do mundo, cobrindo as implicações técnicas e éticas das 'coisas' que fabricamos e compramos.”
- EUIMOR"EUADYADA”FRIED, FSOB& EENGENHEIRO, ADAFRUTAEUINDÚSTRIAS
“Curioso para saber como surgem os dispositivos em nossa vida diária? Quer fabricar seu próprio projeto? 
Neste livro bem escrito, Bunnie descreve os meandros do processo de fabricação na China. Uma leitura 
muito divertida e informativa.”
-MCOCEIRAALTMAN, EUNVENTOR DETV-BGUM®
“O hacker de hardwareé, em sua essência, a cartilha para compreender a cultura de fazer algo na China, como 
construir milhares de coisas e por que o Hardware Aberto funciona.”
-HACADA DIA

prefácio
Quando Bill Pollock, fundador da No Starch Press, me contatou pela primeira vez com a ideia de publicar uma 
compilação de meus escritos, fiquei cético. Não pensei que haveria material suficiente para preencher cem páginas. 
Parece que eu estava errado.
Minha mãe costumava dizer: “Não importa o que está na sua cabeça se você não consegue contar às pessoas o que há nela”, 
e quando eu estava na sétima série, ela me matriculou em um curso de redação depois da escola. Eu odiava a aula na época, 
mas, pensando bem, estou grato. Começando com minhas redações de inscrição para a faculdade e até hoje, descobri que a 
capacidade de organizar meus pensamentos em prosa é inestimável.
A maior parte do material deste livro foi publicada originalmente em meu blog, mas como você verá em breve, essas 
postagens não eram artigos escritos para gerar receita publicitária. Um dos motivos pelos quais escrevo é para solidificar minha 
própria compreensão de assuntos complicados. É fácil acreditar que você entende um assunto até tentar explicá-lo a outra 
pessoa de maneira rigorosa. Escrever é como destilo minha intuição em conhecimento estruturado; Só escrevo quando 
encontro algo interessante sobre o qual escrever e depois posto com uma licença CC BY-SA para encorajar outras pessoas a 
compartilhá-lo.
Este livro inclui uma seleção de meus escritos sobre manufatura, propriedade intelectual (com foco na 
comparação das perspectivas ocidental e chinesa), hardware aberto, engenharia reversa, biologia e 
bioinformática. Os bons editores da No Starch Press também organizaram algumas entrevistas que fiz no 
passado que foram particularmente informativas ou esclarecedoras. O fio condutor desses diversos tópicos é o 
hardware: como ele é feito, as estruturas legais em torno dele e como é desfeito. E sim, os sistemas biológicos 
são hardware.
Sempre fui atraído pelo hardware porque, embora não seja particularmente talentoso quando se trata de pensamento 
abstrato (daí a necessidade de escrever para organizar meus pensamentos), sou muito bom com as mãos. Tenho uma 
chance muito maior de entender as coisas que posso ver com meus próprios olhos.
Toda a minha compreensão do mundo sempre foi construída sobre uma série de experiências físicas simples, a 
partir de quando empilhei blocos e os derrubei quando era criança. Este livro compartilha algumas de minhas 
experiências mais recentes. Espero que, ao lê-los, você obtenha uma compreensão mais profunda do mundo do 
hardware, sem ter que passar décadas empilhando blocos e derrubando-os.
Feliz hacking,
-b


Parte 1
aventuras na fabricação
Pisei pela primeira vez na China em novembro de 2006. Não tinha ideia no que estava me metendo. Quando contei à minha mãe 
que iria visitar Shenzhen, ela exclamou: “Por que você está indo para lá? É apenas uma vila de pescadores!” Ela não estava 
errada: Shenzhen era apenas uma cidade de 300 mil habitantes em 1980, mas explodiu em uma megacidade de 10 milhões de 
habitantes em menos de 30 anos. Entre a minha primeira visita e o momento em que escrevi este livro, Shenzhen ganhou cerca 
de 4 milhões de pessoas – mais do que a população de Los Angeles.
De certa forma, a minha compreensão da indústria ao longo dos anos reflectiu o crescimento de Shenzhen. Antes 
de ir para a China, nunca tinha produzido nada em massa. Eu não sabia nada sobre cadeias de suprimentos. Eu não 
tinha ideia do que significava “operações e logística”. Para mim, parecia algo saído de um livro de matemática ou 
programação.
Mesmo assim, Steve Tomlin, meu chefe na época, me encarregou de descobrir como construir uma cadeia de suprimentos 
adequada para nossa startup de hardware, a Chumby. Enviar um novato para a China era um grande risco, mas a minha falta de 
noções preconcebidas era mais uma vantagem do que uma desvantagem. Naquela época, os capitalistas de risco evitavam o 
hardware e a China era apenas para empresas estabelecidas que procuravam construir centenas de milhares de unidades de 
um determinado produto. Minha primeira visita à China certamente apoiou essa ideia, já que visitei principalmente 
megafábricas que atendiam aoFortuna500.
Chumby teve a sorte de ser colocado sob a proteção da PCH International como seu primeiro cliente inicial. Na PCH, fui 
orientado por alguns dos melhores engenheiros e especialistas em cadeia de suprimentos. Também tive a sorte de poder 
compartilhar minhas experiências em meu blog, já que a Chumby foi uma das primeiras startups de hardware aberto do 
mundo.
Embora cumprir os volumes mínimos de encomenda dos nossos parceiros de produção convencionais fosse uma luta 
constante, continuei a reparar em pequenas coisas que não se enquadravam na sabedoria convencional. De alguma forma, as 
empresas chinesas locais conseguiram remixar a tecnologia em produtos boutique. Os chamados shanzhai integravam 
telefones celulares em todos os tipos de formas extravagantes, desde isqueiros até estatuetas ornamentais douradas de Buda 
(mais sobre isso emCapítulo 4). A natureza de nicho destes produtos significava que tinham de ser económicos para serem 
produzidos em volumes mais pequenos. Também notei que, de alguma forma, as fábricas eram capazes de produzir 
rapidamente circuitos adaptadores sob medida e aparelhos de teste de qualidade surpreendentemente alta em volumes 
unitários. Senti que havia mais no ecossistema – uma história que era contada continuamente – mas poucos tinham tempo para 
ouvir, e aqueles que tinham ouviam apenas as partes que queriam ouvir.
A crise financeira de 2008 mudou tudo. O mercado de electrónica de consumo foi esmagado e as fábricas que antes 
estavam demasiado ocupadas a imprimir dinheiro estavam agora nadando em excesso de capacidade. Fiz amigos em 
diversas fábricas de médio porte da região. Comecei a perguntar como, exatamente, essas fábricas foram capazes de 
produzir com tanta agilidade seus equipamentos de teste internos e como a Shanzhai conseguiu prototipar e construir 
esses telefones sob medida.
Os chefes e engenheiros foram inicialmente reticentes, não porque quisessem esconder de mim potenciais vantagens 
competitivas, mas porque tinham vergonha das suas práticas. Os clientes estrangeiros estavam cheios de processos 
corporativos, documentação e procedimentos de qualidade, mas também pagavam caro por essas despesas gerais. As 
empresas locais eram muito mais informais e pragmáticas. E daí se uma lixeira estiver rotulada como “sucata”? Se as brocas 
internas forem adequadas para um trabalho, use-as!
Eu queria participar. Como engenheiro, consertador e hacker, eu me importava muito com o custo de produção de algumas unidades, e
alguns pequenos defeitos de montagem não eram nada comparados aos problemas de design que tive que depurar. Acabei 
conseguindo convencer uma fábrica a me deixar construir uma peça usando seu processo de montagem de baixa qualidade, mas 
ultrabarato.
O truque era garantir que eu pagaria por todo o produto, inclusive pelas unidades defeituosas. A maioria dos clientes se recusa a 
pagar por produtos imperfeitos, forçando a fábrica a arcar com o custo de qualquer peça que não esteja exatamente de acordo com as 
especificações. Assim, as fábricas dissuadem fortemente os clientes de utilizar processos mais baratos, mas de baixa qualidade.
É claro que a minha promessa de pagar pelo produto defeituoso significava que não havia incentivo para a fábrica fazer um 
bom trabalho. Poderia, em teoria, ter apenas me entregado uma caixa de peças de reposição e eu ainda teria que pagar por 
isso. Mas, na realidade, ninguém tinha tais más intenções; contanto que todos simplesmente tentassem o seu melhor, 
acertariam em cerca de 80% das vezes. Como os custos de produção de pequenos volumes são dominados pela configuração e 
montagem, meus resultados ainda foram melhores, apesar de jogar fora 20% das minhas peças, e consegui as peças em apenas 
alguns dias, em vez de algumas semanas.
Ter opções de negociação entre custos, cronograma e qualidade muda tudo. Fiz questão de 
descobrir mais métodos de produção alternativos e continuar encurtando o caminho entre ideias e 
produtos, com cada vez mais opções no espectro custo-prazo-qualidade.
Depois de Chumby, decidi continuar desempregado, em parte para ter tempo para descobertas. Por exemplo, 
todo mês de janeiro, em vez de ir ao frenético Consumer Electronics Show (CES) em Las Vegas, aluguei um 
apartamento barato em Shenzhen e me dediquei ao “estudo monástico da manufatura”; pelo preço de uma noite em 
Las Vegas, morei em Shenzhen por um mês. Escolhi deliberadamente bairros onde não se falava inglês e me forcei a 
aprender a língua e os costumes para sobreviver. (Embora eu seja etnicamente chinês, meus pais priorizaram a 
fluência em inglês sem sotaque em vez de aprender chinês.) Vagueei pelas ruas à noite e observei os becos, 
tentando entender todas as coisas estranhas e maravilhosas que vi acontecendo durante o dia. Os negócios 
continuam em Shenzhen até altas horas da madrugada, mas em um ritmo muito mais lento. À noite, pude distinguir 
agentes solitários agindo de acordo com seus interesses e intenções.
Se há uma coisa que esses estudos me ensinaram é que tenho muito mais a aprender. O ecossistema do Delta do Rio das Pérolas é 
incompreensivelmente vasto. Tal como acontece com o Grand Canyon, simplesmente percorrer uma trilha da borda até a base não 
significa que você já viu tudo. No entanto, adquiri conhecimento suficiente para construir um laptop personalizado e desenvolver um 
novo processo para circuitos eletrônicos de fácil remoção.
Nesta parte do livro, você acompanhará minha jornada à medida que aprendi sobre o ecossistema de Shenzhen ao longo dos 
anos, por meio de um remix de postagens de blog que escrevi ao longo do caminho. Alguns dos ensaios são reflexões sobre 
aspectos particulares da cultura chinesa; outros são estudos de caso de práticas de fabricação específicas. Concluo com um 
capítulo chamado “O chão de fábrica”, um conjunto de recomendações resumidas para qualquer pessoa que considere a 
fabricação terceirizada. Se estiver com pressa, você pode pular todo o plano de fundo e ir diretamente para lá.
No entanto, a retrospectiva é 20/20. Depois de percorrer um caminho, é fácil apontar os atalhos e perigos ao 
longo do caminho; é ainda mais fácil esquecer todos os caminhos errados e suposições erradas. Não existe um 
método único para abordar a China, e a minha esperança é que, ao ler estas histórias, você possa chegar às suas 
próprias conclusões (talvez diferentes) que melhor atendam às suas necessidades específicas

1. fabricado na China
Antes da minha primeira visita à China, eu estava convencido de que Akihabara, em Tóquio, era o local certo para encontrar os 
mais recentes produtos eletrônicos, bugigangas e componentes. Isso mudou em janeiro de 2007, quando vi pela primeira vez o 
SEG Electronics Market em Shenzhen. SEG tem oito andares de todos os componentes que um viciado em hardware poderia 
desejar, e só mais tarde descobri que é apenas a ponta do iceberg do distrito eletrônico de Hua Qiang.
Na época, como engenheiro-chefe de hardware da Chumby, eu estava na China com o então CEO Steve Tomlin para descobrir como 
fazer chumbys (um dispositivo de entrega de conteúdo de código aberto habilitado para Wi-Fi) de maneira barata e dentro do prazo. 
Com preços como os da SEG, estávamos definitivamente no país certo para tornar pelo menos a primeira parte dessa missão um 
sucesso.

 FLEAMARKET DE COMPONENTES ELETRÔNICOS FINAL
Quando entrei pela primeira vez no prédio da SEG, fui assaltado por um turbilhão de componentes eletrônicos: 
fitas e bobinas de resistores e capacitores, CIs de todos os tipos, indutores, relés, pontos de teste de pogo pin, 
voltímetros e bandejas de chips de memória. Como um novato na produção em volume, fiquei impressionado 
com tudo que vi na SEG.
Todas essas peças estavam amontoadas em pequenas cabines de um metro e oitenta por um metro, cada uma com um 
lojista mexendo em um laptop. Alguns lojistas brincavamIr, e algumas partes contadas. Algumas barracas eram verdadeiras 
lojas familiares, com mães cuidando de bebês e crianças brincando nos corredores

Ninguém na SEG diz: “Oh, você pode obter 10 desses LEDs ou alguns desses relés”, como você pode ouvir em Akihabara. Não 
não. Esses estandes são especializados e, se você encontrar um componente de que goste, geralmente poderá comprar vários 
tubos, bandejas ou bobinas; você pode obter o suficiente para entrar em produção no dia seguinte.
Olhando ao redor do mercado, vi uma mulher separando pilhas de cartões mini-SD de 1 GB, como se fossem fichas de pôquer. Um 
homem estava colocando cartões de memória Kingston de 1 GB em embalagens de varejo e, ao lado dele, uma garota contava 
resistores.

Outro estande tinha pilhas de fontes de alimentação, varistores, baterias e programadores de ROM, e outro tinha 
chips de todos os tipos: Atmel, Intel, Broadcom, Samsung, Yamaha, Sony, AMD, Fujitsu e muito mais. Alguns chips 
foram claramente arrancados de equipamentos usados e marcados, alguns deles em embalagens OEM novas e 
marcadas a laser.

Vi chips que nunca conseguiria comprar nos Estados Unidos, bobinas de capacitores cerâmicos raros com os quais só 
sonhava à noite. Meus sentidos formigaram; minha cabeça girou. Não consegui reprimir um sorriso de antecipação ao 
virar a esquina seguinte e ver lojas empilhadas do chão ao teto com provavelmente 100 milhões de resistores e 
capacitores.








































































































































































































































