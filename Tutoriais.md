# 1 Interface do Cashd

A maior parte das funcionalidades do Cashd está presente em sua interface, apenas alguns
recursos úteis para o desenvolvedor podem ser encontrados fora da interface, para o usuário
comum, tudo o que você pode querer usar estará dentro da janela do Cashd.

Todas as distribuições do Cashd possuem _layouts_ e funcionalidades praticamente idênticas,
então a maior parte do que será passado neste tutorial será válido para qualquer uma delas.

## 1.1 Navegação

As funcionalidades deste _software_ estão separadas em seções, nesta ordem:

1. Transações
2. Novo cliente
3. Estatísticas
4. Configurações

<img
  width="780"
  height="76"
  alt="Barra de navegação com quatro botões"
  src="https://github.com/user-attachments/assets/12beb1fc-4278-4796-8287-268280ad1222"
/>

Para escolher a seção que deseja visitar, basta clicar no botão correspondente, e caso
deseje entender como utilizar os recursos presentes nelas, basta continuar lendo.

## 1.2 Seção "Transações"

Esta é a principal página do Cashd, a principal funcionalidade aqui está em registrar,
consultar e excluir transações de seus clientes, mas alguns outros recursos relacionados podem
estar presentes, como veremos mais adiante.

Se estiver vendo em uma janela estreita do seu computador ou em um celular, esta tela se
adaptará, mostrando um _layout_ de coluna única, caso esteja em um tablet ou uma janela larga do
computador, você verá o _layout_ de duas colunas.

Caso esteja vendo uma coluna única nesta tela, um botão especial vai aparecer na parte superior,

| <img width="75" height="55" alt="Botão que indica troca para operações com o cliente selecionado" src="https://github.com/user-attachments/assets/ab061dc4-7e60-4eb4-a4dd-45bad9d9b36c" /> | <img width="74" height="56" alt="Botão que indica troca para seleção de clientes" src="https://github.com/user-attachments/assets/2bdf02ab-fc81-479b-8003-86b30837cc72" /> |
| :---                                | :---                  |
| Operações com o cliente selecionado | Selecionar um cliente |

### 1.2.1 Selecionando um cliente

Todas as ações que podem ser realizadas nesta seção dependem de um cliente estar selecionado.
Para selecionar um cliente, você precisa usar o _seletor de clientes_, que combina uma barra
de pesquisa, uma lista com selecionáveis, e uma paginação.

<img height="400" alt="image" src="https://github.com/user-attachments/assets/6e44dd18-52f1-4bdb-a846-f2ffd6f76fde" />

Use a barra de pesquisa para encontrar o cliente rapidamente, ela pode ser usada para
encontrar clientes cadastrados pelo número de ID, qualquer parte do nome completo ou
qualquer parte de do endereço completo.

Os resultados estarão sempre ordenados pelo número ID, que são atribuídos automaticamente
após realizar o cadastro de um cliente. Além disso, você pode sempre ver a lista completa
ao deixar a barra de pesquisa vazia.

Dependendo da quantidade de pessoas cadastradas, mostrar todos os clientes de uma vez pode
ser muito pesado e deixar o Cashd lento, para contornar isto, os resultados são exibidos em
páginas, clique nos botões na parte inferior para navegar entre as páginas.

Para selecionar um cliente, basta clicar em um dos nomes exibidos na lista, o Cashd irá
indicar que um cliente foi selecionado deixando a linha clicada marcada e mostrando as
informações do cliente na parte superior:

| <img height="500" alt="image" src="https://github.com/user-attachments/assets/d4f7fed3-8772-426f-a457-74180670b0b5" /> |
| :---                                |
| O primeiro cliente da lista foi selecionado, e<br />suas informações estão sendo apresentadas<br />na parte superior. |

Caso esteja usando um celular, ou uma janela estreita no desktop, clique no botão com
símbolo de caixa registradora para realizar qualquer uma das ações disponíveis nesta
seção, caso esteja vendo em uma janela larga, apenas passe a usar a coluna do lado
direito da janela.

Para ver como cada operação é realizada, continue lendo.

### 1.2.2 Criando uma "Nova transação"

Esta função nos mostra o formulário de registro de transações que contém apenas
dois itens:

| <img height="500" alt="image" src="https://github.com/user-attachments/assets/555ee21d-abaf-4f1c-9954-57e0268eb8e5" /> |
| :--- |
| O campo de data já vem preenchido com a<br />data atual. |

1. **Seletor de datas:** O seletor de datas vai mostrar a data atual por padrão.
   - É possível alterar a data digitando diretamente no campo ou com o mouse,
     clicando no ícone de calendário.
2. **Seletor de valor:** No último campo você deve informar o valor da transação.
   - Este campo aceita apenas números.
   - Acima do campo é possível ver o valor que será interpretado pelo Cashd.
   - O Cashd só aceitará a transação quando o valor mostrado acima do campo for
     diferente de zero.

Depois que tiver estes dois campos preenchidos, basta clicar no botão
<kbd>Inserir</kbd> ou apertar a tecla <kbd>Enter</kbd>. Se a transação for
registrada com sucesso, você poderá perceber que o "Saldo devedor" informado
na parte superior atualizará imediatamente.

Por ser a funcionalidade mais usada nesta seção, sempre que você selecionar um
cliente, a atenção será trazida para esta aba, poupando você de ter que clicar
na aba "Nova transação" mostrada acima.

### 1.2.3 Operações com o "Histórico" de transações de um cliente

_Depois de ter um cliente selecionado_, você pode precisar ver as últimas
transações registradas na conta dele, para fazer isso, clique na aba "Histórico".

<img height="500" alt="image" src="https://github.com/user-attachments/assets/f4df177d-b7f1-4a0a-99de-82dee31b2486" />

A lista de transações mostrada é ordenada cronologicamente, começando pela mais
recente. Use o _scroll_ do mouse com o cursor dentro da lista de transações
para ver transações mais antigas.

Além de ver quais foram as últimas transações registradas na conta do cliente
selecionado, você pode fazer outras ações relacionadas:

#### 1.2.3.1 Excluir uma transação

#### 1.2.3.2 Exportar um extrato das últimas transações realizadas
