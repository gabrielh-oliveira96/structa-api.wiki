# Testes Manuais - Structa API

## Objetivo

Validar o cálculo de orçamento arquitetônico garantindo que todas as regras de negócio sejam aplicadas corretamente.

## Estratégia de Teste

• Fluxo principal (happy path)
• Validação de entrada
• Regras de negócio
• Valores limite

## Casos Executados

### CT03 - Validação de campo obrigatório

Cenário

• Envio de requisição sem o campo obrigatório "cliente"

Entrada

• JSON sem o campo "cliente"

Resultado esperado

• Retorno de erro 400 indicando campo obrigatório

Resultado obtido

• Status: 400 Bad Request
• Mensagem: "cliente" required

Status

• Aprovado

Evidência

• Ver página: Evidências