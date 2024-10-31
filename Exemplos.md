### Exemplo 1

#### Código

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

#### Grafo

![Screenshot 2024-10-28 at 17-52-12 forkjoin](https://github.com/user-attachments/assets/31a5b0bf-53b2-4714-80c4-9a808e564296)

### Exemplo 2

#### Código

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

#### Grafo

### Exemplo 3

#### Código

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

#### Grafo
