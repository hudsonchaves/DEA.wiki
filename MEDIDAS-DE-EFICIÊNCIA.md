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

A abordagem mais amplamente utilizada para mensurar o grau de eficiência em um cenário com múltiplos inputs e outpus é a estratégia sugerida por Debreu e Farell que é referida por eficiência de Farell. A ideia é perguntar se é possível reduzir o input sem qualquer alteração no output. Buscando processar múltiplos inputs e outputs de uma maneira simples, olhamos para uma redução proporcional de todos os inputs. 

A eficiência de Farell baseada em input ou apenas eficiência de input de um plano (x,y) relativo à tecnologia T é definida como abaixo, onde ela é a proporção que reduz ao máximo todos os inputs de modo que seja possível produzir *y*:

![definition_3](https://cloud.githubusercontent.com/assets/7033078/6657839/4d2aa460-cb36-11e4-86cb-bd69c07fb915.png)

Assim, *E=0.8* indica que poderíamos ter poupado 20% de todos os inputs e ainda produzir os mesmos outputs. Da mesma forma, a eficiência de Farrell baseada em output ou eficiência de output é definida como abaixo, onde ela é a proporção que expande ao máximo todos os outputs de modo que seja possível continuar usando os inputs dados, *x*.

![definition_4](https://cloud.githubusercontent.com/assets/7033078/6657887/6174e6aa-cb37-11e4-873d-086661753b5f.png)

Assim, *F=1.3* sugere que poderíamos expandir o output em 30% sem gastar recursos adicionais. Um exemplo em escala pequena deste conceito usando um input e um output é mostrado na figura 2.2 onde vemos que é possível reduzir o input *x* sem perder output e que podemos aumentar o output *y* sem usar mais recursos. Portanto, temos:

![farrell_efficiency](https://cloud.githubusercontent.com/assets/7033078/6657929/22783294-cb38-11e4-82f4-e5eae8ccce54.png)

![definition_5](https://cloud.githubusercontent.com/assets/7033078/6657935/47a0dabc-cb38-11e4-81bf-b57fa837e7a9.png)

A figura 2.3 ilustra como a eficiência Farrell é calculada quando existem dois inputs e dois outputs. No lado esquerdo do painel, mostramos a isoquanta de input correspondente ao nível de output *y* que nossa firma está produzindo. No lado direito do painel, mostramos a isoquanta de output correspondente aos inputs *x* que nossa firma está usando. 

A redução e expansão proporcional corresponde a movimentos ao longo da linha tracejada nos dois painéis. Eficiência de input é portanto, calculada como o menor número *E* que podemos multiplicar *x* e permanecer sobre ou acima da isoquanta. Por outro lado, eficiência de output é calculada como o maior número *F* que podemos multiplicar *y* e permanecer abaixo ou na isoquanta de output. Para inputs acima e sobre a isoquanta de input e outputs abaixo e sobre a isoquanta de output, temos que *E<=1* e *F>=1*. Quanto menor é *E* e maior é *F*, menos eficiente é a firma. 

![farrell_efficiency_graph](https://cloud.githubusercontent.com/assets/7033078/6657978/7593e904-cb39-11e4-9fdf-8a520b84ead1.png)

### EXEMPLO NUMÉRICO

Para melhor entender a lógica da medida de Farrell, considere um exemplo em que a tecnologia *T* é formada usando *free disposability* sobre as quatro firmas da parte superior da tabela 2.1. Por isso, queremos dizer que qualquer plano de produção dominado por um de nossos planos observados é viável. Estamos interessados em avaliar nossa firma como dado na última linha.

![table2_1](https://cloud.githubusercontent.com/assets/7033078/6658004/491006fa-cb3a-11e4-8918-7381b554ea6b.png)

Agora, precisamos olhar para as firmas que estão usando menos input para produzir mais output do que nossa firma. Em relação a input, apenas as firmas 1 e 2 porque as firmas 3 e 4 usam muito mais do input *B*. Ao mesmo tempo, vemos que a firma 1 não está produzindo o suficiente do output *C*, mas que a firma 2 produz bastante de ambos os outputs. Assim, a firma 2 é realmente a única firma que podemos comparar como dominante.

Agora, considere a eficiência de input de nossa firma comparada com a da firma 2. Vimos que comparado à firma 2, nossa firma poderia reduzir o input *A* com um fator de 20/30 e input *B* com um fator 10/20. Porque ela diminuiu em ambas as dimensões, o fator de redução mais viável é 20/30. Portanto, 

![definition_6](https://cloud.githubusercontent.com/assets/7033078/6658031/73af6558-cb3b-11e4-8007-8eaded3e50f4.png)

De uma maneira similar, temos que em termos do output *C*, nossa firma poderia expandir com um fator *40/36* até imitar a firma 2, e em termos do output *D*, ela poderia expandir com um fator 20/10. Novamente, porque estamos olhando para a maior expansão possível que trabalha em todas as dimensões de output, devemos estabelecer uma expansão de 40/36, isto é,

![definition_7](https://cloud.githubusercontent.com/assets/7033078/6658057/f7be7c3a-cb3b-11e4-8359-d268882feb95.png)

Esses resultados são ilustrados na figura 2.4 onde podemos ver que do lado do input, é o input *A* obrigatório, enquanto, do lado do output, o output *C* se torna o limitante de produto.

![illustration_of_numerical_example](https://cloud.githubusercontent.com/assets/7033078/6658065/70237c02-cb3c-11e4-9388-8d640520e17f.png)





