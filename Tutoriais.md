# 1 Interface

A maior parte das funcionalidades do Cashd está presente em sua interface, antes de mostrar o que você pode fazer com ela, vamos fazer um pequeno *tour* para entender como ela está estruturada.

## 1.1 Navegação

A interface do Cashd possui duas regiões dedicadas à navegação:

### 1.1.1 Barra Lateral

Usamos esta barra posicionada no lado esquerdo para trocar o **"Contexto"** de interação com o programa. Cada botão, exceto pelo primeiro representa um contexto que você poderá acessar, o primeiro botão serve apenas para expandir a barra e exibir os rótulos:

![ícones da barra lateral](https://github.com/VFLins/cashd/assets/42384822/aaa15f13-63fe-452a-bbb7-6e3c0c24fa41)

Já os demais botões vão cada um acessar um contexto diferente, são eles respectivamente:

1. Transações
2. Clientes
3. Estatísticas
4. Configurações

### 1.1.2 Abas superiores

Dentro de cada contexto, podemos ver que a barra superior contém abas, e seus nomes variam de acordo com o contexto, o objetivo é trocar a **"Função"** que vamos acessar em um dado contexto:

![barra superior](https://github.com/VFLins/cashd/assets/42384822/d16ae900-fabe-418d-9853-223579615f52)

No exemplo acima, vemos a barra superior no contexto de "Transações", perceba que temos duas *funções* neste contexto, uma para registrar novas transações e outra relacionada ao histórico de transações. Esta lógica se mantém ao longo de todos os contextos da interface do Cashd.
