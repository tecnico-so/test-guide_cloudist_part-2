# Guião de teste para o CloudIST - parte 2

![IST](img/IST_DEI.png)  

## Introdução

O CloudIST é um simulador de um centro de dados. 
Permite definir tipos de máquinas virtuais, reservar servidores. 
Cada VM executa um programa num processo Linux. Quando esse processo termina, os recursos que ocupava voltam a ficar disponíveis.

Na segunda parte do projeto, o CloudIST passa a funcionar como um servidor ao qual os clientes se ligam através de *named pipes* (FIFOs). 
Começa-se por atender um cliente de cada vez. 
Depois, usam-se várias *threads* para atender clientes em simultâneo. 
Por fim, acrescenta-se um tempo máximo de execução a cada reserva, que deve ser garantido pelo envio e processamento de um sinal assíncrono.

## Objetivos

No final deste guião, deverá ser capaz de:

- Usar mensagens de depuração para interpretar o comportamento de um programa;
- Definir casos de teste e prever os resultados esperados;
- Criar situações controladas para testar a concorrência e a resposta a sinais.

## Como Testar o Projeto com Servidor e Clientes

Um teste a um programa é apenas uma amostra entre todas as execuções possíveis.
Um resultado errado revela uma falha.
Mas um resultado certo não é garantia de correção.
Mesmo que todos os testes passem, o programa pode falhar noutras condições.
Isto deve-se, em parte, à natureza indeterminista do código com threads e sinais assíncronos.

Um **caso de teste** especifica o estado inicial, as entradas, a sequência de operações e o resultado observável esperado.
Por exemplo, para avaliar uma reserva, indiquem quanta RAM está livre, que pedido vão enviar e que resposta esperam receber.
Registem a previsão antes de executar.
No fim, comparem *manualmente* a resposta recebida com a prevista e justifiquem a vossa conclusão.

Em cadeiras futuras, verão como se podem automatizar testes, mas, para já, vamos manter o foco na vossa capacidade de verificar um dado comportamento no vosso projeto.

### 1. Testar reservas abaixo, no limite e acima da RAM disponível

**Objetivo.** Verificar se o servidor aceita ou recusa uma reserva de acordo com a RAM disponível, incluindo o limite exato.

#### 1.1 Registar o resultado de uma reserva

Uma *macro* é uma regra de substituição definida com `#define`. 
Antes da compilação, o pré-processador expande cada chamada a `DBG(...)` segundo a definição escolhida por `#ifdef`. 
Com `SO_DBG` definido, os argumentos ocupam o lugar de `__VA_ARGS__` na chamada a `fprintf`. Sem essa opção, a chamada passa a `((void)0)` e os argumentos nem são avaliados.
Sem `SO_DBG` definido, o compilador não recebe essas linhas.

Ponham esta *macro* num cabeçalho incluído pelo cliente e pelo servidor.

```c
#include <stdio.h>

#ifdef SO_DBG
#define DBG(...) ((void)fprintf(stderr, __VA_ARGS__))
#else
#define DBG(...) ((void)0)
#endif
```

No cliente, logo depois de receber a resposta a uma reserva, acrescentem `DBG("R devolveu %d\n", (int)resultado);`, usando o nome da vossa variável. 
No servidor, usem a mesma macro para mostrar o identificador da reserva e o resultado antes de enviar a resposta. 
Calculem sempre o resultado antes de chamar `DBG`, para que o pedido seja executado nos dois modos.

#### 1.2 Ativar as mensagens na Makefile

No Makefile, acrescentem estas linhas e confirmem que a regra que compila cada ficheiro C usa `$(CPPFLAGS)`.

```make
ifeq ($(SO_DEBUG),1)
CPPFLAGS += -DSO_DBG
endif
```

Ativem as mensagens com `make -B SO_DEBUG=1`. 
A opção `-B` força a recompilação, mesmo que só tenham mudado a opção na linha de comandos. 
Para voltar ao normal, usem `make -B`.

#### 1.3 Configurar o servidor e o cliente

Trabalhem numa diretoria vossa. 
Criem as diretorias `servidor` e `entradas`. 
Guardem **apenas** esta linha em `servidor/base.conf`. 
Substituam `/caminho/entradas` pelo caminho absoluto da diretoria vazia que criaram.

```text
D pequena /caminho/entradas /bin/true 2 1 1
```

Fora da diretoria do servidor, criem `cliente.conf` com estas duas linhas. 
O último argumento de `R` é o tempo máximo em segundos. 
Se ainda estiverem no exercício 1 do projeto, omitam esse argumento.

```text
R teste pequena 2 1 60
L
```

#### 1.4 Ligar o cliente ao servidor

Num terminal, arranquem o servidor. 
Troquem o quinto argumento pelo número de núcleos da vossa máquina. 
Noutro terminal, na mesma diretoria, arranquem o cliente.

```sh
./CloudIST 1 4 10 4 4 2 reg.fifo servidor
```

```sh
./client 1 p1.fifo s1.fifo reg.fifo cliente.conf
```

#### 1.5 Variar a quantidade de VMs e comparar as respostas

Cada VM pede 2 unidades de RAM. 
O servidor tem 4. 
Experimentem as quantidades abaixo, alterando só o `2` a seguir a `pequena` na linha `R`. 
Deixem cada cliente terminar e o servidor concluir a ligação antes da tentativa seguinte.

| Quantidade | Quanto pede ao todo? | Resultado de R previsto | O que respondeu o cliente? |
|---|---|---|---|
| 1 | | | |
| 2 | | | |
| 3 | | | |

Confiram à mão as especificações impressas na ligação e comparem os resultados nos dois terminais. 
Neste caso, zero significa sucesso. 
As quantidades 2 e 3 são **casos de fronteira**: uma cabe à justa e a seguinte já excede a RAM. 

Que resultado esperam de `L` nas três tentativas, sabendo que ninguém deu o comando `A`?  
Conseguiriam avaliar `R` olhando apenas para `L`?

No cliente, com duas VMs, a linha de debug deverá ser `R devolveu 0`. 
Com três, poderão ver `R devolveu 1` (qualquer valor diferente de zero indica falha). 
Em ambos os casos, a listagem deverá conter zero VMs em execução.

### 2. Ocupar duas sessões e observar quando o servidor admite o terceiro cliente

**Objetivo.** Verificar se um terceiro cliente aguarda uma vaga enquanto os dois clientes com sessão aberta continuam a poder usar o servidor.

#### 2.1 Introduzir uma espera no cliente

Usem a versão com várias tarefas e o mesmo servidor, com `max_clients = 2`. 
Criem `espera.conf` fora de `servidor`, com uma única linha, `E 15000`. 
O cliente espera 15 segundos antes de chegar ao fim do ficheiro e desligar. 
A espera ocorre no cliente e mantém a sessão ocupada. 
No servidor, usem `DBG` para registar o ID quando a tarefa anfitriã recebe um pedido de ligação e quando uma trabalhadora aceita ou liberta uma sessão.

#### 2.2 Preparar os três terminais

Preparem três terminais com os comandos abaixo, um por terminal.

```sh
./client 11 p11 s11 reg.fifo
./client 12 p12 s12 reg.fifo espera.conf
./client 13 p13 s13 reg.fifo
```

#### 2.3 Ocupar as duas vagas

Lancem o 11. Esperem pelas especificações e deixem-no ligado.

Lancem o 12. Assim que aparecerem as especificações, lancem o 13. 
Mantenham o 11 ligado.

#### 2.4 Pedir uma listagem enquanto o terceiro cliente espera

Enquanto o 12 espera, introduzam `L` no 11.  
Em que momento vai responder?  
O 13 já recebeu as especificações?

Quando o 12 terminar, observem o terminal do 13. 
Terminem os clientes interativos com `Q`.

#### 2.5 Comparar a ordem dos acontecimentos

Reconstruam a sequência pelos IDs. 
O pedido do 13 chegou enquanto havia duas sessões?  
Quem libertou a vaga que permitiu atendê-lo?  
Se o 13 chegou tarde, aumentem a espera e repitam.  
Se o 11 só conseguiu listar depois de o 12 sair, que duas operações ficaram presas uma à outra?

Exemplo de excerto do registo do servidor, se usarem estas mensagens em `DBG`:

```text
Pedido de ligação do cliente 13
Sessão do cliente 12 libertada
Sessão do cliente 13 aceite
```

No terminal do 11, a resposta a `L` deverá chegar ainda durante a espera do 12. 
No terminal do 13, as especificações só deverão aparecer depois de haver uma vaga.

### 3. Enviar SIGUSR1 a um cliente e verificar a libertação da RAM

**Objetivo.** Verificar se o cliente que recebe SIGUSR1 se desliga e liberta a sua reserva, e se o outro cliente consegue usar os recursos libertados.

#### 3.1 Mostrar o PID do cliente

Usem o cliente do exercício 2 do projeto, já com tratamento de `SIGUSR1`. 
No cliente, depois de instalar o tratamento e de estabelecer a ligação, mostrem o PID com a *macro* anterior. 
Incluam `<unistd.h>` e recompilem com *debug*.

```c
DBG("Cliente ligado, PID %ld\n", (long)getpid());
```

#### 3.2 Abrir duas sessões

Com o servidor a correr, liguem dois clientes interativos em terminais diferentes.

```sh
./client 21 p21 s21 reg.fifo
./client 22 p22 s22 reg.fifo
```

#### 3.3 Reservar a RAM e enviar o sinal

No 21, façam uma reserva que caiba, por exemplo `R sinal pequena 2 1 60`. 
Deixem-no à espera do próximo comando. 
Antes de lhe enviar o sinal, escrevam o que esperam ver em cada terminal. 
Num terceiro terminal, substituam `12345` pelo **PID impresso pelo cliente 21** e executem:

```sh
kill -USR1 12345
```

#### 3.4 Observar o fim de ligação e voltar a reservar a RAM

Sem carregar em *Enter* no terminal do 21, observem se aparece a mensagem de erro em `stderr` e se a sessão termina. 
No 22, introduzam `L` e depois `R depois pequena 2 1 60`.  
Que resposta mostra que o servidor continua a atender pedidos?  
Qual mostra que recuperou a RAM da reserva do 21?  
Terminem o 22 com `Q`.

Exemplo de saída do cliente 21 (o PID e o texto do erro podem variar):

```text
Cliente ligado, PID 12345
R devolveu 0
Erro: recebido SIGUSR1. A desligar.
```

Depois de o servidor libertar a sessão do 21, a reserva do cliente 22 deverá produzir `R devolveu 0` no terminal desse cliente.

#### 3.5 Repetir durante uma espera forçada

Repitam com um cliente novo e enviem o sinal durante um `E 15000`.  
A quebra de ligação ocorre durante a espera ou só no fim?  
Se precisarem de distinguir a mensagem de erro das restantes mensagens, arranquem esse cliente com `2>erros.txt` e consultem o ficheiro.  
Façam os registos de *debug* fora do tratamento de sinais, porque o `fprintf` não é seguro dentro dele.

Nestas experiência, quem enviou o sinal?  
Que execução teriam ainda de observar para concluir que, ao expirar o tempo de uma VM, o próprio servidor a termina e avisa o cliente certo?

### Conclusão

Neste guião, começaram por testar reservas com resultados previsíveis. 
Depois, usaram uma espera para manter duas sessões ocupadas e observar quando o servidor admitia um terceiro cliente. 
Por fim, enviaram `SIGUSR1` a um cliente e verificaram se outro conseguia reservar a RAM libertada.

Em cada experiência, a conclusão depende do que observaram. 
Por exemplo, ver o cliente desligar-se confirma que a sessão terminou. 
Conseguir reservar novamente toda a RAM mostra também que o servidor recuperou os recursos. 
Ao descreverem um teste, indiquem sempre que observação sustenta a vossa conclusão e em que condições a obtiveram.

Um resultado errado revela uma falha, mas vários resultados certos não garantem que o programa funcione em todas as condições.
