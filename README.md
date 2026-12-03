XFLOW
=====

Editor de planilhas simples e rápido para Windows 10 e 11. Você organiza dados em células, usa fórmulas, formata como quiser, trabalha com várias abas e exporta para CSV ou XLSX (Excel).

Versão: 1.0.0


FUNÇÕES DO PROGRAMA
-------------------

1) Planilha
   - Grade com 100 colunas (A, B, C...) e 1000 linhas.
   - Selecione uma célula com o clique ou um conjunto de células arrastando o mouse.
   - Arraste a borda de uma coluna ou de uma linha para mudar a largura ou a altura.
   - Digite direto na célula para escrever, ou use duplo clique (ou a tecla F2) para editar o que já está lá.

2) Barra de fórmulas
   - Caixa com o endereço da célula atual (por exemplo, A1).
   - Campo "fx" para ver e editar o conteúdo ou a fórmula da célula.
   - Indicador de modo no canto: "Pronto" ou "Editar".

3) Fórmulas
   Comece com o sinal de igual (=). Funções disponíveis:
   - Matemáticas: SUM, AVERAGE, MIN, MAX, ABS, ROUND, INT, MOD, POWER e SQRT
   - Contagem: COUNT e COUNTA
   - Lógicas: IF e IFERROR
   - Texto: LEN, LEFT, RIGHT, MID, UPPER, LOWER, TRIM, CONCAT e CONCATENATE
   - Data e hora: HOJE (TODAY) e AGORA (NOW)
   Também funcionam os operadores + - * / ^ %, o & para juntar textos, as comparações (<>, >=, <=), os intervalos (como A1:B5) e as referências com $.

4) Várias abas
   - Começa com três abas: Plan1, Plan2 e Plan3.
   - Botão "+" para criar uma nova aba.
   - Duplo clique no nome da aba para renomear.
   - Clique com o botão direito na aba para Renomear, Duplicar ou Excluir (a última aba que sobrar não pode ser excluída).

5) Formatação
   - Tamanho da fonte: 8, 9, 10, 11, 12, 14, 16, 18, 20 e 24.
   - Negrito, itálico e sublinhado.
   - Alinhamento à esquerda, centralizado e à direita.
   - Cor de fundo e cor do texto da célula.
   - Bordas.
   - Mesclar células.

6) Formato de número
   - Geral, Número, Moeda (R$), Porcentagem e Data, no padrão brasileiro.

7) Importar e exportar
   - Importar: abre um arquivo CSV e coloca os dados na aba atual.
   - Exportar como CSV: salva a aba atual com os valores já calculados e formatados.
   - Exportar como XLSX: salva todas as abas em um arquivo do Excel (XFlow.xlsx), mantendo as fórmulas, cores, negrito, bordas, formatos de número, células mescladas e larguras de coluna e linha.

8) Desfazer e refazer
   - Botões na barra de ferramentas, ou Ctrl+Z e Ctrl+Y.

9) Soma, média e contagem
   - Ao selecionar várias células com números, o rodapé mostra automaticamente a Soma, a Média e a Contagem da seleção.

10) Atalhos de teclado
   - Setas: mover entre as células
   - Tab: ir para a célula da direita
   - Enter ou F2: editar a célula
   - Esc: cancelar a edição
   - Delete ou Backspace: apagar o conteúdo da célula
   - Ctrl+C e Ctrl+V: copiar e colar
   - Ctrl+B, Ctrl+I e Ctrl+U: negrito, itálico e sublinhado
   - Ctrl+Z e Ctrl+Y: desfazer e refazer


RECURSOS DO APLICATIVO
----------------------

- Menu do botão direito com: Recortar, Copiar, Colar, Selecionar tudo, Recarregar e Verificar atualizações.
- Sobrepor Janelas: opção no menu do botão direito que mantém o programa sempre por cima das outras janelas.
- Tamanho da janela: abre em 1200 x 800 e não deixa diminuir abaixo de 640 x 480.
- Servidor local interno (porta 34567): o conteúdo do editor vem embutido no próprio programa.
- Atualização automática via GitHub: o programa tem suporte a verificar novas versões, mas essa opção ainda não está configurada nesta versão.
- Interface escura, confortável para os olhos.


OBSERVAÇÕES IMPORTANTES
-----------------------

- A planilha não é salva automaticamente. Se você fechar o programa, os dados são perdidos. Exporte para CSV ou XLSX antes de fechar.
- A importação aceita apenas arquivos CSV. Arquivos XLSX não podem ser abertos nesta versão.
- A exportação para CSV salva só a aba que está aberta no momento. Para levar todas as abas, use o XLSX.


TECNOLOGIAS
-----------

- Electron (aplicativo desktop)
- HTML, CSS e JavaScript puro
