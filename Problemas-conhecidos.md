# 1 Inicialização do programa, e múltiplas instâncias de execução

Ao iniciar, o **Cashd** aloca uma porta servida localmente (no *localhost*), e em seguida inicia uma janela de *webview* para exibir uma página web hospedada localmente.

Quando uma nova instância é iniciada, uma nova porta é alocada e uma nova janela *webview* mostra o programa em execução nesta nova porta. O **Cashd** se permite ocupar as portas de 5000 até 5050 (pode ser acessado como http://localhost:5000 pelo navegador, por exemplo). Se todas estas portas estiverem ocupadas e o usuário requisitar que uma nova instância do **Cashd** seja iniciada, uma *webview* exibirá o conteúdo em localhost:5050 e nenhuma nova porta será ocupada.

Dependendo de como foi iniciado, o processo onde o **Cashd** está sendo executado pode aparecer com dois possíveis nomes no gerenciador de tarefas do sistema, se for iniciado pelo comando `cashd` no terminal, ou com cliques duplos em um atalho, aparecerá como `"cashd"`. Se for iniciado usando `from cashd.app import start_cashd` dentro do terminal do Python, aparecerá como `"Python"`.

## 1.1 Problemas associados

1. Mesmo que não seja necessário ter acesso à internet, é necessário ter uma rede configurada para iniciar este programa, já que é necessário ter um *localhost*.

2. Caso o **Cashd** seja iniciado múltiplas vezes num intervalo curto de tempo, é possível que a primeira inicialização aloque o localhost:5000 (por exemplo) e as demais apenas iniciem o webview apontando para o mesmo endereço sem alocar uma porta própria.

3. Fechar o webview pela barra de tarefas do sistema não faz o **Cashd** desocupar a porta no *localhost*.

## 1.2 Soluções conhecidas

**Problema 1:** Por enquanto não há como iniciar o Cashd de outra maneira, para ter uma rede, basta conectar o computador à um sinal WiFi, ou plugar um cabo Ethernet no painel traseiro, conectando-o à um roteador ou modem.

**Problema 2:** Se as outras janelas foram abertas por engando (cliques extras acidentais no atalho, por exemplo), primeiro verifique se o problema realmente ocorreu:

> Se três janelas foram abertas e as portas estiverem alocadas corretamente, então acessar localhost:5000, localhost:5001 e localhost:5002 pelo navegador deve retornar a interface do Cashd.

Se apenas a última porta não retornar nada, então apenas a última janela pode ser fechada com segurança pela barra de tarefas, as demais devem ser fechadas pela própria GUI do Cashd.

**Problema 3:** Se uma janela foi fechada por acidente pela barra de tarefas, ainda é possível encerrar o cashd pelo gerenciador de tarefas do sistema, ou acessando o endereço da instância pelo navegador, e clicando no botão de fechar presente dentro da *webpage*.

# 2 Interação entre o Webview e a interface gráfica

Para iniciar em uma janela própria, o Cashd **inicia a interface** no `localhost` (como visto no tópico anterior), e **também abre uma janela de navegador** sem controles de navegação (este é o Webview).

Outra coisa que é importante saber, é que o Cashd inicia em um interpretador de Python que usa uma *thread* (processo do Windows). Ao iniciar, uma destas atividades simultâneas mencionadas no parágrafo anterior precisa ser mandada para outra *thread*, esta tarefa é a **interface**.

Enquanto estes dois processos operam independentemente sem problemas, alguns problemas podem aparecer quando eles precisam interagir entre si. Os controles da janela no canto superior direito da interface estão construídos na interface gráfica, mas eles devem interagir com o *webview*.

## 2.1 Problemas associados

1. Se um Webview for iniciado sem criar uma nova instância de interface (isto ocorre no problema 2 do primeiro tópico), os controles embutidos na interface não vão conseguir interagir com a janela do *webview*.

## 2.2 Soluções conhecidas

**Problema 1:** Você pode tentar usar a solução já proposta para o problema 2 do primeiro tópico, e tentar manter apenas a primeira janela aberta.

Também é possível tentar encerrar todas as instancias de Python e do "`cashd.exe`" pelo gerenciador de tarefas do Windows, e logo na sequência executar o Cashd novamente evitando abrir múltiplas instâncias.
