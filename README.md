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

## Saídas

- **Copiar tabela para o Word**: copia a tabela formatada para colar (Ctrl+V)
  no documento-modelo.
- **Baixar .docx**: gera o quadro completo (cabeçalho, tabela, local e
  "Elaborado por") em página A4 deitada.

Os textos são processados no navegador. Nada é enviado a servidor; o quadro
fica salvo apenas no navegador de quem o usa, até ser limpo.

## Estrutura

Um único arquivo, `index.html`, sem dependências nem etapa de build. Ele pode
ser aberto direto no navegador ou publicado como site estático.

## Publicar uma nova versão na Vercel

O projeto `quadro-comparativo-comaer` (time SUCONT) foi publicado a partir
deste arquivo. Depois de alterar o `index.html`, publique de novo o arquivo no
mesmo projeto, ou conecte este repositório ao projeto em
*Settings → Git* para que cada envio ao GitHub atualize o site.
