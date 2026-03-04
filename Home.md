Há algumas formas de editar o conteúdo do site.

| Opção | Edição | Publicação | Observações |
| -- | -- | -- | -- |
| Direto no Github | Edição no site | Solicitar a publicação | |
| Com repositório local | Edição local com atualização via `git` | Solicitar a publicação | Exige cuidado com `git pull` e `push` |
| Com repositório local e publicação | Edição local com atualização via `git` | Geração do site com `quarto` e publicação | Exige cuidado com `git` e instalação local do `quarto` |
| Envio do texto por e-mail | Qualquer editor _plain text_ | Enviar o texto ao "operador" | Concentra no "operador" a carga de trabalho |

Qualquer que seja a alternativa, exceto pelo envio por e-mail, é necessário ter conta no Github e solicitar a inclusão do usuário como colaborador.

## Editando direto no Github

Nesta modalidade, é preciso:

* Navegar até a página a ser modificada ou criar uma nova página
* Editar o conteúdo
* Fazer o upload de eventuais documentos e imagens
* Enviar e-mail ao "operador" avisando da edição e solicitando a publicação

## Editando em repositório local

Nesta modalidade, o usuário opta por clonar o respositório e fazer as edições localmente e fazendo o upload (_push_) da modificação.

Feitas as modificações, um e-mail deve ser enviado ao "operador" para que faça a publicação.


## Editando em repositório local e publicando

Esta modalidade é a mais completa. Ela envolve a modalidade anterior, acrescentando a geração do site e sua publicação.

Necessidades:

* Quarto: para a geração dos arquivos HTML
* VSCode: para edição dos arquivos e atualização do site
* Git: para a comunicação local com o GitHub


## Enviando do por e-mail

Escreva o conteúdo a ser publicado usando formatação markdown e envie ao "operador". 