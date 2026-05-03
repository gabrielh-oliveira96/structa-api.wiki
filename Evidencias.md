## CT01 - Calculo completo

Requisicao com todos os campos obrigatorios e adicionais preenchidos.

![CT01 - Calculo completo](https://github.com/user-attachments/assets/4d3ac883-bc5d-40ae-9a6a-a0c79077d797)

Resultado obtido:
- Status: 200 OK
- valorFinal: 10500

---

## CT02 - Calculo sem adicionais

Requisicao sem adicionais (todos valores zerados).

![CT02 - Calculo sem adicionais](https://github.com/user-attachments/assets/8bb6ae32-3966-4758-8d63-eae397ef8f38)

Resultado obtido:
- Status: 200 OK
- valorFinal: 5000

Pendente

---

## CT03 - Campo obrigatorio

Requisicao enviada sem o campo obrigatorio "cliente".

![CT03 - Campo obrigatorio](https://github.com/user-attachments/assets/c9a6d6fe-753b-4bfc-91af-edf000c14672)

Resultado obtido:
- Status: 400 Bad Request
- Mensagem: "cliente" required

---

## CT04 - Calculo apenas com render

Requisicao com apenas render como adicional.

![CT04 - Apenas render](https://github.com/user-attachments/assets/e2d1e08e-46e7-4937-af31-b6e984a82f9f)

Resultado obtido:
- Status: 200 OK
- valorFinal: 5400

---

## CT05 - Calculo apenas com moveis modulados

Requisicao com apenas moveis modulados como adicional.

![CT05 - Apenas moveis](https://github.com/user-attachments/assets/de846abf-74c7-4595-937f-ed8e766ecb88)

Resultado obtido:
- Status: 200 OK
- valorFinal: 8000

---

## CT06 - Calculo apenas com paginacao de pisos

Requisicao com apenas paginacao de pisos como adicional.

![CT06 - Apenas paginacao](https://github.com/user-attachments/assets/13ba551c-d52c-4fd2-b6c8-0b5196ad083f)

Resultado obtido:
- Status: 200 OK
- valorFinal: 5300

---

## CT07 - Valores zerados

Requisicao com todos os adicionais zerados.

![CT07 - Valores zerados](https://github.com/user-attachments/assets/9b624f10-68c2-4697-81fd-9e942a10336a)

Resultado obtido:
- Status: 200 OK
- valorFinal: 5000
