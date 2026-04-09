# Registro de Resolução de Conflito

**O que causou o conflito:** O conflito ocorreu no arquivo 'conflito.txt' porque as branches 'feat/conflito-azul' e 'feat/conflito-verde' alteraram a mesma linha do arquivo com conteúdos diferentes (uma definindo como azul e a outra como verde).

**Como decidi qual versão manter:** Decidi manter a versão da branch verde para finalizar o merge, pois foi a última alteração lógica planejada para o exercício.

**Comando usado para marcar como resolvido:** Após editar o arquivo manualmente para remover as marcações (<<<<<<<, =======, >>>>>>>), utilizei o comando 'git add exercicios/ex03-conflito/conflito.txt' e em seguida 'git commit' para concluir o merge.
