# 1 Instalando

O Cashd pode ser instalado de diversas maneiras, este artigo vai cobrir as principais maneiras de instalar e atualizá-lo. Mas antes de fazer qualquer coisa, é importante saber se o seu sistema possui os **pré-requisitos**:
1. Um sistema operacional Windows ou uma distribuição Linux
2. [Python](https://www.python.org/downloads/) versão 3.10 à 3.12 instalado ([ainda não suporta versões do python a partir da 3.13](https://github.com/Avaiga/taipy/issues/2167))

## 1.1 Instalando pelo `pip` (recomendado)

Se seu Python estiver no PATH do sistema, simplesmente use o comando `pip` no terminal para instalar:

```bash
pip install cashd
```

Caso queira instalar uma versão específica, adicione um [desses números de versão](https://pypi.org/project/cashd/#history) ao final do comando, exemplo caso queira instalar a versão 0.2.2:

```bash
pip install cashd==0.2.2
```

Se você instalou o Cashd no Windows e recebe uma mensagem de erro informando que o comando `pip` não é reconhecido pelo sistema, [siga este tutorial](https://tecnoguia.istocks.club/como-adicionar-python-a-variavel-path-do-windows/2020-10-15/), depois insira o comando acima novamente.

## 1.2 Instalando direto pelo código fonte

Use este método caso você queira ter a opção de usar a versão de desenvolvimento do Cashd, este método também permite baixar algum lançamento estável, veja como fazer o download do código fonte abaixo:

- **Versão de desenvolvimento** (*INSTÁVEL*): Vá para a [página inicial do repositório](https://github.com/VFLins/cashd) e clique em "Code", e depois em "Download ZIP", isto vai baixar um arquivo `cashd-main.zip` no seu computador, depois disso extraia a pasta "cashd-server".

- **Versão estável:** Se quiser baixar uma versão específica, vá para [esta página](https://github.com/VFLins/cashd/tags) e clique em "zip" abaixo do nome da versão desejada, isto vai baixar um arquivo `cashd-<nome da versão>.zip` no seu computador. Nas versões 0.2.2 e anteriores, não haverão uma pasta "cashd-server", neste caso, apenas extraia a pasta na raíz do arquivo `.zip`, nas demais versões, extraia a pasta "cashd-server".

> [!WARNING]
> [A página de *tags* deste repositório](https://github.com/VFLins/cashd/tags) também contem versões retiradas por conter *bugs* relevantes, consulte [as versões registradas no PyPI](https://pypi.org/project/cashd/#history) para saber quais, prefira instalar uma versão que não tenha sido retirada.

Depois de extrair, acesse a pasta pelo seu terminal e instale usando `pip`, exemplo no Windows com Powershell:

```powershell
Set-Location C:\Users\MeuUsuario\Downloads\cashd-server
pip install .
```

Exemplo no em distribuições Linux com Bash:

```bash
cd /home/MeuUsuario/Downloads/cashd-server
pip install .
```

# 2 Iniciando pela primeira vez

Você pode iniciar o Cashd pela primeira vez de duas maneiras diferentes:

## 2.1 Pelo terminal

Simplesmente digite o comando:

```
cashd
```

E o programa deve iniciar no navegador dentro de alguns segundos, também é possível iniciá-lo em uma janela usando:

```
cashd --webview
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
