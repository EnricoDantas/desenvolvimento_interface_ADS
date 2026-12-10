# Registro de testes — Aula 3
| Caso | Dados de entrada | Esperado | Obtido | Status |
|---|---|---|---|---|
| 1 | Nome vazio; 8, 7, 9 | Preencha todos os campos. | Preencha todos os campos. ([print](teste-caso1.png)) | Passou |
| 2 | Nota inválida | Use notas entre 0 e 10. | Testado com nota 2 em branco (5, vazio, 8): "Preencha todos os campos." — o campo vazio é tratado antes da validação de intervalo ([print](teste-caso2.png)) | Diferente do esperado |
| 3 | -1, 7, 9 | Use notas entre 0 e 10. | Use notas entre 0 e 10. ([print](teste-caso3.png)) | Passou |
| 4 | 5, 5, 5 | Recuperação | Pedro Dantas: média 5.0. Situação: Recuperação. ([print](teste-caso4.png)) | Passou |
| 5 | 7, 7, 7 | Aprovado | Testado com 10, 7, 8: "Pedro Dantas: média 8.3. Situação: Aprovado." ([print](verificacao1.png)) | Passou |
