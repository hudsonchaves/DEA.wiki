### INTRODUÇÃO

A escassez de recursos na economia torna importante a avaliação de eficiência e produtividade nas organizações públicas e privadas. Para tanto, diversos estudos tem utilizado o método DEA em análises de eficiência relativa. Os resultados da aplicação do método fornecem vários indicadores úteis para a melhoria da gestão, tais como a produção de escores de eficiência relativa, a identificação de pontos de ineficiência e as mudanças necessárias no uso de insumos e a identificação das unidades produtivas que servem de referência (*benchmark*) para as demais.

O modelo DEA foi criado por Charnes, Cooper e Rhodes (1978), sendo posteriormente estendido por uma série de autores, destacando-se a contribuição de Banker, Charnes e Cooper (1984). O modelo utiliza técnicas como programação matemática, que pode lidar com um grande número de variáveis e restrições. 

### PORQUÊ *BENCHMARK*

Avaliação de performance relativa ou *benchmarking* é a comparação sistemática da produtividade de uma firma contra outras firmas. Mais geralmente, ela é a comparação de entidades de produção. A ideia é comparar entidades que transformam o mesmo tipo de recurso no mesmo tipo de produto e serviço. A entidade de produção pode ser uma firma, organização, divisão da firma, indústrias, projetos, unidades tomadoras de decisão (do inglês, *decision making units*) ou indivíduos. 

A análise de *benchmarking* pode ser usada para fazer comparações intra-organização quando uma sede quer promover eficiência de custos em suas diferentes subunidades. Além disso, é útil para a criação de mecanismos de incentivo. Por exemplo, uma loja de *fast food* consegue avaliar diferentes gestores por meio da análise das vendas e custos de diversas lojas quando uma análise de produtividade é implementada. Assim, os salários são baseados no desempenho e motivam o comportamento adequado. 

*Benchmarking* também pode ser usado para fazer comparações entre organizações distintas (inter-organização). Um exemplo é a necessidade de evitar o abuso do poder de monopólio em um conjunto de firmas que gozam de direitos de monopólio em diferentes regiões. Por último, a análise de *benchmarking* é útil para fazer comparações dinâmicas, em painel ou longitudinal, onde a performance de uma ou mais firmas em diferentes períodos de tempo são comparadas. 

Em termos mais gerais, a avaliação de performance facilita a tomada de decisão (aprendizagem e coordenação) e controle (motivação) da gestão do negócio. A seguir, um breve detalhe da importância associada a cada categoria. 

#### APRENDIZAGEM

O objetivo da maioria de estudos de *benchmarking* é aprender ou obter *insight*. Este é certamente o caso em estudos científicos onde pesquisadores examinam a eficiência relativa de firmas em uma indústria ou o impacto de alguma medida política sobre a performance da indústria. 

Frequentemente, este é também o objetivo em aplicações na indústria. Quando várias firmas comparam sua performance o objetivo oficial é frequentemente suportar a aprendizagem e melhoria da eficiência dos indivíduos. Firmas estão interessadas em saber quão bem elas estão comparadas às outras e de quais elas podem aprender. A abordagem não paramétrica (Data Envelopment Analysis - DEA) que comentaremos nesta wiki fornece informações importantes para este tipo de análise. 

#### COORDENAÇÃO

Em alguns estudos, os objetivos de *benchmarking* está na alocação de tarefas e possivelmente a reestruturação de firmas ou indústria. Tais estudos podem facilitar a coordenação, isto é, garantir que as firmas corretas estão produzindo os produtos certos em tempo e lugar adequados. A coordenação está no coração da teoria microeconômica e ciência de gestão. 

Em firmas e industrias, definir um *benchmark* e sistemas de licitação são extensivamente usados na busca por custos ótimos. A sede de um banco, por exemplo, pode definir uma operação como de referência não apenas para motivar gestores locais, mas também para alocar recursos e pessoal de acordo com seus lucros. 

#### MOTIVAÇÃO

Outra aplicação de *benchmarking* é facilitar a criação e gestão de mecanismos de incentivos. A assimetria de informação existente antes de assinar um contrato com um funcionário ou problema de seleção adversa podem levar a custos elevados (custo perdido com a contratação de um funcionário errado). Ainda, depois da assinatura do contrato o problema de risco moral aumenta na medida que o principal não consegue monitorar se o agente está alinhado aos seus objetivos. A análise de *benchmarking* pode limitar qualquer um destes problemas. A seleção adversa pode ser minimizada através da análise comparativa do agente novo com similar contratado anteriormente. O risco moral pode ser limitado por meio de modelos de avaliação relativa de desempenho, isto é, ao anunciar antecipadamente que o salário do próximo período dependerá do resultado de um estudo de *benchmarking* a ser feito posteriormente. 

### Avaliações ideais

Para ver algumas das dificuldades de *benchmarking*, começaremos com um exemplo simples. Quando olhamos para uma firma ou organização, pública ou privada, estamos interessados em saber quão bem ela está. Uma maneira de fazer isso é através do gráfico abaixo. Aqui, temos uma firma que tem produzido certa quantidade de produtos por meio de custos como indicado no gráfico (Custo x Produto). Essa performance é boa?

![Imagem](https://cloud.githubusercontent.com/assets/7033078/6546584/d52c2036-c597-11e4-9538-d78a486a06dd.png)

Para avaliar a performance, poderíamos usar uma função custo. Ela mostra por definição o menor custo possível para produzir diferentes quantidades de um produto. Se a função custo desta firma é como a ilustrada na figura 1.1, podemos dizer que a firma é ineficiente. É possível produzir a mesma quantidade de produto com menor custo, mais produto com o mesmo custo ou alguma combinação.

O excesso de custo da firma é a distância vertical entre o nível de custo atual da firma e o custo mínimo necessário. Esta é uma medida de ineficiência. A ineficiência relativa poderia ser medida por:

![equation](https://cloud.githubusercontent.com/assets/7033078/6546629/bfcfbf34-c599-11e4-9a6e-4eb835d233c1.png)

Vimos que se conhecemos o comportamento atual da firma, aqui representado por seu produto e custo, e se temos um modelo apropriado da performance ideal, aqui representado por uma função custo, podemos facilmente fazer uma avaliação da performance. Poderíamos chamar isto de **avaliação ideal e racional**. Ela é racional no sentido de que especificamos a preferência (reduzir o custo) e possibilidades (dado pela função custo) e buscamos a melhor maneira de alcançar o objetivo. Esta é uma avaliação ideal de eficiência no sentido de que temos todas as informações relevantes em mãos. 

De uma perspectiva microeconômica, a performance de uma fima é refletida em sua habilidade em escolher os melhores meios (alternativas) para alcançar seus objetivos (preferências). Na figura 1.2 temos uma ilustração. As alternativas viáveis são dadas pela tecnologia T, aqui ilustrada pela curva de isoquanta. Por definição a isoquanta mostra a maior quantidade de produção possível para dados insumos. As preferências são dadas por uma função de utilidade U(.) que aqui é representada pela curva linear de indiferença. As curvas de indiferença mostram as combinações de produtos que são igualmente satisfatórias. 

![rationalideal](https://cloud.githubusercontent.com/assets/7033078/6546672/1afa2614-c59b-11e4-9f16-0da98f797471.png)

Na vida real, não é fácil aplicar este arcabouço microeconômico, pois nos falta prioridades claras (uma correta função de utilidade) assim como maiores informações sobre as possibilidades de produção (T-tecnologia). Portanto, nenhum dos elementos são conhecidos antecipadamente. Apesar disto, esta é uma ideia útil. Basicamente, *benchmarking* é uma tentativa de aproximar a teoria econômica da avaliação ideal. Precisamos coletar dados para descrever o comportamento atual, estimar uma aproximação da relação teórica entre inputs e outpus e combinar a performance atual com a performance ideal para avaliar a eficiência. 

### KEY PERFORMANCE INDICATORS (KPI) AND RATIOS

Uma maneira tradicional para superar algumas das dificuldades de fazer uma avaliação ideal é o uso de KPIs. Esses são números que supostamente devem refletir de alguma maneira os objetivos da empresa. 

KPIs são usados por fimas, acionistas, agências reguladoras, pesquisadores e outros com interesse na avaliação da performance. A maioria das indústrias tem indicadores específicos refletindo os detalhes de sua tecnologia. Companhias de telefonia podem, por exemplo, considerar os custos de manutenção por km de linha. A literatura de contabilidade tem uma série de indicadores financeiros que são usados entre muitas indústrias para comparar a contabilidade financeira. Eles incluem medidas como **retorno sobre ativos**, **margem bruta** e **price/book**, por exemplo.

Como os exemplos ilustrados, os KPIs são frequentemente uma razão de output e input. Para ver como isto trabalha, assuma que nossa firma apenas usa um input para produzir um output. Se temos dados destas variáveis de várias firmas, podemos usá-los para determinar quem está melhor. Podemos simplesmente comparar o que é muitas vezes chamado de produtividade, isto é, output por input. Na figura 3 colocamos uma combinação de input-output para cada firma em um gráfico simples. 

![input_output_combinations](https://cloud.githubusercontent.com/assets/7033078/6546930/7a519ba6-c5a5-11e4-8c38-2a62ab5ddda8.png)

A firma com a maior produtividade é a que tem maior razão output por input e este nível de produtividade é mostrado como a inclinação da linha tracejada na figura. Podemos comparar outras firmas a esta firma por meio da comparação das outras firmas em relação a linha tracejada. 

É importante observar que o tradicional uso dos KPIs está baseado em algumas hipóteses implícitas. Primeiro, quando comparamos uma firma com output pequeno com outra firma com output grande por meio da análise da relação entre a produtividade de cada uma (equação 2), implicitamente assumimos que é possível balancear input e output linearmente. Isto é, assumimos retornos constante de escala. 

![equation_2](https://cloud.githubusercontent.com/assets/7033078/6548025/62713968-c5ca-11e4-917b-ebcff2863066.png)

Assim, mesmo neste simples e introdutório exemplo, nossa comparação depende de algumas hipóteses. Se assumimos retornos decrescentes ou crescentes de escala, nossa comparação pode acabar de forma diferente.

Uma segunda limitação da abordagem de KPIs é que ela tipicamente envolve apenas avaliação parcial. Um KPI pode não refletir totalmente o objetivo de uma firma. Podemos ter múltiplos inputs e formar várias razões de output-input como abaixo. Podemos por exemplo, estar interessados no output por unidade de trabalho e o output por unidade de capital usados no processo produtivo. Assim, poderíamos ter dois KPIs como na figura abaixo (fig 1.4). O problema agora é que os KPIs podem não identificar a mesma firma como a mais produtiva. A firma 2 tem alto ouput por unidade de trabalho, mas baixo output por unidade de capital e a firma 3 tem alta produtividade de capital, mas baixa produtividade do trabalho. É claro que poderíamos então dizer que a firma 1 deve se esforçar para ter a produtividade do trabalho da firma 2 e a produtividade do capital da firma 3. Em muitos casos, contudo, esta ideia não é viável uma vez que existirão algum efeito substituição entre trabalho e capital. 

![conflicting kpis](https://cloud.githubusercontent.com/assets/7033078/6567357/d5709c44-c6a4-11e4-84ee-1289b810c578.png)

Uma terceira e mais intrigante limitação do uso de KPIs é conhecida como Paradoxo de Fox que mostra que mesmo se uma firma tem valores maiores para todos os seus KPIs, ela pode ter produtividade menor que outra firma. Para ilustrar isso considere duas firmas na tabela 1.1

![table](https://cloud.githubusercontent.com/assets/7033078/6548109/03257da4-c5cd-11e4-93b3-458d89e27675.png)

Aqui, as duas firmas atendem pacientes que usam cura ou cuidados (preventivos). A firma 1 fornece cura a 20 pacientes ao custo de 10. Seu custo por unidade de cura, Cure UC, é portanto 10/20=0,50. Similarmente, a firma 1 tem fornecido cuidados a 40 pacientes ao custo de 10. No total, ela atendeu 60 pacientes ao custo de 20. A interpretação dos números para a firma 2 é similar. Vimos que os custos por unidade, UC, é menor na firma 1 tanto para cura e cuidados. Porém, o custo total por unidade é maior do que na firma 2. A razão é que a firma 2 confia mais no tratamento com menor custo relativo (cuidado e não cura).

### TECNOLOGIA E EFICIÊNCIA

Quando comparamos combinações de input-ouput entre várias firmas na figura 1.3, assumimos implicitamente que podemos arbitrariamente dimensionar input e output para cima e baixo, isto é, assumimos retornos constantes de escala. Agora, relaxaremos esta hipótese. Olharemos para uma definição alternativa de eficiência (E) com a mesma interpretação, mas sem esta hipótese de escala. 

Definiremos eficiência de input para uma combinação input-output cujo menor fator E pelo qual podemos multiplicar o input *x* de modo que *Ex* pode ainda produzir o output *y*. Se usamos um montante menor de input do que *Ex*, seria impossível produzir *y*. Assim:

![equation_3](https://cloud.githubusercontent.com/assets/7033078/6548535/1c4e818c-c5db-11e4-8853-9daf9b0d0f34.png)

Outra maneira de olhar em *E* é dizer que ainda é possível economizar (1-*E*)*x* do input e ainda produzir a mesma quantidade de output, *y*.

Para determinar se ou não um input pode produzir um output é preciso conhecimento de tecnologia. Para este propósito, introduzimos o **conjunto tecnológico** que é o conjunto de combinações de input e output tal que o input pode produzir o output.

![equation_4](https://cloud.githubusercontent.com/assets/7033078/6548590/99f29406-c5dc-11e4-9d94-32b1b1eab145.png)

A principal questão em *benchmarking* é estimar qual é o conjunto tecnológico de várias firmas. Se não há nenhum ruido nos dados, então o conjunto tecnológico consiste, no mínimo, de nossas observações de combinações de input-ouput para as firmas observadas; o que elas tinham produzido é viável que o conjunto tecnológico produza novamente. O menor conjunto de tecnologia que contem todas as observações é precisamente o conjunto de todas as observações. Mas este não é uma tecnologia interessante para posterior análise dado que novas observações podem trazer um novo ponto ou elemento ao conjunto e assim, alterá-lo. Queremos um conjunto tecnológico a partir das observações de tal modo que nem todas as novas observações poderiam nos levar a expandi-lo. Para cumprir isso, vamos fazer hipóteses sobre o conjunto tecnológico. 

Nossa primeira hipótese é que podemos dispensar quaisquer inputs e outpus extras: se uma combinação de input-output é uma produção viável para uma firma, então qualquer input-output onde o input é maior e o output é menor é também uma produção viável, isto é, está também no conjunto tecnológico. Chamamos esta hipótese de *free disposability*. A partir de conjunto de informações numeradas de 1 a 6, o resultante *free disposability* conjunto tecnológico é a área pontilhada mostrada na figura 1.5

![input_output_freedisposability](https://cloud.githubusercontent.com/assets/7033078/6548665/4f4e8f9c-c5df-11e4-905f-5cba7ee05db8.png)

Uma segunda hipótese comum é que se duas combinações de input-output são produções viáveis, então qualquer mistura dos dois é também uma produção viável. Uma mistura de duas combinações de input-output é chamada de combinação convexa e chamamos de hipótese de convexidade ou dizemos que o conjunto tecnológico é convexo. Se assumimos tanto convexidade e *free disposability* e temos as 6 observações da figura 1.5, o conjunto tecnológico será como na figura 1.6

![input_output_freedisposability_convex](https://cloud.githubusercontent.com/assets/7033078/6548686/ce8c1c84-c5df-11e4-921b-6b258fc85002.png)

Quando olhamos KPIs, comparamos uma firma com a melhor firma. Com uma tecnologia estimada, comparamos uma firma com o que é viável dado o conjunto tecnológico, isto é, compararemos ela ao limite ou fronteira do conjunto tecnológico. É possível ver na figura 1.6 que a fronteira do conjunto tecnológico é determinado pelas firmas 1,3 e 6. Portanto, comparamos qualquer combinação de input-output no conjunto tecnológico com uma mistura ou combinação convexa dessas firmas. 

Considere por exemplo a firma 2. Vimos que sua combinação de input-ouput é um ponto interior ao conjunto tecnológico e é possível produzir *y<sub>2</sub>* apenas usando o input *x<sup>*</sup><sub>2</sub>* ao invés do input observado  *x<sub>2</sub>* para a unidade 2. A **eficiência de input** da firma 2 é:

![equation_5](https://cloud.githubusercontent.com/assets/7033078/6548734/73941dd4-c5e1-11e4-87e8-466544a3be2f.png)

e temos *x<sup>*</sup><sub>2</sub> = Ex<sub>2</sub>*. Quando comparamos a firma 2 com o limite, realmente comparamos ela com uma combinação convexa das firmas 1 e 3. Note também que a eficiência medida aqui é similar à eficiência calculada em relação à figura 1.1

A única diferença é que agora usamos uma tecnologia estimada ao contrário de uma que foi dada antecipadamente por meio de uma função custo. 

### MUITOS INPUTS E OUTPUTS

Muitas firmas usam múltiplos inputs para produzir múltiplos outputs. Se podemos combinar os inputs em um significativo e agregado input, custos por exemplo, e todos os outputs em um input significativo e agregado, receita por exemplo, então podemos usar um único indicador como anteriormente.

Infelizmente, tais agregações não são frequentemente possíveis. Pense em um hospital usando médicos e enfermeiros para produzir cirurgias de joelho e coração. A agregação de diferentes tratamentos é certamente controvérsia, mas também a agregação de inputs pode ser problemática. 

Também, economistas frequentemente abstêm-se de medir a utilidade dos sistemas (sociais), uma vez que envolve problemas delicados de ponderar a utilidade dos indivíduos. Um sistema pode ser superior a partir de um ponto de vista de alguns indivíduos enquanto outro pode ser superior para outros. 

Na literatura de *benchmarking*, portanto, a ideia de comparar inputs únicos a outpus únicos é abandonada. Reconhece-se que existem várias entradas e saídas e é possível interagir e substituir cada um por outro. Portanto, usamos uma abordagem orientada ao sistema da firma. Uma firma é vista como uma transformadora de recursos em produtos e serviços. A transformação é afetada por variáveis não controladas assim como habilidades e esforços não observáveis na organização. A ideia é agora mensurar os inputs, os outpus e as variáveis não controladas e ter uma ideia das características gerenciais não mensuráveis, as habilidades e esforços como ilustrado na figura 1.7

![systems_view](https://cloud.githubusercontent.com/assets/7033078/6567884/b2404770-c6ad-11e4-9980-cdb0042c1006.png)

Nas avaliações, iremos tentar explicar todos os insumos, todos os outputs e todos os fatores exógenos simultaneamente. Apenas esta maneira pode evitar as limitações de fazer avaliações parciais.

A visão sistêmica, contudo, faz comparações mais complicadas uma vez que temos que trabalhar com múltiplas dimensões e firmas podem ser boas em algumas dimensões e ruins em outras. Deixe-nos considerar alguns exemplos. No caso de dois inputs podemos desenhar a isoquanta dos inputs para dados outputs e com dois outputs podemos desenhar a isoquanta dos outputs ou fronteira dos outputs para dados inputs como na figura 1.8

![meansuring_farell_efficiency](https://cloud.githubusercontent.com/assets/7033078/6567952/a0ebbdc8-c6ae-11e4-82cd-354048ef561b.png)

É claro em ambos os casos que a firma é ineficiente. É possível economizar inputs e ainda produzir a mesma quantidade de ouptus uma vez que existem pontos ao sudeste de *x* que estão ainda acima na isoquanta de input. Da mesma forma, é possível expandir os produtos e serviços representados por *y* dado que existem pontos ao nordeste de *y* que estão ainda abaixo da isoquanta de output. Em outras palavras, existem muitas possibilidades para melhorar e a questão é como sumarizar estas possibilidades. 

### DE EFICÁCIA À EFICIÊNCIA

Para sumarizar a discussão, ferramentas modernas de *benchmarking* aborda dois problemas fundamentais em avaliações práticas. A falta de informação clara da preferência ou prioridade é tratada por meio da movimentação de eficácia para eficiência e a falta de informação a priori sobre a tecnologia é tratada tornando fraca ou flexível as hipóteses a priori, através da estimação da fronteira de tecnologia e pela avaliação da eficiência relativa à fronteira estimada (melhores práticas).

Uma ilustração disto é feita na figura 1.9, abaixo. Aqui, consideramos hospitais que usam os mesmos recursos para produzir diferentes combinações de cirurgias. Os dados viáveis em um dado contexto é portanto, representado pelos pontos. Agora, como podemos avaliar um dado hospital, digamos, o hospital A. Idealmente, gostaríamos de avaliar a eficácia como anteriormente  

![a_hospital_example](https://cloud.githubusercontent.com/assets/7033078/6588816/ef5f26c6-c775-11e4-9890-34b3553db95e.png)

Contudo, isso não é possível em função de U e T não serem conhecidos. A falta de informação sobre U é tratada focando sobre eficiência e não em eficácia. Assim, perguntamos quanto poderíamos ter proporcionalmente expandido A dentro do conjunto tecnológico T.

![equation_6](https://cloud.githubusercontent.com/assets/7033078/6588842/78a804a2-c776-11e4-86d8-062f539a074c.png)

Aqui, é possível que A é projetado no ponto FA. Na realidade, também não conhecemos T e aproximamos T por algum conjunto T<sob>*</sob> determinado a partir da performance de outros hospitais. Na figura 1.9 temos usado a tradicional hipótese de *free disposability* e convexidade. Agora, mensuramos a eficiência usando a tecnologia estimada assim como nosso *benchmark*. Chamamos isto de eficiência relativa uma vez que ela é a eficiência relativa a outros hospitais na amostra e não relativa a alguma norma absoluta de T, isto é,

![equation_7](https://cloud.githubusercontent.com/assets/7033078/6588933/86550c2a-c777-11e4-8923-a90ae0f83d8d.png)

Agora, A é projetado no ponto FA. Também, F>-F, isto é, a eficiência relativa é maior do que a eficiência absoluta. Isto reflete que os padrões de desempenho relativo são mais fáceis de fazer jus do que o absoluto. Podemos também dizer que lidamos com a falta de informação sobre a verdadeira tecnologia T adotando uma abordagem preventiva para a estimação da tecnologia que por sua vez leva a uma estimação precavida da eficiência.

Uma grande parte deste livro foca sobre esses dois passos. Vamos procurar diferentes maneiras para estimar a eficiência em oposição à eficácia e vamos olhar para diferentes maneiras para estimar a tecnologia a partir da performance observada. Cobrimos com mais profundidade os conceitos básicos da estimação da tecnologia no capitulo 3 e a base da mensuração de eficiência no capitulo 2. Então, mudamos para métodos mais avançados de estimação de fronteiras e aplicações nos capítulos subsequentes. Uma primeira revisão das abordagens mais avançadas de estimação de fronteiras é apresentado na próxima seção.




