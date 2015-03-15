### INTRODUÇÃO

Anteriormente, introduzimos eficiência como o uso de menos input (recursos) para produzir mais output (serviços). Esta ideia é fundamental para a moderna literatura de *benchmarking* porque ela nos permite avaliar a performance sem preferências claramente definidas (aqui, preferências é a analogia à curva de produção ou conjunto de tecnologias possíveis e/ou ideal). Ou seja, evitamos a difícil tarefa de estimar a função de preferência e decidir sobre prioridades claramente exatas. 

Embora a noção de eficiência seja clara e intuitiva, existem muitas formas de conceituar a eficiência. Vamos discutir alguns dos conceitos mais comuns neste capítulo e cobriremos conceitos clássicos de teoria da produção, incluindo eficiência técnica, eficiência alocativa e eficiência de escala. Além disso, avançados conceitos como eficiência dinâmica e eficiência estrutural.

Ainda, vários desses conceitos podem ser operacionalizados em diferentes maneiras. Podemos, por exemplo, mensurar a eficiência técnica em termos de inputs, outputs ou ambos. Também, podemos mensurá-los em uma direção específica. O objetivo aqui é providenciar um sumário de diversos conceitos de eficiência assim como pedaços relevantes da teoria.

### DEFINIÇÃO

Na busca destes objetivos, geralmente assumiremos que a tecnologia é dada. Focamos sobre uma dada firma e podemos descrever da seguinte maneira: uma firma **k** usa **m** inputs para produzir **n** outputs. O conjunto de planos de produção factível ou combinações de input-output viáveis para a firma **k** é dado pela tecnologia ou conjunto de possibilidades de produção **T**:

![equation_8](https://cloud.githubusercontent.com/assets/7033078/6657421/6304f850-cb2a-11e4-962e-6c0d58a44795.png)

Existem muitas maneiras para construir a tecnologia **TT**. Já ilustramos alguns destes métodos em (COLOCAR O LINK). Passaremos a maior parte do livro descrevendo métodos alternativos como **Data Envelopment Analysis (DEA)** e **Stochastic Frontier Analysis (SFA)** que envolve a construção de tecnologias baseadas sobre observações atuais. Por agora, contudo, não importa quanto estimamos **T**. Os mesmos conceitos de eficiência são aplicáveis a tecnologias estimadas de maneiras diferentes.

### PRODUÇÃO EFICIENTE

Eficiência é geralmente uma questão de usar alguns inputs para produzir muitos outputs. Para ser mais preciso, deixe-nos considerar duas firmas. Dizemos que a firma 2 domina ou é mais eficiente do que a firma 1 se ela não usa mais inputs para produzir menos outputs e está melhor em ao menos uma dimensão

![definition_1](https://cloud.githubusercontent.com/assets/7033078/6657561/a51b3700-cb2e-11e4-97bf-07fc2146450a.png)

Note que é preciso que a firma dominante (neste caso, Firma 2) não use mais inputs para produzir menos outputs do que a firma 1 e não ser exatamente igual à firma 1. Portanto, queremos que a firma dominante seja estritamente melhor em ao menos uma dimensão (usar estritamente menos de um input ou produzir estritamente mais de um output).

Dominância nos permite ranquear firmas. Algumas firmas podem ser comparadas, enquanto outras não. Isto é ilustrado no painel esquerdo da figura 2.1 onde a firma 2 domina a firma 1, enquanto a firma 3 não domina e nem é dominada pelas firmas 1 ou 2. 

![dominance_and_efficiency](https://cloud.githubusercontent.com/assets/7033078/6657579/423ae1a2-cb2f-11e4-925b-593465c00cae.png)

A relação de dominância é relevante porque quase todos preferem um plano de produção mais eficiente ou dominante ao menos eficiente ou que é dominado. Para que isto se mantenha, precisamos de nossas preferências sejam crescentes em outputs e decrescentes em inputs. Assim, dominância é uma expressão fraca de preferências que nos permite ranquear parcialmente planos de produção.

Em economia, as firmas eficientes são aquelas que não podem ser dominadas por outras firmas. Para determinar que firmas são eficientes, precisamos de uma descrição de todas as firmas possíveis (uma lista ou conjunto tecnológico). Para um dado conjunto tecnológico **T**, definimos eficiência como segue:

![definition_2](https://cloud.githubusercontent.com/assets/7033078/6657606/fa178fb4-cb2f-11e4-9567-ec661675b47a.png)

O subconjunto eficiente de **TT** é as combinações de input-output que não podem ser melhorados. Eles representam as melhores práticas. Uma ilustração é mostrada no painel direito da figura 2.1 onde o conjunto tecnológico **TT* para 2 outputs é a área sombreada e o conjunto eficiente é a parte em negrito da fronteira. Na literatura econômica de produção, esta noção de eficiência é as vezes chamada de **Koopmans-efficiency** para distinguir ela de outros tipos de eficiência. 

O foco sobre eficiência é natural a partir de uma perspectiva teórica. Por um lado, eficiência não é um requisito muito forte, pois sobre condições de regularidade leve pode-se sempre identificar um plano de produção ótimo dentre os mais eficientes. Por outro lado, geralmente não podemos fortalecer o requisito de eficiência, pois qualquer plano eficiente pode ser o plano ideal dadas as funções de preferências subjacentes, mas desconhecidas.

O foco sobre eficiência é também conveniente a partir de uma **perspectiva aplicada**. Um dos principais obstáculos à avaliação de eficácia é selecionar os objetivos ou preferências contra a qual devemos medir performance. Aqui, eficiência fornece um caminho mais fácil porque só requer que seja melhor (prefere) mais outputs e menos inputs. Vale a pena lembrar, contudo, que esta lógica significa também que embora **efficiency is a necessary condiction for effectiveness, it is not a sufficient one**. De fato, em termos de uma tecnologia particular, uma firma ineficiente pode ser melhor do que uma eficiente. Poderíamos reformular isso dizendo que não é suficiente executar rápido e sim que é importante executar na direção correta (é melhor executar em velocidade moderada na direção correta do que em alta velocidade para qualquer direção).

### EFICIÊNCIA DE FARELL




