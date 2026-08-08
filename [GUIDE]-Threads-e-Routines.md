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

É importante inicializar e destruir o mutex após terminar de usá-lo, ou não vai funcionar.

# Conditional Variables
São essenciais para a sincronização de threads desse programa, responsáveis por permitir que threads durmam enquanto esperam uma mudança numa condição e sejam acordadas quando essa mudança acontece. \
É importante avisar que essas _condvars_, no código pthread_cond_t (e suas variações), não armazenam a condição em si, elas são apenas o mecanismo que permite que uma thread durma e seja acordada quando a condição mudar. \
Para que isso funcione, é necessário que a condição em si, o dado, esteja sempre acompanhado de um mutex tanto para ler quanto para escrever. \
Sem um mutex, pode acontecer um lost wake-up race, que é quando uma thread checa a condição, ela ainda não mudou, e decide dormir, mas antes de dormir a condição muda e o broadcast é chamado (todas as threads são notificadas/acordadas). O problema é que como a thread ainda estava acordada, ela perde a notificação e dorme até ser notificada novamente.

# Routines
São blocos de código, como uma função, que uma Thread executa de maneira independente do resto do programa. Também são chamadas de tarefas, Tasks. \
Nosso programa terá duas:
### Coder Routine
É o loop de trabalho de cada coder. As etapas dela são respectivamente:
1. Checar se dongle direito é igual a dongle esquerdo, se sim sigifica que tem apenas 1 coder e a thread dorme até entrar em burnout.
2. Checar através da dead_flag se a simulação terminou.
3. Se não terminou, rode o ciclo completo
   1. Pegue os dois dongles (requisição feita em ordem crescente por id, leia [[[GUIDE] Dongles (heap‐queue e scheduler)]])
   2. Faça o log dos dois dongles.
   3. last_compile = get_current_time()
   4. compiling_score++
   5. Faça o log (Coder X is compiling)
   6. Compile
   7. Devolva os dongles
   8. Faça o log (Coder X is debugging)
   9. Faça o log (Coder X is refactoring)

Não esqueça que a cada ação do coder (compiling, debugging e refactoring) existe um usleep(ms * 1000) referente ao tempo passado nos argumentos do programa. E também não esqueça dos mutexes/locks, eles foram criados no t_simulation e passados por referência a cada t_coder por um motivo, use-os.

### Monitor Routine
Será responsável por monitorar a simulação, checando a cada 1ms, e a parar quando chegar ao fim, dentro dos 10ms de tolerância. \
As etapas dela são, respectivamente:
1. Lock no compile_lock
2. While(1):
   1. Checar se algum coder teve burnout ou se **todos** completaram o quota. Se sim, break.
   2. Unlock no compile_lock
   3. usleep(1000), checar de novo a cada 1 ms.
   4. Lock no compile_lock
3. Unlock no compile_lock
4. mutex_lock no dead_lock
5. dead_flag = 1
6. Unlock no dead_lock
7. pthread_cond_broadcast em TODOS os dongles para acordar todos os coders em suas filas de espera. (sem isso, eles só retornariam quando o cooldown expirasse).
8. Se houve burnout, faça o log do burnout. Simulação finalizada.