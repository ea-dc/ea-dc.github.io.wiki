# Instalação do VSCode no Ubuntu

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