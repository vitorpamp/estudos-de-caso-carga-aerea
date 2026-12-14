# Malha e monitor de voos

## Problema
A equipe montava a malha do dia (todos os voos de duas bases, com rotas e horários) **clicando voo a voo** num painel de acompanhamento, e copiando para uma planilha. Mudanças de horário, cancelamentos e troca de aeronave eram percebidas tarde, o que afetava o prazo de fechamento da documentação de cada voo.

## Solução
Dois favoritos que leem os dados do painel em vez de clicar:

- **Malha:** gera a planilha `.xls` da malha dos próximos dias no mesmo layout que a equipe já usava, com uma aba extra de conferência.
- **Monitor:** confere os voos a cada 15 minutos e avisa o que mudou desde a última leitura: horário, chegada na base (que muda o prazo da documentação), cancelamento, voo que sumiu, possível renumeração, rota, aeronave e voo novo. Se a sessão cair, mostra uma faixa vermelha e volta sozinho depois do novo login.

## Decisões técnicas
- **Só leitura:** a única chamada de rede é a mesma consulta que o painel já faz.
- Conversão de fuso horário entre UTC e horário local por estação, com aviso quando um horário parece inconsistente.
- Rotas com escala geram as duas pernas (ex.: A→B→C vira "A B C" e "B C").
- Lógica compartilhada num núcleo puro, usado pelos dois favoritos.
- Modo diagnóstico com amostra dos dados para validar as premissas no primeiro uso.

## Testes
- **47 testes automáticos** em Node.js (fuso, rotas, janela de horário, prazos e comparação entre leituras).
- Checklist de validação lado a lado com o processo manual antes de adotar.
