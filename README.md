# 🧪 Desafio Criativo: Prompt para Geração de Casos de Teste

Repositório criado para o **Desafio Criativo da DIO**, com o objetivo de estruturar um prompt reutilizável capaz de transformar a descrição de uma funcionalidade em uma suíte completa de casos de teste (caminho feliz, alternativo, erros/validações e casos de borda).

## 🎯 Funcionalidade Escolhida

**Aplicação de cupom de desconto no checkout** de um aplicativo de e-commerce de varejo.

## 🧩 Estrutura do Prompt

O prompt foi construído em 3 etapas:
1. **Contexto e Fluxo Principal:** definição clara do produto, perfil do usuário e passo a passo da ação sem ambiguidades.
2. **Regras de Negócio e Tipos de Caso:** limites numéricos, prazos, permissões por CPF, restrições contra alucinação de telas/mensagens e formato em tabela Markdown.
3. **Refinamento e Borda:** inclusão de valores exatos nos limites (`R$ 100,00` vs `R$ 99,99`; `23h59` vs `00h00`) e solicitação prévia de pontos ambíguos antes da geração da tabela.

## 📄 Arquivo do Prompt

O prompt completo está disponível em [`prompt-casos-de-teste.md`](./prompt-casos-de-teste.md) e reproduzido abaixo:

```markdown
Gere casos de teste para a funcionalidade descrita abaixo.

Funcionalidade: aplicação de cupom de desconto no checkout
Produto: aplicativo de e-commerce de varejo, onde clientes compram produtos e finalizam pedidos pelo celular
Quem executa essa ação: cliente logado com itens no carrinho, na etapa de revisão e pagamento do pedido

O caminho principal, passo a passo:
1. Na tela de resumo do pedido, o cliente toca no campo "Adicionar cupom de desconto" e digita o código promocional.
2. O cliente toca no botão "Aplicar".
3. O sistema valida o cupom, aplica o desconto apenas sobre o subtotal dos produtos (sem incluir o frete) e atualiza o valor total do pedido na tela.
4. O sistema exibe a mensagem "Cupom aplicado com sucesso" e o botão "Remover cupom" ao lado do código aplicado.

Regras de negócio que valem para essa funcionalidade:
- O cupom só é aceito em pedidos cujo subtotal dos produtos (sem o frete) seja de no mínimo R$ 100,00.
- Cada cupom tem data de validade e só pode ser utilizado até as 23h59 do dia de expiração.
- Cada cliente (identificado pelo CPF da conta) pode utilizar o mesmo código de cupom apenas 1 vez; cupons do tipo "Primeira Compra" só funcionam para contas sem nenhum pedido anterior pago.
- Não é permitido acumular dois cupons no mesmo pedido: enquanto houver um cupom aplicado, o campo "Adicionar cupom de desconto" fica desabilitado até o cliente tocar em "Remover cupom".
- Em caso de cupom inválido ou que viole qualquer regra acima, o sistema mantém o valor total inalterado e exibe uma mensagem de erro abaixo do campo informando o motivo da recusa.

Cubra obrigatoriamente estes tipos de caso:
- Caminho feliz: a execução completa, sem erro.
- Caminho alternativo: cliente que remove um cupom já aplicado tocando em "Remover cupom" e aplica outro código válido em seguida.
- Erro e validação: uma tentativa que viola cada regra listada acima, além de código inexistente ou campo vazio.
- Borda: subtotal dos produtos exatamente R$ 100,00; subtotal de R$ 99,99; aplicação às 23h59 do dia de vencimento; e aplicação às 00h00 do dia seguinte ao vencimento.

Quero receber 12 casos, em tabela Markdown com as colunas ID, Título, Tipo, Pré-condição, Passos, Resultado esperado.

O que evitar:
- Não invente campo, botão, tela ou mensagem que não aparece na descrição acima.
- Não repita o mesmo caso com outro título.
- Não escreva resultado esperado vago como "o sistema funciona corretamente". Diga o que aparece na tela.

Antes da tabela, liste em tópicos qualquer ponto da descrição que esteja ambíguo para você.
```

## 🚀 Como reutilizar

Para usar este prompt em outra feature, basta substituir os blocos **Funcionalidade**, **Produto**, **Quem executa**, **O caminho principal** e **Regras de negócio**, mantendo a estrutura de tipos de caso, bordas concretas e restrições.
