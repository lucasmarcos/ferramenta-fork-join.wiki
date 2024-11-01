# FORK e JOIN

A construção fork / join é um conceito simples para a criação de processos e foi introduzido
por Conway e Dennis e Van Horn. Essa foi a primeira notação de linguagem para
especificação de concorrência. A notação fork-join tem como característica principal a flexibilidade para criar processos. Porém, para códigos grandes, essa notação traz problemas de
legibilidade.
A instrução FORK produz duas execuções concorrentes (fluxo, tarefa) num programa. O novo fluxo é identificado por meio de um rótulo. A sintaxe dessa instrução é:

    FORK <rótulo>

Por exemplo, FORK rot_X faz a criação de um processo que irá executar o procedimento
que possui como nome o rótulo rot_x. Uma execução começa na instrução rotulada rot_X,
enquanto a outra é a execução da instrução seguinte ao FORK.
A instrução Join agrupa duas execuções concorrentes em uma. Cada uma das execuções
deve requisitar para ser agrupada com a outra. Já que as computações podem ter tempos de
execução diferentes, uma pode executar o Join antes da outra e sua execução é terminada.
Capítulo 3. Módulo 3 - Ferramentas 55
Como o Join pode controlar vários fluxos de processos, a instrução Join utiliza uma variável
de controle para controlar quantos fluxos ainda estão ativos. A sintaxe dessa instrução é:
JOIN v a r _ c t r l , <rot1 > , <rot2 >;
Considerando uma variável de controle var_ctrt, e dois fluxos concorrentes ROT_1 e
ROT_2, a lógica de execução ao executar uma instrução Join é:
JOIN v a r _ c t r l , ROT_1 , ROT_2 ;
v a r _ c t r l − −;
I f v a r _ c t r l == 0 then
goto ROT_1 ;
E l s e
goto ROT_2 ;
Para finalizar um processo, utilizamos o rótulo QUIT.