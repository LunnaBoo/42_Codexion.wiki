# O que são
Em gerenciamento de processos, um programa em execução é chamado de processo e uma thread é uma unidade básica de execução. Isso significa que cada programa pode ter um número de processos associados a ele, e cada processo pode ter um número de threads o executando.

Cada Thread tem:
1. Um ID
2. Um Program Counter
3. Um Register Set
4. Uma Stack
Ela compartilha com outras threads pertencentes ao mesmo processo sua seção de código, seção de data/dados e outros recursos do sistema operacional, como arquivos e sinais.

Um processo tradicional tem uma única thread de controle. Se um processo tem múltiplas, pode performar mais de uma tarefa ao mesmo tempo.

<img width="783" height="333" alt="image" src="https://github.com/user-attachments/assets/5ec0d845-2eb1-47f5-9dfa-69d5bbc9622e" />

# Race Conditions
Race conditions são um problema comum em programas multi-thread. Elas acontecem quando múltiplas tarefas ou threads acessam um mesmo recurso compartilhado sem proteções o bastante, levando a comportamento indefinido e imprevisível.

Em outras palavras, pode acontecer quando 2 ou mais threads tentam acessar, ler ou modificar, a mesma variável ao mesmo tempo. Pode levar a um erro no valor final da variável e a comportamento indefinido.

# Mutex
A solução para race conditions. É como um cadeado (lock) que protege um bloco de código e só pode ser executado pelo dono do cadeado até que ele o destranque. \
Dessa forma, uma thread pode trancar o cadeado, modificar a variável, e só então destrancar. Se uma segunda thread chegar ao mesmo tempo, não vai conseguir modificar a variável por causa do mutex aplicado pela outra.

É importante inicializar e destruir o mutex após terminar de usa-lo, ou não vai funcionar.

# Routines
