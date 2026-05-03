# Testes Manuais - Structa API

## Objetivo

Validar o cálculo de orçamento arquitetônico garantindo que as regras de negócio sejam aplicadas corretamente.

## Estratégia de Teste

• Fluxo principal (happy path)
• Validação de entrada
• Regras de negócio
• Testes de valores limite

---

## Casos Executados

### CT01 - Calculo completo

Cenario

• Calculo com m2 e adicionais (renders, moveis modulados e paginacao de pisos)

Resultado esperado

• Valor final = 10500

Resultado obtido

• Valor final = 10500

Status

• Aprovado

Evidencia

• Ver pagina: Evidencias

---

### CT02 - Calculo sem adicionais

Cenario

• Calculo apenas com valor base (sem adicionais)

Resultado esperado

• Valor final = 5000

Resultado obtido

• Valor final = 5000

Status

• Aprovado

Evidencia

• Ver pagina: Evidencias

---

### CT03 - Campo obrigatorio ausente

Cenario

• Envio de requisicao sem o campo obrigatorio "cliente"

Resultado esperado

• Retorno de erro 400

Resultado obtido

• Status: 400 Bad Request

Status

• Aprovado

Evidencia

• Ver pagina: Evidencias

---

### CT04 - Calculo apenas com render

Cenario

• Calculo com apenas render como adicional

Resultado esperado

• Valor final = 5400

Resultado obtido

• Valor final = 5400

Status

• Aprovado

Evidencia

• Ver pagina: Evidencias

---

### CT05 - Calculo apenas com moveis modulados

Cenario

• Calculo com apenas moveis modulados como adicional

Resultado esperado

• Valor final = 8000

Resultado obtido

• Valor final = 8000

Status

• Aprovado

Evidencia

• Ver pagina: Evidencias

---

### CT06 - Calculo apenas com paginacao de pisos

Cenario

• Calculo com apenas paginacao de pisos como adicional

Resultado esperado

• Valor final = 5300

Resultado obtido

• Valor final = 5300

Status

• Aprovado

Evidencia

• Ver pagina: Evidencias

---

### CT07 - Valores zerados

Cenario

• Todos os adicionais com valor 0

Resultado esperado

• Apenas valor base considerado (5000)

Resultado obtido

• Valor final = 5000

Status

• Aprovado

Evidencia

• Ver pagina: Evidencias
