# Padrões de projeto
Aqui constam os padrões a serem seguidos para a criação do nosso site
## Padrões do HTML
   Arquivo HTML básico

`<DOCTYPE! HMTL>`

`<HTML>`

   `<HEAD>`

   `</HEAD>`

   `<BODY>`

   `</BODY>`

`</HTML>`

Regras de organização:
* Manter sempre o código endentado para os coleguinhas não se perderem
* Utilizar comentários para  definir trechos importantes do código sempre colocando início e fim do trecho. 

      Exemplo: `<!--Barra de Navegação--> ....Códigos da barra de navegação..... <!-- Fim da barra de navegação --> `
* Caso o código possua uma lógica complexa, colocar uma descrição do que ele faz.
* Em caso de uma não resolução do código favor criarem um Issue na aba Inssues do GitHub e comentar sobre o problema encontrado.

## Padrões CSS
Todos os documentos em CSS devem utilizar a seguinte organização básica:

/*..............................................Barra de Navegação.................................................*/

/*..............................................Conteúdo Geral.....................................................*/

/*..............................................Rodapé.............................................................*/

/*..............................................Tipografia.........................................................*/

/*..............................................Media..............................................................*/

* Barra de Navegação: Deve constar todas as classes, ids e tags referentes a barra de navegação
* Conteúdo Geral: Todas as demais classes relacionadas a blocos e outros devem ser colocados abaixo do Conteúdo Geral, sempre separando por comentários as partes do site. Exemplo: /* Bloco Quem Somos */
* Rodapé: todas as classes,ids e tags relacionadas ao rodapé serão incluídas abaixo.
* Tipografia : todas propriedades relacionadas a textos presentes no site deverão ser colocadas aqui.
* Media: configurações de tamanhos de telas.

OBS: em TODAS classes criadas deverá constar um nome que retrate a sua funcionalidade e caso não fique muito claro um comentário deverá ser feito ao lado da classe exemplo:

` .itens-produtos{}/*Classe relacionada aos textos do bloco produtos*/ `

Os amiguinhos agradecem!!! 💯 👍 