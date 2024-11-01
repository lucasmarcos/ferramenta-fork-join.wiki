Aqui são apresentados exemplos extraídos do [material didático](https://github.com/user-attachments/files/17592877/Material_PC27S_2024.pdf) da disciplina de Programação Concorrente e Distribuída de autoria do [Prof. Dr. Rodolfo Adamshuk Silva](https://github.com/adamshuk).
Estes exemplos têm como objetivo ilustrar a funcionalidade de geração de grafos de dependência da ferramenta.

## Exemplo 3.2, página 55

### Código

    VAR_J = 2;

    C1;
    FORK ROT_C3;
    C2;
    JOIN VAR_J, ROT_C4, QUIT;

    ROT_C3:
      C3;
      JOIN VAR_J, ROT_C4, QUIT;

    ROT_C4:
      C4;

### Grafo

![Screenshot 2024-10-28 at 17-52-12 forkjoin](https://github.com/user-attachments/assets/31a5b0bf-53b2-4714-80c4-9a808e564296)

## Exemplo 3.3, página 56

### Código

    VAR_C5=2;
    VAR_C6=2;
  
    C1;
    FORK ROT_C3;
    FORK ROT_C4;
    C2;
    JOIN VAR_C5, ROT_C5, QUIT;
  
    ROT_C3: C3;
      JOIN VAR_C5, ROT_C5, QUIT;
  
    ROT_C4: C4;
      JOIN VAR_C6, ROT_C6, QUIT;
  
    ROT_C5: C5;
      JOIN VAR_C6, ROT_C6, QUIT;
  
    ROT_C6: C6;
      QUIT;

### Grafo

![Screenshot 2024-10-31 at 16-00-01 forkjoin](https://github.com/user-attachments/assets/9e450b62-5736-45c3-a8b6-71eb99e39977)

## Exemplo 3.4, página 57

Observe que em B há uma bifurcação do fluxo que vai para D e E.

Porém observe que tanto D quanto E possuem outros fluxos, o que significa um JOIN.

Essa situação é especificada quando temos um FORK direcionado a dois ou mais JOIN.

### Código

    VAR_D=2;
    VAR_E=2;
  
    A;
    FORK ROT_C;
    B;
    FORK ROT_E';
    JOIN VAR_D, ROT_D, QUIT;
  
    ROT_C: C;
      JOIN VAR_D, ROT_D, QUIT;
  
    ROT_D: D;
      JOIN VAR_E , ROT_E , QUIT ;
  
    ROT_E': JOIN VAR_E, ROT_E, QUIT;
  
    ROT_E: E;
      QUIT;

### Grafo

![Screenshot 2024-10-31 at 16-00-13 forkjoin](https://github.com/user-attachments/assets/49a7b19e-af1b-433d-a370-be8dc7b6e95e)
