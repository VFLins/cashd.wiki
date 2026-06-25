# 1 `cashd-server`

O Cashd pode ser instalado de diversas maneiras, este artigo vai cobrir as principais
maneiras de instalar e atualizá-lo. Mas antes de fazer qualquer coisa, é importante saber
se o seu sistema possui os **pré-requisitos**:

1. Um sistema operacional Windows ou uma distribuição Linux
2. [Python](https://www.python.org/downloads/) versão 3.10 ou superior instalado

> [!NOTE]
> **Em versões anteriores à `0.4.0`** as versões suportadas de Python eram de 3.10 até 3.12.

## 1.1 Métodos de instalação

O `cashd-server` deve ser instalado pelo código-fonte, mas existem algumas maneiras
diferentes de realizar esta tarefa:

### 1.1.1 Instalando pelo `pip` (recomendado)

Se seu Python estiver no PATH do sistema, simplesmente use o comando `pip` no terminal
para instalar:

```bash
pip install cashd
```

Caso queira instalar uma versão específica, adicione um
[desses números de versão](https://pypi.org/project/cashd/#history) ao final do comando,
exemplo caso queira instalar a versão 0.2.2:

```bash
pip install cashd==0.2.2
```

Se você instalou o Cashd no Windows e recebe uma mensagem de erro informando que o
comando `pip` não é reconhecido pelo sistema,
[siga este tutorial](https://tecnoguia.istocks.club/como-adicionar-python-a-variavel-path-do-windows/2020-10-15/),
depois insira o comando acima novamente.

### 1.1.2 Instalando direto pelo código fonte

Use este método caso você queira ter a opção de usar a versão de desenvolvimento do
Cashd, este método também permite baixar algum lançamento estável, veja como fazer o
download do código fonte abaixo:

- **Versão de desenvolvimento** (*INSTÁVEL*): Vá para a
[página inicial do repositório](https://github.com/VFLins/cashd) e clique em "Code",
e depois em "Download ZIP", isto vai baixar um arquivo `cashd-main.zip` no seu
computador, depois disso extraia a pasta "cashd-server".

- **Versão estável:** Se quiser baixar uma versão específica, vá para
[esta página](https://github.com/VFLins/cashd/tags) e clique em "zip" abaixo do nome
da versão desejada, isto vai baixar um arquivo `cashd-<nome da versão>.zip` no seu computador.
Nas versões 0.2.2 e anteriores, não haverão uma pasta "cashd-server", neste caso, apenas
extraia a pasta na raíz do arquivo `.zip`, nas demais versões, extraia a pasta "cashd-server".

> [!WARNING]
> [A página de *tags* deste repositório](https://github.com/VFLins/cashd/tags) também contem
versões retiradas por conter *bugs* relevantes, consulte
[as versões registradas no PyPI](https://pypi.org/project/cashd/#history) para saber quais,
prefira instalar uma versão que não tenha sido retirada.

Depois de extrair, acesse a pasta pelo seu terminal e instale usando `pip`, exemplo no
Windows com Powershell:

```powershell
Set-Location C:\Users\MeuUsuario\Downloads\cashd-server
pip install .
```

Exemplo no em distribuições Linux com Bash:

```bash
cd /home/MeuUsuario/Downloads/cashd-server
pip install .
```

## 1.2 Iniciando pela primeira vez

Você pode iniciar o Cashd pela primeira vez de duas maneiras diferentes:

### 1.2.1 Pelo terminal

Para iniciar o Cashd Server como um servidor, e disponibilizá-lo imediatamente na rede local,
simplesmente digite o comando abaixo, o programa deve iniciar e começará a mostrar mensagens
de log da atividade no servidor:

```
cashd-server
```

Também é possível iniciá-lo em uma janela usando o modo nativo, neste modo, o Cashd Server
não ficará disponível para outros na rede:

```
cashd-server --as-native
```

> [!NOTE]
> **Em versões anteriores à `0.4.0`**, o Cashd Server não era hospedado para a
> rede local, e funcionava meramente como um web app, o comando para iniciá-lo no navegador
> era `cashd`, e para iniciá-lo em uma janela dedicada era `cashd --webview`.

### 1.2.2 Pelo python

O Cashd Server também pode ser iniciado como um módulo do Python, os argumentos mostrados
no tópico anterior ainda podem ser passados normalmente:

```bash
python -m cashd.app --as-native
```

Ou diretamente pelo console do Python, mas sem receber argumentos, isto é equivalente à
executar o comando `cashd-server` sem argumentos:

```python
from cashd import app
app.run()
```

> [!NOTE]
> **Em versões anteriores à `0.4.0`**, o código seria diferente:
> ```python
> from cashd.app import start_cashd
> start_cashd(with_webview=True)
> ```
> Mudar o valor de `with_webview` para `False` faz com que o Cashd inicie a
> interface no seu navegador.

Depois que abrir o Cashd pela primeira vez, você poderá adicionar um atalho no menu
iniciar e na área de trabalho seguindo [estes passos]().

## 1.3 Atualizando

Antes de atualizar o Cashd, é importante que você salve uma cópia dos seus dados para
evitar perdas de informação. Você pode usar a própria interface do Cashd para realizar
esta cópia, através do contexto de **Configurações**, na função "Backup".

Assim como no processo de instalação, você também pode atualizar usando o gerenciador
de pacotes `pip`, ou pelo código fonte:

### 1.3.1 Atualizando pelo `pip` (recomendado)

Depois de fazer o backup do seu banco de dados, use o comando abaixo para atualizar:

```
pip install --upgrade cashd
```

Se você instalou em um [ambiente virtual](https://docs.python.org/pt-br/3/library/venv.html),
se certifique de que você ativou o ambiente correto antes de iniciar a atualização.

### 1.3.2 Atualizando pelo código fonte

Desinstale a versão instalada com `pip uninstall cashd`, depois siga as instruções de
[instalação](#112-instalando-direto-pelo-código-fonte), desta vez com a versão mais recente.

# 2 `cashd-local`

O `cashd-local` não precisa que dependências externas sejam instaladas separadamente, para
encontrar a versão mais recente, acesse [esta página](https://github.com/VFLins/cashd/releases/latest)
e baixe o instalador compatível com o seu sistema. Para saber qual deles você deve baixar,
continue lendo.

## 2.1 Escolhendo o instalador para download

Os links de download terão nomes como:

- `cashd-deb-installer-x86_64.zip`
- `cashd-rpm-installer-x86_64.zip`
- `cashd-windows-installer-x86_64.zip`
- `cashd-windows-installer-arm64.zip`
 
O nome depois de `cashd` indica o sistema operacional onde este aplicativo deve ser instalado:

- `deb` para distribuições Linux [baseadas em Debian](https://en.wikipedia.org/wiki/List_of_Linux_distributions#Debian-based)
- `rpm` para distribuições Linux [baseadas em Fedora](https://en.wikipedia.org/wiki/List_of_Linux_distributions#RPM-based)
- `windows` para qualquer sistema Windows

Já o nome depois de `installer` indica a arquitetura do processador:

- `x86-64` para a maioria dos desktops e laptops tradicionais
- `arm64` para os laptops com processadores Snapdragon e a maioria dos tablets e smartphones.

## 2.2 Instalando

Para instalar, basta extrair o instalador de dentro do arquivo `.zip` que será baixado,
executá-lo, e seguir as instruções na tela.

## 2.3 Atualizando

Por enquanto, o `cashd-local` não é capaz de atualizar por conta própria, para
atualizá-lo, veja se existe uma versão mais recente disponível
[aqui](https://github.com/VFLins/cashd/releases), depois faça o download e instalação
como foi feito nos tópicos anteriores.

> [!WARNING]
> Lembre-se de fazer backup do banco de dados antes de atualizar para evitar problemas.

> [!TIP]
> Você pode voltar para uma versão anterior ao desinstalar o Cashd de seu computador,
e instalar a versão desejada.
