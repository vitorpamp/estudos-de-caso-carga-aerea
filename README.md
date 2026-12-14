# Estudos de caso: automação na operação de carga aérea

Três ferramentas que criei, por conta própria, para tarefas repetitivas que eu via todos os dias na operação de carga aérea de um aeroporto. Elas funcionam dentro de sistemas internos de uma companhia aérea, por isso **o código não está publicado aqui**: cada estudo de caso mostra o problema, a solução, as decisões técnicas e como ela foi testada.

| Ferramenta | Problema | Resultado |
|---|---|---|
| [Download de documentos de voo em lote](01-documentos-de-voo-em-lote.md) | Baixar o documento de carga de cada voo, um por um | Um clique baixa todos os voos da janela, com nome padronizado |
| [Preenchimento de pilhas de pallets](02-preenchimento-de-pilhas-de-pallets.md) | Digitar campo por campo cada pilha de até 25 ULDs | Cola a lista, confere erros e preenche a grade |
| [Malha e monitor de voos](03-malha-e-monitor-de-voos.md) | Montar a malha clicando voo a voo e perceber tarde atrasos e cancelamentos | Gera a planilha da malha e avisa mudanças a cada 15 minutos |

## O que as três têm em comum

- **Favorito com script (bookmarklet):** não instala nada no computador da empresa. Roda na página que já está aberta, usando o login que já existe.
- **Só lê ou só preenche:** nenhuma delas envia, salva ou aprova nada sozinha. A decisão final é sempre da pessoa.
- **Testadas fora do sistema real:** cada uma tem uma página de teste que imita a tela original com dados falsos, e testes automáticos em Node.js.

Tecnologias: JavaScript, Node.js (`node --test`), Chrome headless para testes de ponta a ponta.

Desenvolvidas com auxílio de IA: eu identifiquei os problemas, defini as regras e os limites de segurança, e validei cada ferramenta.

Autor: [Vitor Hugo](https://www.linkedin.com/in/vitorpamp)
