# Comparador de versões — Manual G do RADAe

Aplicativo da SUCONT-2.1 (Seção de Procedimentos Contábeis) que monta o
**Quadro Demonstrativo de Proposta de Alteração** de um módulo do Manual G.

- Endereço em uso: https://quadro-comparativo-comaer.vercel.app
- Portal da seção: https://hub-procedimentos-comaer.vercel.app

## O que faz

Para cada item alterado do módulo (uma linha do quadro), você cola o texto em
vigor e o texto modificado. A comparação é feita palavra por palavra:

- **Texto em vigor**: o que foi excluído aparece ~~tachado em vermelho~~;
- **Texto modificado**: o que foi incluído aparece em azul;
- **Justificativa**: preenchida por você.

Item novo: deixe o texto em vigor em branco. Item revogado: deixe o texto
modificado em branco.

## Documento gerado

- **Cabeçalho**: Brasão da República, MINISTÉRIO DA DEFESA, COMANDO DA
  AERONÁUTICA, DIRETORIA DE ECONOMIA E FINANÇAS DA AERONÁUTICA (sublinhado) e
  SUBDIRETORIA DE CONTABILIDADE, seguidos do título do manual, do módulo e da
  data da alteração.
- **Assinaturas** ao final: Elaborado por, Conferido por e Aprovado por, cada
  uma com o quadro azul de assinatura, o nome (nome de guerra em negrito) e a
  função.

No app, o nome de guerra é marcado entre asteriscos (`THIAGO *FILARDI*
FERREIRA Cap QOAP CCO`). Nomes alterados e um brasão trocado ficam gravados no
navegador de quem alterou; o botão "Restaurar os nomes padrão" volta aos nomes
definidos em `DEF_SIGN`, no `index.html`.

## Saídas

- **Copiar tabela para o Word**: copia a tabela formatada para colar (Ctrl+V)
  no documento-modelo.
- **Baixar .docx**: gera o quadro completo (cabeçalho, tabela, local e
  "Elaborado por") em página A4 deitada.

Os textos são processados no navegador. Nada é enviado a servidor; o quadro
fica salvo apenas no navegador de quem o usa, até ser limpo.

## Estrutura

Um único arquivo, `index.html`, sem dependências nem etapa de build. O
Brasão da República vai embutido no próprio arquivo. A bolacha da SUCONT-2 e
as fontes (Newsreader e Public Sans) são carregadas de
https://hub-comaer.vercel.app, para manter o mesmo visual do Portal de
Demonstrações Contábeis.

## Publicar uma nova versão na Vercel

O projeto `quadro-comparativo-comaer` (time SUCONT) foi publicado a partir
deste arquivo. Depois de alterar o `index.html`, publique de novo o arquivo no
mesmo projeto, ou conecte este repositório ao projeto em
*Settings → Git* para que cada envio ao GitHub atualize o site.
