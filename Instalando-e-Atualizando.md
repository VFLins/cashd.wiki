# 1 Instalando

O Cashd pode ser instalado de diversas maneiras, este artigo vai cobrir as principais maneiras de instalar e atualizá-lo. Mas antes de fazer qualquer coisa, é importante saber se o seu sistema possui os **pré-requisitos**:
1. Um sistema operacional Windows
2. Python 3.10 ou superior instalado

## 1.1 Instalando pelo `pip` (recomendado)

Se seu Python estiver no PATH do sistema, simplesmente use o comando `pip` no terminal para instalar:

```
pip install cashd
```

Se você recebe uma mensagem de erro informando que o comando `pip` não é reconhecido pelo sistema, [siga este tutorial](https://tecnoguia.istocks.club/como-adicionar-python-a-variavel-path-do-windows/2020-10-15/), depois insira o comando acima novamente.

### Instalando direto pelo código fonte

(instruções em breve)

## Iniciando pela primeira vez

Você pode iniciar pela primeira vez de duas maneiras diferentes:

### Pelo terminal

Simplesmente digite o comando:

```
cashd
```

E o programa deve iniciar em uma janela dentro de alguns segundos, também é possível iniciá-lo no navegador usando:

```
cashd browser
```

### Pelo python

1. Abra a GUI do interpretador do Python pelo menu iniciar
2. Insira estas duas linhas de código:

	```python
	from cashd.app import start_cashd
	
	start_cashd(True)
	```

Depois que abrir o Cashd pela primeira vez, você poderá adicionar um atalho no menu iniciar e na área de trabalho seguindo [estes passos]().