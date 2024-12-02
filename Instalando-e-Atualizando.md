# 1 Instalando

O Cashd pode ser instalado de diversas maneiras, este artigo vai cobrir as principais maneiras de instalar e atualizá-lo. Mas antes de fazer qualquer coisa, é importante saber se o seu sistema possui os **pré-requisitos**:
1. Um sistema operacional Windows
2. [Python 3.10 ou superior](https://www.python.org/downloads/windows/) instalado (ainda não suporta versões do python a partir da 3.13)

## 1.1 Instalando pelo `pip` (recomendado)

Se seu Python estiver no PATH do sistema, simplesmente use o comando `pip` no terminal para instalar:

```
pip install cashd
```

Se você recebe uma mensagem de erro informando que o comando `pip` não é reconhecido pelo sistema, [siga este tutorial](https://tecnoguia.istocks.club/como-adicionar-python-a-variavel-path-do-windows/2020-10-15/), depois insira o comando acima novamente.

## 1.2 Instalando direto pelo código fonte

(instruções em breve)

# 2 Iniciando pela primeira vez

Você pode iniciar o Cashd pela primeira vez de duas maneiras diferentes:

## 2.1 Pelo terminal

Simplesmente digite o comando:

```
cashd
```

E o programa deve iniciar em uma janela dentro de alguns segundos, também é possível iniciá-lo no navegador usando:

```
cashd browser
```

## 2.2 Pelo python

1. Abra a GUI do interpretador do Python pelo menu iniciar
2. Insira estas duas linhas de código:

	```python
	from cashd.app import start_cashd
	
	start_cashd(with_webview=True)
	```

Você pode mudar o valor de `with_webview` para `False` se quiser que o Cashd inicie a interface no seu navegador.

Depois que abrir o Cashd pela primeira vez, você poderá adicionar um atalho no menu iniciar e na área de trabalho seguindo [estes passos]().

# 3 Atualizando

Antes de atualizar o Cashd, é importante que você salve uma cópia dos seus dados para evitar perdas de informação. Você pode usar a própria interface do Cashd para realizar esta cópia, através do contexto de **Configurações**, na função "Backup".

Assim como no processo de instalação, você também pode atualizar usando o gerenciador de pacotes `pip`, ou pelo código fonte:

## 3.1 Atualizando pelo `pip` (recomendado)

Depois de fazer o backup do seu banco de dados, use o comando abaixo para atualizar:

```
pip install --upgrade cashd
```

Se você instalou em um [ambiente virtual](https://docs.python.org/pt-br/3/library/venv.html), se certifique de que você ativou o ambiente correto antes de iniciar a atualização.

## 3.2 Atualizando pelo código fonte

(Instruções em breve)
