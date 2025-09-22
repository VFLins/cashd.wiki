# 1 `cashd-server`

## 1.1 Interface

A maior parte das funcionalidades do Cashd está presente em sua interface, antes de mostrar o que você pode fazer com ela, vamos fazer um pequeno *tour* para entender como ela está estruturada.

### 1.1.1 Navegação

A interface do Cashd possui duas regiões dedicadas à navegação:

#### 1.1.1.1 Barra Lateral

Usamos esta barra posicionada no lado esquerdo para trocar o **"Contexto"** de interação com o programa. Cada botão, exceto pelo primeiro representa um contexto que você poderá acessar, o primeiro botão serve apenas para expandir a barra e exibir os rótulos:

![ícones da barra lateral](https://github.com/VFLins/cashd/assets/42384822/aaa15f13-63fe-452a-bbb7-6e3c0c24fa41)

Já os demais botões vão cada um acessar um contexto diferente, são eles respectivamente:

1. Transações
2. Clientes
3. Estatísticas
4. Configurações

#### 1.1.1.2 Abas superiores

Dentro de cada contexto, podemos ver que a barra superior contém abas, e seus nomes variam de acordo com o contexto, o objetivo é trocar a **"Função"** que vamos acessar em um dado contexto:

![barra superior](https://github.com/VFLins/cashd/assets/42384822/d16ae900-fabe-418d-9853-223579615f52)

No exemplo acima, vemos a barra superior no contexto de "Transações", perceba que temos duas *funções* neste contexto, uma para registrar novas transações e outra relacionada ao histórico de transações. Esta lógica se mantém ao longo de todos os contextos da interface do Cashd.

## 1.2 Contexto "Transações"

No contexto de transações, nós podemos fazer consultas e operações relacionadas às transações de cada cliente. Vamos entender o que podemos fazer em cada função disponível:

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
