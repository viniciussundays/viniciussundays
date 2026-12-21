# Pagamento duplicado: investigação e reteste

## Contexto e risco

Em um sistema financeiro, o fluxo habitual era pagar o pedido em parcela única. Quando o retorno da tela demorava, o usuário podia tentar pagar novamente. O risco era que a mesma operação gerasse dois registros de pagamento.

## Minha investigação

Comecei pela hipótese do duplo clique. Testei variações pela interface e consegui reproduzir o problema em outro cenário de navegação. Escrevi uma consulta SQL pelo número do pedido para conferir o que tinha sido gravado. A consulta mostrou dois registros de pagamento para a mesma operação.

Registrei o defeito com o ambiente, o comportamento esperado, uma captura de tela e a consulta usada para verificar a duplicidade. Isso deu ao desenvolvedor uma forma de conferir a evidência.

## Reteste e resultado

O defeito reapareceu após uma primeira correção. O desenvolvedor aprofundou a investigação e ajustou a idempotência no servidor. Repeti os cenários de interface, ampliei o reteste pela API e executei a mesma consulta SQL. Nos cenários retestados, as tentativas com a mesma chave de idempotência passaram a gerar um único registro de pagamento.

*Relato anonimizado de uma experiência profissional.*
