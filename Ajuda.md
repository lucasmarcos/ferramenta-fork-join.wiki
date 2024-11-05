# FORK e JOIN

A construção fork-join é um conceito simples para a criação de processos e foi introduzido por Conway e Dennis e Van Horn.

Essa foi a primeira notação de linguagem para especificação de concorrência.

A notação fork-join tem como característica principal a flexibilidade para criar processos. Porém, para códigos grandes, essa notação traz problemas de legibilidade.

A instrução FORK produz duas execuções concorrentes (fluxo, tarefa) num programa. O novo fluxo é identificado por meio de um rótulo. A sintaxe dessa instrução é:

    FORK <rótulo>;

Por exemplo, FORK ROT_X faz a criação de um processo que irá executar o procedimento que possui como nome o rótulo ROT_X.

Uma execução começa na instrução rotulada ROT_X, enquanto a outra é a execução da instrução seguinte ao FORK.

A instrução JOIN agrupa duas execuções concorrentes em uma.

Cada uma das execuções deve requisitar para ser agrupada com a outra.

Já que as computações podem ter tempos de execução diferentes, uma pode executar o JOIN antes da outra e sua execução é terminada.

Como o JOIN pode controlar vários fluxos de processos, a instrução JOIN utiliza uma variável de controle para controlar quantos fluxos ainda estão ativos.

A sintaxe dessa instrução é:

    JOIN var_ctrl, <rot1>, <rot2>;

Considerando uma variável de controle var_ctrt, e dois fluxos concorrentes ROT_1 e
ROT_2, a lógica de execução ao executar uma instrução Join é:

    JOIN var_ctrl, ROT_1, ROT_2;
    var_ctrl−−;
    If var_ctrl == 0 then
        goto ROT_1;
    Else
        goto ROT_2;

Para finalizar um processo, utilizamos o rótulo QUIT.

## Passos para criação do programa

![passos](https://github.com/user-attachments/assets/a91f75f6-c035-4610-8a86-07dd7fd79d61)

Para a especificação de um programa a partir de um grafo de dependência usando a notação fork-join, o primeiro passo consiste em identificar no grafo onde há a divisão no fluxo de execução (FORK).

Em seguida, o segundo passo consiste na identificação de união do fluxo de execução (JOIN).

O terceiro passo consiste na criação das variáveis de controle do JOIN. 



Identificar no grafo onde há Fork: localizar os pontos no grafo onde ocorre a divisão do fluxo de execução, representando o início de processos paralelos.

Identificar no grafo onde há Join: determinar os pontos onde ocorre a convergência do fluxo de execução, representando a junção dos processos paralelos.

Criar as variáveis de controle dos Join: definir as variáveis necessárias para gerenciar a sincronização dos processos paralelos, assegurando que todos os fluxos sejam concluídos antes da junção.

Especificar o fluxo principal: descrever o fluxo de execução principal do programa, incluindo o ponto de início e as ações que não fazem parte dos fluxos paralelos.

Especificar cada fluxo paralelo: detalhar a execução de cada fluxo que foi iniciado no fork, incluindo as operações realizadas de forma independente até o ponto de join.
