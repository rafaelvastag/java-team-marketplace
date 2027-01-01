# Princípios do projeto

Valem para toda história. Ajuste ao time e mantenha curto: os agentes leem este arquivo sempre.

## Escopo

1. Só se implementa o que está em uma spec aprovada.
2. Regra sem fonte vira pergunta, nunca suposição.
3. Toda regra de negócio aponta para uma RN em `docs/reforma/` ou uma decisão registrada na spec.
4. Um PR tem um único propósito.

## Arquitetura

5. Hexagonal estrita: as dependências apontam para dentro. `domain` e `application` não conhecem Spring, MongoDB nem mensageria.
6. Abstração nova só com dois casos reais. As portas da arquitetura são a exceção.
7. Dependência nova só com justificativa no plano aprovado.

## Confiabilidade

8. Consumidor de mensagem é idempotente.
9. Toda chamada externa tem timeout e comportamento definido em caso de falha.
10. Transição de estado inválida é rejeitada e registrada.
11. Valor monetário usa `BigDecimal`, com escala e arredondamento definidos por regra.

## Observabilidade

12. Toda fila consumida e toda transição de estado emitem as métricas da skill `observabilidade`, mesmo que a spec não cite.
    Falha de telemetria nunca afeta o processamento, e todo fluxo tem teste que prova isso.

## Testes

13. Todo critério de aceite tem ao menos um cenário automatizado.
14. Teste valida comportamento, não detalhe de implementação.

## Segurança

15. Nenhum segredo, dado pessoal ou dado de cliente em código, log, teste, spec ou prompt.
