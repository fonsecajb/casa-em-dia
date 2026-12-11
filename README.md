# Casa em Dia

Aplicativo web para organizar despesas, rateios e prestação de contas de uma moradia compartilhada.

**Aplicativo publicado:** [fonsecajb.github.io/casa-em-dia](https://fonsecajb.github.io/casa-em-dia/)

O projeto é uma página estática: HTML, CSS e JavaScript em um único arquivo, sem servidor próprio. Pode ser hospedado gratuitamente no GitHub Pages.

## O que o aplicativo faz

- Mantém o mês de referência visível e permite navegar entre meses.
- Cadastra moradoras e permite excluí-las definitivamente, removendo junto seus lançamentos e ajustes vinculados para não deixar registros órfãos.
- Gera previsões mensais de mensalidades, receitas recorrentes e despesas padronizadas. Os lançamentos podem ser confirmados como pagos ou recebidos, e qualquer valor lançado pode ser editado.
- Mostra mensalidades em aberto, rateios individuais, evolução do Fundo e relatórios mensais exportáveis; permite filtrar o livro-caixa por mês, intervalo ou todo o período disponível.
- Inclui a aba **Regras do aplicativo**, que explica os cálculos e aponta diferenças e etapas ainda manuais em relação ao Termo.
- Permite registrar devoluções e perdas do saldo individual do Fundo dentro dos limites apresentados no aplicativo.
- Oferece backup e restauração em JSON.
- Pode sincronizar os dados com um arquivo JSON em uma pasta escolhida do Google Drive.

## Começar a usar

1. Abra o aplicativo pelo link publicado acima.
2. Em **Moradoras e regras**, cadastre cada moradora com as datas de entrada e, quando aplicável, de saída.
3. Configure as despesas mensais e receitas recorrentes. Confira o valor de aluguel, vencimentos e regras antes de iniciar.
4. Selecione o mês e use **Gerar receitas e despesas**. Os itens previstos aparecem em **Lançamentos**.
5. Confirme os recebimentos e pagamentos para que sejam considerados nos demonstrativos.
6. Baixe a prestação de contas HTML quando precisar arquivar ou imprimir o relatório.

A competência começa no dia 10 e termina no dia 9 seguinte, por padrão; o início pode ser alterado em **Moradoras e regras**. A mensalidade vence no primeiro dia da competência. Uma moradora que encerrou o contrato antes desse dia não recebe cobrança automática no período.

## Regras financeiras consideradas

O Fundo bruto de referência corresponde a três mensalidades de referência menos os valores de referência do aluguel e do condomínio. A retenção para reparos equivale a 10% dessa referência. O saldo livre é calculado com rateios recebidos menos aluguel, condomínio e despesas efetivamente pagas; a referência não é contada novamente como entrada. Aluguel e condomínio de referência entram uma vez no resultado do rateio; excedentes de condomínio e despesas pré-Fundo reduzem o saldo livre quando confirmados. Consumos e déficits cobertos pelo Fundo são refletidos nas cotas individuais; despesas do Fundo podem ser rateadas entre participantes escolhidas. Lançamentos duplicados ficam visíveis e cada pagamento confirmado entra no saldo até ser excluído ou corrigido. Abra a aba Regras do aplicativo para conferir os cálculos e as etapas manuais.

O relatório e a evolução financeira são limitados ao mês de referência selecionado. Confirme os valores antes de cobrar ou devolver qualquer quantia.

## Sincronização com Google Drive

Sem configurar o Drive, os dados ficam no armazenamento local do navegador e perfil usado. Com o Drive configurado, o aplicativo grava os dados em um arquivo JSON na pasta escolhida. O acesso aos arquivos é feito com o escopo `drive.file`, que limita o aplicativo aos arquivos criados por ele ou selecionados pelo usuário no Google Picker.

### Configuração do Google Cloud

No mesmo projeto Google Cloud:

1. Ative **Google Drive API** e **Google Picker API**.
2. Crie uma chave de API. Restrinja a chave a sites e inclua `https://fonsecajb.github.io/*` e `https://docs.google.com/*`. Restrinja também as APIs permitidas a Google Picker API e Google Drive API.
3. Configure o consentimento OAuth. Para uso em teste, escolha **External** e adicione cada conta Google que usará o app em **Test users**.
4. Crie um OAuth Client ID do tipo **Web application**, com origem JavaScript autorizada `https://fonsecajb.github.io`.
5. Copie o Client ID, a chave de API e o número do projeto para **Moradoras e regras → Sincronização com Google Drive**.

### Conectar os dados

1. Salve a configuração no aplicativo.
2. Clique em **Escolher pasta** e autorize o acesso à sua conta Google.
3. Clique em **Criar arquivo de dados nesta pasta** para iniciar um arquivo no Drive. Para dados que já existem em outro dispositivo ou perfil, escolha **Abrir arquivo existente** e selecione o JSON correto.
4. Aguarde a mensagem **Sincronizado com o Google Drive** antes de fechar a página.

Ao reabrir, o aplicativo tenta carregar os dados automaticamente. O botão **Carregar do Drive**, na tela inicial, permite tentar o carregamento novamente. Se o Google pedir nova autorização, use-o para autorizar e carregar os dados. Cada pessoa que usará os mesmos dados precisa estar autorizada no app de teste e ter permissão de edição no arquivo ou pasta compartilhada do Drive. O compartilhamento é controlado pelo Google Drive.

O token de acesso não é mantido depois que a página fecha. O app tenta restabelecer o acesso ao abrir; alterações são sincronizadas automaticamente enquanto houver autorização. **Salvar alterações** também força uma gravação manual no Drive. Faça backups periódicos.

## Publicação

O GitHub Pages publica o `index.html` na raiz do repositório. Para manter o site no ar, habilite Pages nas configurações do repositório usando a branch `main` e a pasta raiz (`/`). Cada commit na branch principal inicia uma nova publicação.

## Arquivos deste repositório

- `index.html` — aplicativo completo, incluindo estilos e scripts.
- `README.md` — visão geral, configuração do Drive e publicação.
- `LEIA-ME.md` — tutorial de uso para as rotinas do aplicativo.

## Privacidade e limites

O repositório e o código do aplicativo são públicos. Não inclua neste repositório backups, nomes e dados financeiros das moradoras, chaves de API, arquivos de prestação de contas ou documentos contratuais. O aplicativo não processa pagamentos, não substitui conferência contábil e não possui autenticação própria; a autorização dos dados no Drive depende das permissões configuradas no Google.

