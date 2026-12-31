<div align="center">

![Python](https://img.shields.io/badge/PYTHON-102844?style=for-the-badge&logo=python&logoColor=F5CD82) ![SQL](https://img.shields.io/badge/SQL-F5CD82?style=for-the-badge&logo=sqlite&logoColor=102844) ![Automação](https://img.shields.io/badge/AUTOMAÇÃO-102844?style=for-the-badge)

# Edjane Caetano de Souza

**Sistemas de Informação · UNIFEV**　|　Busco estágio remoto em TI

[Portfólio](https://edjane-dev.github.io/)　·　[LinkedIn](https://www.linkedin.com/in/edjane-caetano-de-souza-b4345943)　·　[Projetos no LinkedIn](https://www.linkedin.com/in/edjane-caetano-de-souza-b4345943/details/projects/)

</div>

Sou formada em Administração e Matemática. Na secretaria escolar, trabalhei com compras, pagamentos e prestação de contas. Essa experiência orienta meus estudos em back-end, automação e análise de dados.

## Portfólio técnico — entregas e estágio de desenvolvimento

| Projeto | Situação | Evidência |
|---|---|---|
| Conferência de pagamentos | Demonstração e código disponíveis | [Código e testes](https://github.com/EDJANE-dev/conferencia-pagamentos) · [Demonstração](https://edjane-dev.github.io/) |
| CAETRIX Finance Beauty | Protótipo em desenvolvimento | [Simulador com dados fictícios](https://caetrix-demos-interativas.ableapple32768.chatgpt.site/) |
| CAETRIX Edu | Demonstração educacional | [Desafio interativo](https://caetrix-demos-interativas.ableapple32768.chatgpt.site/) |
| Automação de documentos | Planejamento e casos de teste; implementação pendente | Plano de teste abaixo |

## Conferência de pagamentos

Como distinguir uma compra parcelada de um possível pagamento em duplicidade? [Este projeto em Python](https://github.com/EDJANE-dev/conferencia-pagamentos) cruza dois arquivos CSV e gera um relatório para revisão.

| Cenário fictício | Resultado |
|---|---|
| Compra de R$ 100 paga em parcelas de R$ 30 e R$ 70 | Total confere |
| Compra de R$ 80 com dois pagamentos de R$ 80 | Possível duplicidade e valor divergente |

Verificação técnica em 31/12/2026: quatro testes automatizados aprovados; seis referências processadas, quatro sinalizadas para revisão; relatório gerado idêntico ao exemplo versionado.

[Explorar a demonstração](https://edjane-dev.github.io/) · [Consultar os testes](https://github.com/EDJANE-dev/conferencia-pagamentos/blob/main/test_conferir.py)

## CAETRIX · Projetos independentes

Criei a CAETRIX para explorar dois temas que conheço de perto, a organização financeira e a educação.

- **Finance Beauty** — simule um atendimento e veja quanto sobra depois dos custos.
- **CAETRIX Edu** — teste uma regra de estoque e receba uma explicação da resposta.

[Experimentar as demonstrações com dados fictícios](https://caetrix-demos-interativas.ableapple32768.chatgpt.site/)

## Power Automate · Plano de teste para anexos

Estou planejando um fluxo para guardar anexos do Outlook no OneDrive e registrar cada recebimento no Excel. O desafio é evitar que arquivos com o mesmo nome sejam sobrescritos.

| Teste com dados fictícios | Resultado esperado |
|---|---|
| Receber dois e-mails diferentes com um anexo chamado `pedido.pdf` em cada um | Preservar os dois arquivos e registrar duas origens distintas |
| Reprocessar a mesma mensagem com o mesmo anexo | Manter apenas um registro para aquele anexo |
| Receber uma mensagem sem anexos | Encerrar o fluxo sem criar arquivo nem linha vazia |

A chave proposta combina o identificador da mensagem com o do anexo. A implementação e a validação desses testes ainda estão pendentes.

## O que estou estudando

- **Python** para automatizar conferências de planilhas.
- **SQL** para relacionar compras e pagamentos.
- **HTML, CSS e JavaScript** para criar interfaces de consulta.
