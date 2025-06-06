# Instalações dos programas

## Instalação do Quarto

Viste a página de [download do Quarto](https://quarto.org/docs/get-started) e baixe a última versão do Quarto no formato `deb`.

Abra um terminal no diretório onde o arquivo foi salvo e faça a instalação.

```bash
$ sudo dpkg -i quarto*.deb
```

Teste a instalação.

```bash
$ quarto -v
1.7.31
```

## Instalação do Git

A instalação do Git pode ser feita diretamente dos repositórios padrão.

```bash
$ sudo apt install git
```

Teste a instalação.

```bash
$ git -v
git version 2.43.0
```

## Instalação do VSCode

O VSCode pode ser instalado de várias formas.

### Médodo 1: snap

```bash
$ sudo snap install --classic code
```

### Médodo 2: pacote `deb`

Visite a página de [download do VSCode](https://code.visualstudio.com/Download) e baixe o arquivo `deb` para o Ubuntu.

Abra um terminal no diretório onde o arquivo foi salvo e faça a instalação.

```bash
$ sudo dpkg -i code*.deb
```

Teste a instalação.

```bash
$ code -v
1.100.3
258e40fedc6cb8edf399a463ce3a9d32e7e1f6f3
x64
```

# Configuração do VSCode

## Instalação de extensões

* Execute o VSCode
* Abra a aba de extensões digitando `Ctrl-Shift-E`
* Na barra de pesquisa, digite `quarto`
* Localize a extensão e clique em `Install`
* Aceite os termos para instalar