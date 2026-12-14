# Download de documentos de voo em lote

## Problema
Antes de cada voo, a equipe precisa do documento com a lista de carga reservada (booking list). No sistema interno, ele era baixado **voo por voo**: abrir, escolher a versão, baixar, renomear. Com dezenas de voos por turno, isso tomava tempo e gerava arquivo com nome errado ou versão desatualizada.

## Solução
Um favorito do navegador que, com um clique:

1. Busca os voos que saem da base e ainda não decolaram, da hora atual até as 06:00 do dia seguinte (voo atrasado continua na lista por até 2 horas).
2. Escolhe a versão certa do documento por uma regra configurável: a última, a última válida, ou as duas quando a última foi rejeitada.
3. Baixa e renomeia cada arquivo num padrão único: `voo_base_data_versão.pdf`.
4. Mostra uma tabela colorida: baixado, já baixado antes, voo sem documento ainda e erro.

Na próxima execução, só baixa o que é novo (guarda por 3 dias o que já foi baixado).

## Decisões técnicas
- Faz só três tipos de chamada ao sistema, uma de cada vez e com pausa entre elas, para não sobrecarregar o servidor. Qualquer outro endereço é bloqueado pelo próprio script.
- Nenhum dado sai do navegador.
- Modo diagnóstico: gera um arquivo para conferir fuso horário e status dos voos, com e-mails mascarados, sem baixar nada.
- Tudo configurável num bloco `CONFIG` no topo do código.

## Testes
- **49 testes automáticos** da lógica de filtro, versões e nomes (`node --test`).
- Página de teste que imita o sistema com dados falsos e um servidor simulado, para validar antes de usar no sistema real.
