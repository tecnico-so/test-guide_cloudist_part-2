# Guião de testes para o CloudIST — parte 2

![IST](img/IST_DEI.png)

## Introdução

O CloudIST é um simulador de um centro de dados. 
Permite definir tipos de máquinas virtuais e reservar servidores. 
Cada máquina virtual (VM) executa um programa num processo Linux. 
Quando esse processo termina, os recursos que ocupava voltam a ficar disponíveis.

Na segunda parte do projeto, o CloudIST passa a funcionar como um servidor ao qual os clientes se ligam através de *named pipes* (FIFOs). 
Começa-se por atender um cliente de cada vez. 
Depois, usam-se várias *threads* para atender clientes em simultâneo. 
Por fim, acrescenta-se um tempo máximo de execução a cada reserva, que deve ser garantido pelo envio e processamento de um sinal assíncrono.

## Objetivos

No final deste guião, deverá ser capaz de:

- Usar mensagens de depuração para interpretar o comportamento de um programa;
- Definir casos de teste e prever os resultados esperados;
- Criar situações controladas para testar a concorrência e a resposta a sinais.

## Como testar o projeto com servidor e clientes

Um teste a um programa é apenas uma amostra entre todas as execuções possíveis. 
Um resultado errado revela uma falha, mas um resultado certo não é garantia de correção. 
Mesmo que todos os testes passem, o programa pode falhar noutras condições. 
Isto deve-se, em parte, à natureza não determinística da execução de programas com *threads* e sinais assíncronos.

Um **caso de teste** especifica o estado inicial, as entradas, a sequência de operações e o resultado observável esperado.

Para testar uma reserva, por exemplo, começar por identificar a quantidade de RAM disponível, definir o pedido a enviar e prever a resposta do servidor. Registar a previsão antes de executar o teste. No fim, comparar *manualmente* a resposta recebida com a prevista e justificar a conclusão.

### Usar mensagens de depuração (*prints*)

A abordagem proposta neste guião consiste em acrescentar mensagens de depuração ao código do cliente e do servidor. 
Estas mensagens permitem acompanhar a execução dos programas e compreender a sequência de acontecimentos, incluindo aqueles que não são visíveis através das respostas normais aos comandos.

Ao acrescentar mensagens de depuração:
- Identificar o programa (por exemplo, C para cliente e S para servidor);
- Imprimir uma mensagem antes de cada operação importante, descrevendo a ação, e outra após a operação, indicando o resultado efetivo;
- Incluir no *print* os valores relevantes para o teste;
- Imprimir as mensagens para o `stderr`, terminando com `\n`, sem interferir com a saída normal do programa.

Para imprimir uma mensagem, usar, por exemplo:

```c
fprintf(stderr, "C [%d] Estabelecer ligação\n", id_cliente);
```

Por exemplo, para acompanhar o estabelecimento de uma ligação, o cliente com o identificador 11 poderá imprimir as seguintes mensagens:

```text
C [11] Estabelecer ligação
C [11] Ligação estabelecida
```


### 1. Testar reservas abaixo, no limite e acima da RAM disponível

**Objetivo.** Verificar se o servidor aceita ou recusa uma reserva de acordo com a RAM disponível, incluindo o limite exato.

#### 1.1 Registar o pedido e o resultado de uma reserva

No cliente, imprimir uma mensagem antes de enviar o pedido de reserva, indicando a reserva e a quantidade de VMs pedida. 
Imprimir outra mensagem logo após receber a resposta, indicando o resultado.

No servidor, registar o pedido recebido e, antes de enviar a resposta, registar o identificador da reserva e o resultado da operação.

Exemplo de mensagens para um pedido bem-sucedido de duas VMs, no cliente 1:

```text
C [1] Enviar pedido R: reserva=teste, quantidade=2
C [1] R devolveu 0
```

```text
S [1] Pedido R recebido: reserva=teste, quantidade=2
S [1] Enviar resposta R: reserva=teste, resultado=0
```

Estas mensagens permitem verificar se o pedido recebido pelo servidor corresponde ao pedido enviado pelo cliente e se o resultado enviado pelo servidor corresponde ao resultado recebido pelo cliente.

#### 1.2 Configurar o servidor e o cliente

Trabalhar numa diretoria própria. 
Criar as diretorias `servidor` e `entradas`. Guardar **apenas** esta linha em `servidor/base.conf`. 
Substituir `/caminho/entradas` pelo caminho absoluto da diretoria vazia criada.

```text
D pequena /caminho/entradas /bin/true 2 1 1
```

Fora da diretoria do servidor, criar `cliente.conf` com as duas linhas seguintes. 
O último argumento de `R` é o tempo máximo em segundos. Caso se esteja ainda no exercício 1 do projeto, omitir esse argumento.

```text
R teste pequena 2 1 60
L
```

#### 1.3 Ligar o cliente ao servidor

Num terminal, iniciar o servidor. 
Substituir o quinto argumento pelo número de núcleos da máquina.

```sh
./CloudIST 1 4 10 4 4 2 reg.fifo servidor
```

Noutro terminal, na mesma diretoria, iniciar o cliente.

```sh
./client 1 p1.fifo s1.fifo reg.fifo cliente.conf
```

#### 1.4 Variar a quantidade de VMs e comparar as respostas

Cada VM pede 2 unidades de RAM. O servidor tem 4 unidades disponíveis.

Experimentar as quantidades abaixo, alterando apenas o `2` a seguir a `pequena` na linha `R`. 
Antes de cada tentativa, registar o resultado previsto. 
Aguardar pelo fim da execução do cliente e pelo encerramento da respetiva sessão no servidor antes de iniciar a tentativa seguinte.

| Quantidade de VMs | RAM pedida no total | Resultado de `R` previsto | Resultado de `R` recebido |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |

Confirmar manualmente as especificações recebidas no estabelecimento da ligação e comparar os resultados nos dois terminais. Neste caso, zero significa sucesso. 
As quantidades 2 e 3 são **casos de fronteira**: a primeira ocupa exatamente a RAM disponível e a segunda excede esse limite.

Responder às seguintes questões:

- Que resultado esperar de `L` nas três tentativas, sabendo que não foi executado o comando `A`?
- É possível avaliar o resultado de `R` observando apenas a resposta a `L`?

**Resultados esperados.** Com duas VMs, a mensagem de depuração do cliente deverá ser `C [1] R devolveu 0`. 
Com três, poderá ser `C [1] R devolveu 1` (qualquer valor diferente de zero indica falha). 
Em todas as tentativas, a listagem deverá indicar zero VMs em execução.

### 2. Ocupar duas sessões e observar quando o servidor admite o terceiro cliente

**Objetivo.** Verificar se um terceiro cliente aguarda uma vaga enquanto os dois clientes com sessão aberta continuam a poder usar o servidor.

#### 2.1 Introduzir uma espera no cliente

Usar a versão com várias *threads* e a mesma configuração do servidor, com `max_clients = 2`.

Criar `espera.conf` fora de `servidor`, com uma única linha, `E 15000`. 
O cliente espera 15 segundos antes de chegar ao fim do ficheiro e se desligar. 
A espera ocorre no cliente e mantém a sessão ocupada.

No cliente, imprimir mensagens antes e depois do estabelecimento da ligação e da execução de `E`.

No servidor, acrescentar mensagens que permitam distinguir três acontecimentos: a receção de um pedido de ligação pela tarefa anfitriã, a aceitação de uma sessão por uma tarefa trabalhadora e a libertação de uma sessão. 
Incluir em cada mensagem o identificador do cliente. Registar a libertação da sessão quando a vaga fica efetivamente disponível.

#### 2.2 Preparar os três terminais

Preparar três terminais com os comandos abaixo, um por terminal.

```sh
./client 11 p11 s11 reg.fifo
./client 12 p12 s12 reg.fifo espera.conf
./client 13 p13 s13 reg.fifo
```

#### 2.3 Ocupar as duas vagas

Iniciar o cliente 11, aguardar pela receção das especificações e mantê-lo ligado.

Iniciar o cliente 12. 
Assim que receber as especificações, iniciar o cliente 13. Manter o cliente 11 ligado.

#### 2.4 Pedir uma listagem enquanto o terceiro cliente espera

Durante a espera do cliente 12, introduzir `L` no cliente 11.

Observar em que momento chega a resposta a `L` e verificar se, nesse momento, o cliente 13 já recebeu as especificações.

Quando o cliente 12 terminar, observar o terminal do cliente 13. Terminar os clientes interativos com `Q`.

#### 2.5 Comparar a ordem dos acontecimentos

Reconstruir a sequência de acontecimentos a partir das mensagens do servidor, usando os identificadores dos clientes. Comparar essa sequência com o que foi observado nos terminais dos clientes.

Responder às seguintes questões:

- O pedido do cliente 13 chegou enquanto as duas vagas estavam ocupadas?
- Qual dos clientes libertou a vaga que permitiu atender o cliente 13?
- Se o cliente 11 só conseguiu obter a listagem depois de o cliente 12 terminar, que operações ficaram indevidamente dependentes uma da outra?

Caso o pedido do cliente 13 tenha chegado demasiado tarde, aumentar o tempo de espera e repetir o teste.

Exemplo de um excerto das mensagens de depuração do servidor:

```text
S [13] Pedido de ligação recebido
S [12] Sessão libertada
S [13] Sessão aceite
```

A primeira mensagem mostra que o servidor recebeu o pedido do cliente 13. 
A segunda identifica a libertação de uma vaga pelo cliente 12. 
A terceira indica que a sessão do cliente 13 foi aceite. 
Esta sequência permite distinguir a receção do pedido da efetiva aceitação da sessão.

**Resultados esperados.** No terminal do cliente 11, a resposta a `L` deverá chegar ainda durante a espera do cliente 12. No terminal do cliente 13, as especificações só deverão aparecer depois de existir uma vaga.

### 3. Enviar SIGUSR1 a um cliente e verificar a libertação da RAM

**Objetivo.** Verificar se o cliente que recebe `SIGUSR1` se desliga, se o servidor liberta os recursos da sua reserva e se outro cliente consegue utilizar esses recursos.

#### 3.1 Mostrar o PID do cliente

Usar o cliente do exercício 2 do projeto, já com tratamento de `SIGUSR1`.

No cliente, depois de instalar o tratamento do sinal e de estabelecer a ligação, imprimir uma mensagem de depuração com o identificador do cliente e o PID do processo, obtido através de `getpid()`.

Incluir `<unistd.h>` e recompilar. O PID permite identificar o processo ao qual se pretende enviar o sinal; não confundir o PID com o identificador atribuído ao cliente no CloudIST.

No servidor, registar a libertação da reserva e da sessão do cliente, incluindo o identificador do cliente e, quando aplicável, a RAM libertada.

#### 3.2 Abrir duas sessões

Com o servidor em execução, ligar dois clientes interativos em terminais diferentes.

```sh
./client 21 p21 s21 reg.fifo
./client 22 p22 s22 reg.fifo
```

#### 3.3 Reservar a RAM e enviar o sinal

No cliente 21, efetuar uma reserva que ocupe toda a RAM disponível, por exemplo, `R sinal pequena 2 1 60`. Confirmar, através da resposta a `R`, que a reserva foi aceite. 
Deixar o cliente à espera do próximo comando.

Antes de enviar o sinal, registar o que se espera observar em cada terminal.

Num terceiro terminal, substituir `12345` pelo **PID impresso pelo cliente 21** e executar:

```sh
kill -USR1 12345
```

#### 3.4 Observar o fim da ligação e voltar a reservar a RAM

Sem carregar em *Enter* no terminal do cliente 21, observar se aparece a mensagem de erro em `stderr` e se o cliente termina a execução. 
No servidor, observar as mensagens relativas à libertação dos recursos e da sessão.

No cliente 22, introduzir `L` e, após a libertação dos recursos do cliente 21, introduzir `R depois pequena 2 1 60`.

Responder às seguintes questões:

- Que resposta mostra que o servidor continua a atender pedidos?
- Que resposta permite concluir que o servidor recuperou a RAM da reserva do cliente 21?

Terminar o cliente 22 com `Q`.

Exemplo de saída do cliente 21 (o PID e o texto do erro podem variar):

```text
C [21] Ligação estabelecida: PID=12345
C [21] R devolveu 0
Erro: recebido SIGUSR1. A desligar.
```

As duas primeiras linhas são mensagens de depuração. 
A última é um exemplo da mensagem de erro do próprio cliente. Observar o fim da execução do cliente e as mensagens do servidor, em vez de concluir, apenas com base na mensagem de erro, que os recursos já foram libertados.

**Resultado esperado.** Depois de o servidor libertar os recursos do cliente 21, a reserva efetuada pelo cliente 22 deverá produzir a mensagem `C [22] R devolveu 0` no respetivo terminal.

#### 3.5 Repetir durante uma espera forçada

Repetir o teste com um novo cliente e enviar o sinal durante a execução de `E 15000`.

Verificar se a quebra da ligação ocorre durante a espera ou apenas no fim.

Para guardar as mensagens escritas em `stderr`, iniciar o cliente com `2>erros.txt` e consultar o ficheiro. 
Esta redireção inclui tanto as mensagens de erro como as mensagens de depuração escritas em `stderr`; usar os prefixos das mensagens de depuração para as distinguir.

Efetuar os registos de depuração fora da função de tratamento de sinais, porque `fprintf` não é uma função segura nesse contexto.

Responder às seguintes questões:

- Nesta experiência, quem enviou o sinal?
- Que execução seria ainda necessário observar para concluir que, ao expirar o tempo de execução de uma VM, o próprio servidor a termina e avisa o cliente certo?

## Conclusão

Neste guião, são realizados três testes: verificar reservas com resultados previsíveis, usar uma espera para observar a admissão de um terceiro cliente e enviar `SIGUSR1` a um cliente para verificar a recuperação dos recursos pelo servidor.
Ao descrever um teste, é importante identificar as condições iniciais, registar a previsão, apresentar as observações relevantes e justificar a conclusão. 
Distinguir sempre os acontecimentos registados pelas mensagens de depuração dos resultados que essas mensagens permitem inferir.
Um resultado errado revela uma falha, mas vários resultados certos não garantem que o programa funcione em todas as condições.

Que outros casos de teste definiria para aumentar a confiança no funcionamento dos programas?

---

## Sugestão: *Debug Macro*

Para facilitar a observação do comportamento do cliente e do servidor durante os testes, é possível usar uma *macro* que permite ativar ou desativar as mensagens de depuração no momento da compilação, sem alterar manualmente cada chamada.

### Definir a *macro* de depuração

Uma *macro* é uma regra de substituição definida com `#define`. 
Antes da compilação, o pré-processador expande cada chamada a `DBG(...)` segundo a definição selecionada por `#ifdef`.

Com `SO_DBG` definido, os argumentos ocupam o lugar de `__VA_ARGS__` na chamada a `fprintf`. 
Sem `SO_DBG` definido, cada chamada é substituída por `((void)0)`: não é efetuada qualquer impressão e os argumentos da macro não são avaliados.

Colocar esta *macro* num ficheiro de cabeçalho incluído pelo cliente e pelo servidor.

```c
#include <stdio.h>

#ifdef SO_DBG
#define DBG(...) ((void)fprintf(stderr, __VA_ARGS__))
#else
#define DBG(...) ((void)0)
#endif
```

### Ativar as mensagens na Makefile

Acrescentar as seguintes linhas à Makefile e confirmar que a regra de compilação de cada ficheiro C usa `$(CPPFLAGS)`.

```make
ifeq ($(SO_DEBUG),1)
CPPFLAGS += -DSO_DBG
endif
```

Ativar as mensagens de depuração com `make -B SO_DEBUG=1`. A opção `-B` força a recompilação, mesmo que apenas se tenha alterado a opção na linha de comandos. 
Para voltar a compilar sem as mensagens de depuração, usar `make -B`.

### Aplicar a macro aos testes

Substituir as chamadas a `fprintf(stderr, ...)` destinadas exclusivamente à depuração por chamadas a `DBG(...)`, mantendo o formato e o conteúdo das mensagens. 
Não substituir as mensagens de erro exigidas pelo projeto: estas devem continuar a ser emitidas mesmo quando as mensagens de depuração estão desativadas.

**Teste 1 — Reservas**

No cliente, logo após receber a resposta a uma reserva, acrescentar, por exemplo:

```c
DBG("C [%d] R devolveu %d\n", id_cliente, (int)resultado);
```

No servidor, usar a mesma macro para registar o identificador do cliente, o identificador da reserva e o resultado antes de enviar a resposta. 
Adaptar os nomes e os tipos das variáveis à implementação.

Calcular sempre o resultado da operação antes de chamar `DBG`. 
Não executar operações necessárias ao funcionamento do programa dentro dos argumentos da macro, dado que estes não são avaliados quando a depuração está desativada.

**Teste 2 — Sessões simultâneas**

No servidor, usar `DBG` para registar a receção de um pedido de ligação pela tarefa anfitriã e a aceitação ou libertação de uma sessão por uma tarefa trabalhadora. 
Incluir sempre o identificador do cliente. Por exemplo, na tarefa anfitriã, após receber um pedido de ligação:

```c
DBG("S [%d] Pedido de ligação recebido\n", id_cliente);
```

**Teste 3 — Sinais**

No cliente, depois de instalar o tratamento de `SIGUSR1` e de estabelecer a ligação, imprimir o identificador do cliente e o PID. 
Incluir `<unistd.h>` e recompilar com as mensagens de depuração ativadas.

```c
DBG("C [%d] Ligação estabelecida: PID=%ld\n",
    id_cliente, (long)getpid());
```

Efetuar os registos de depuração fora da função de tratamento de sinais, porque a macro usa `fprintf`, que não é segura nesse contexto.

----

Contactos para sugestões/correções: [LEIC-Alameda](mailto:leic-so-alameda@disciplinas.tecnico.ulisboa.pt), [LEIC-Tagus](mailto:leic-so-tagus@disciplinas.tecnico.ulisboa.pt), [LETI](mailto:leti-so-tagus@disciplinas.tecnico.ulisboa.pt)
