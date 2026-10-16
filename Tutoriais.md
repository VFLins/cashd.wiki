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

| Operações com o cliente selecionado | Selecionar um cliente |
| :---                                | :---                  |
| <img width="75" height="55" alt="Botão que indica troca para operações com o cliente selecionado" src="https://github.com/user-attachments/assets/ab061dc4-7e60-4eb4-a4dd-45bad9d9b36c" /> | <img width="74" height="56" alt="Botão que indica troca para seleção de clientes" src="https://github.com/user-attachments/assets/2bdf02ab-fc81-479b-8003-86b30837cc72" /> |

### 1.2.1 Função "Adicionar transação"

Esta função nos mostra o formulário de registro de transações que contém apenas três itens:

1. **Seletor de cliente:** Um seletor com uma lista que mostra nome dos clientes cadastrados. Use o campo de pesquisa para encontrar um cliente rapidamente.
   - Ao clicar em um nome, um indicador vai atualizar suas informações com o formato
      > **Cliente:** {IdDoCliente}, {NomeSelecionado}

      > **Saldo:** R$ {ValorDoSaldoDevedor}
2. **Seletor de datas:** O seletor de datas vai mostrar a data atual por padrão.
   - Por enquanto a data está sendo mostrada no formato MM/DD/AAAA por causa de uma limitação de uma dependência importante do Cashd.
   - É possível alterar o valor da data digitando diretamente no campo ou clicando no ícone de calendário e depois escolhendo a data desejada com o mouse.
3. **Seletor de valor:** No último campo você deve informar o valor da transação.
   - Este campo aceita apenas números.
   - Acima do campo é possível ver o valor que será interpretado pelo Cashd.
   - O Cashd aceitará a inserção de uma nova transação enquanto o valor mostrado acima do campo for diferente de "0,00".

# 2 `cashd-local`

(tutoriais em breve)
