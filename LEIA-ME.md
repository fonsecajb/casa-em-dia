# Guia rápido — Casa em Dia

## 1. Cadastre as moradoras

Na aba **Moradoras e regras**, cadastre cada moradora, a data de entrada e, se o contrato terminar, a data de saída. Para apagar definitivamente uma moradora, use **Excluir** na tabela e confirme; os lançamentos e ajustes individuais vinculados também serão apagados, evitando registros órfãos.

## 2. Configure valores recorrentes

- Em **Despesas mensais automáticas**, cadastre aluguel, internet e outras despesas fixas. Aluguel e condomínio de referência entram uma vez no resultado do rateio; valores de condomínio acima da referência e despesas marcadas pré-Fundo reduzem o saldo livre quando pagos. O Fundo bruto de referência é a diferença entre três mensalidades de referência e os valores de referência do aluguel e do condomínio; serve para calcular a retenção, sem ser somado novamente como entrada. O saldo livre considera rateios recebidos menos aluguel, condomínio e despesas confirmadas.
- Em **Receitas mensais automáticas**, cadastre outras receitas recorrentes, se houver.
- Confira o valor da mensalidade e os parâmetros do Termo.

A competência padrão começa no dia 10 e termina no dia 9 seguinte; configure o início em **Moradoras e regras**. A mensalidade vence no primeiro dia da competência. Quem encerrou o contrato antes do início não recebe previsão de mensalidade naquele período. Despesas e receitas recorrentes são geradas dentro dessa janela. A energia é uma despesa do Fundo.

## 3. Gere os lançamentos do mês

Selecione o mês e clique em **Gerar receitas e despesas**. O aplicativo cria previsões de mensalidades para as moradoras ativas e lança receitas e despesas recorrentes uma vez por mês. Elas ficam pendentes até a confirmação.

Na aba **Mensalidades**, confirme os pagamentos. Na aba **Lançamentos**, confirme os recebimentos e os demais pagamentos. Use **Editar valor** ao lado de qualquer lançamento para corrigir seu valor, mantendo a data, a competência e a situação. Em despesas do Fundo, escolha as participantes em **Ratear esta despesa do Fundo entre**; a divisão é igual e fica vinculada ao mês de referência, mesmo se o pagamento ocorrer depois. A data registrada na confirmação compõe o histórico financeiro. Para consultar um mês ou intervalo, use os campos **De/Até**; **Todo o período** mostra os lançamentos disponíveis até o mês ativo.

## 4. Confira a prestação de contas

O resumo, os saldos e o relatório respeitam o mês de referência selecionado. Use **Baixar relatório** para gerar um HTML que pode ser arquivado ou impresso. Confira os lançamentos e os valores calculados antes de cobrar, pagar ou devolver quantias.

O Fundo bruto de referência corresponde a três mensalidades de referência menos os valores de referência do aluguel e do condomínio. A retenção para reparos equivale a 10% dessa referência. O saldo livre é calculado com rateios recebidos menos aluguel, condomínio e despesas efetivamente pagas; a referência não é contada novamente como entrada. Aluguel e condomínio de referência entram uma vez no resultado do rateio; excedentes de condomínio e despesas pré-Fundo reduzem o saldo livre quando confirmados. Consumos e déficits cobertos pelo Fundo são refletidos nas cotas individuais; despesas do Fundo podem ser rateadas entre participantes escolhidas. Lançamentos duplicados ficam visíveis e cada pagamento confirmado entra no saldo até ser excluído ou corrigido. Abra a aba Regras do aplicativo para conferir os cálculos e as etapas manuais.

## 5. Regras do aplicativo

A aba **Regras do aplicativo** descreve as regras financeiras e contratuais consideradas, mostra como cada uma é aplicada e destaca o que precisa de conferência manual. A devolução paga encerra a cota individual; saldo residual não é uma segunda devolução nem uma perda.

## 6. Devoluções e encerramento

A aba **Devolução do Fundo** mostra saldos de moradoras com contrato encerrado, a devolução disponível e a memória do cálculo. A devolução só é lançada até o limite do saldo disponível e do Fundo livre, após as retenções obrigatórias. O pagamento confirmado também aparece no livro-caixa.

## 7. Configure o Google Drive

A configuração inicial exige Client ID, chave de API e número do projeto do Google Cloud. A chave deve permitir as origens `https://fonsecajb.github.io/*` e `https://docs.google.com/*`, e somente as APIs Google Picker e Google Drive. O OAuth Client ID Web deve autorizar a origem `https://fonsecajb.github.io`.

No aplicativo:

1. Informe esses três valores em **Sincronização com Google Drive** e clique em **Salvar configuração**.
2. Clique em **Escolher pasta** e selecione a pasta no Google Drive.
3. Clique em **Criar arquivo de dados nesta pasta** para gravar os dados deste navegador, ou em **Abrir arquivo existente** para selecionar um arquivo já compartilhado.
4. Aguarde a confirmação de sincronização antes de fechar o app.

Ao abrir o app de novo, ele tenta carregar o arquivo automaticamente. Se precisar tentar novamente ou o Google solicitar autorização, use **Carregar do Drive** na tela inicial. Depois da autorização, cada alteração salva no app é sincronizada. O mesmo botão força uma gravação manual. Para compartilhar o arquivo, conceda acesso somente às pessoas autorizadas, com permissão de edição para quem fará lançamentos. Contas em modo OAuth de teste também precisam estar listadas como usuárias de teste.

## Backups

Use **Backup** ou **Exportar backup JSON** regularmente. O backup contém dados financeiros; guarde-o em local privado e não o envie ao repositório público.

