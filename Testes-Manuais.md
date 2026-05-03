# Testes Manuais - Structa API

## Objetivo

Validar o cálculo de orçamento arquitetônico garantindo que as regras de negócio sejam aplicadas corretamente.

## Estratégia de Teste

• Fluxo principal (happy path)
• Validação de entrada
• Regras de negócio
• Valores limite

## Casos Executados

### CT01 - Calculo completo

Cenario

• Calculo com m2 e adicionais

Resultado esperado

• Valor final calculado corretamente

Status

• Aprovado

---

### CT02 - Calculo sem adicionais

Cenario

• Calculo apenas com valor base (sem adicionais)

Resultado esperado

• Valor final igual ao valor base

Status

• Pendente

---

### CT03 - Campo obrigatorio ausente

Cenario

• Envio sem campo obrigatorio "cliente"

Resultado esperado

• Erro 400

Status

• Aprovado

---

### CT04 - Calculo apenas com render

Cenario

• Calculo com apenas render

Resultado esperado

• Valor final = base + render

Status

• Pendente

---

### CT05 - Calculo apenas com moveis modulados

Cenario

• Calculo com apenas moveisModulados

Resultado esperado

• Valor final = base + moveisModulados

Status

• Pendente

---

### CT06 - Calculo apenas com paginacao de pisos

Cenario

• Calculo com apenas paginacaoPisos

Resultado esperado

• Valor final = base + paginacaoPisos

Status

• Pendente

---

### CT07 - Valores zerados

Cenario

• Todos adicionais com valor 0

Resultado esperado

• Apenas valor base considerado

Status

• Pendente
