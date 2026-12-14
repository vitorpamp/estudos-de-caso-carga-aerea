# Preenchimento de pilhas de pallets

## Problema
Pallets e contêineres vazios (ULDs) são empilhados para transporte: uma base e até 24 unidades em cima. No sistema de controle de ULDs, cada pilha era lançada **campo por campo** numa grade, marcando qual é a base e quais vão por cima. Com várias pilhas por dia, era lento e fácil de errar.

## Solução
Um favorito que abre um painel na própria tela:

1. A pessoa cola a lista de ULDs, uma por linha, com uma linha em branco separando as pilhas.
2. **Conferir** mostra uma prévia e aponta os erros: código ilegível, ULD repetida, pilha sem destino, mais de 24 unidades, ULD que já está na grade.
3. **Preencher** escreve na grade: a base marcada como `C` e as demais como `X`.
4. Se não couber tudo, preenche até onde dá e guarda o restante. Depois do salvamento, continua de onde parou, mas só se conferir que a primeira parte foi salva igualzinha.
5. **Desfazer** limpa só o que o favorito preencheu, e não apaga nada que alguém editou à mão.

## Decisões técnicas
- O script **só escreve nos campos da grade de saída**: nunca clica em botões, nunca envia formulário, nunca faz requisição. O salvamento é sempre da pessoa.
- Aceita o código digitado de vários jeitos (com ou sem espaço, maiúscula ou minúscula) e valida o formato do padrão IATA.
- Núcleo da lógica separado da interface, o que facilitou os testes.

## Testes
- Testes unitários em Node.js da leitura e validação das listas.
- Clone da tela original para testar com dois cliques, sem internet.
- Teste de ponta a ponta automático no Chrome headless, que executa um roteiro de 5 cenários (pilha simples, preenchimento em duas partes, pendência perdida, ULD repetida, desfazer com edição manual).
