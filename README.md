# JD Finances

App web de finanças pessoais: login com Google, dados na nuvem (Firebase), funciona offline e pode ser instalado no celular.

## Atualizar o site que já está no ar

1. Extraia este zip e entre na pasta.
2. Rode `firebase deploy` (o projeto `jdfinances-8c205` já está em `.firebaserc`).

O arquivo `firebase-config.js` já traz a configuração do seu projeto.

**Importante:** esta versão muda as regras de segurança (`firestore.rules`) para aceitar os itens dentro de um lançamento. O `firebase deploy` já publica as regras junto. Sem elas, salvar um lançamento com itens é recusado (o resto continua funcionando).

Depois de publicar, abra o site uma vez com internet. Na segunda abertura o app já carrega sem conexão. Se o navegador mostrar a versão antiga, feche e abra de novo o site (o service worker troca de versão na visita seguinte).

## Novidades

- Visual novo: cartão de saldo em destaque, lista agrupada por dia, formulário em painel, tema claro e escuro automático.
- Offline: o app abre sem internet; lançamentos feitos offline ficam no aparelho e são enviados sozinhos quando a conexão volta. O selo no topo mostra Sincronizado, Sincronizando ou Offline.
- Repetir lançamento: todo mês (2 a 60 meses) ou parcelado (ex.: Notebook 1/4, 2/4...).
- Alerta de contas vencidas e das que vencem em até 7 dias; toque para ir ao mês.
- Busca e filtros (Todos, Despesas, Receitas, Pendentes).
- Desfazer após excluir um lançamento.
- Gráfico do ano inteiro e maior categoria de gasto.
- Exportar CSV do mês ou do ano (aba Mais).

## Novidades da versão 3

- **Itens dentro do lançamento:** em Novo/Editar, toque em "+ Adicionar item ao valor". Cada item soma ao valor base e o total aparece na hora ("Valor base + itens = Total"). A lista mostra "N itens" e o CSV traz uma coluna Itens.
- **Aba Análise:** o que priorizar (contas em ordem: vencidas, essenciais, flexíveis), essenciais x flexíveis, orçamento por categoria, onde economizar (categorias acima da média dos 3 meses anteriores e corte de 10% nos flexíveis), gastos que se repetem e categorias sem gastos há mais tempo.
- **Dashboard anual:** em Gráficos, aba Ano: totais, taxa de poupança, média mensal, saldo acumulado, categorias do ano, comparação com o ano anterior, pago e a pagar.
- **Orçamento mensal** por categoria (aba Mais) com alerta na tela inicial quando passa do limite.
- **Essencial ou flexível:** marque cada categoria de despesa em Mais.
- **Duplicar para o próximo mês** dentro do lançamento.

## Novidades da versão 4

- **Início redesenhado** no estilo de um app de bancos: cartão com saldo atual e previsto, despesas do mês (pagas e a pagar), receitas do mês (recebidas e a receber), barra de limite do mês e a situação das contas ("Todas as contas pagas" ou quantas faltam).
- **Lista com ícone por categoria** e o status à direita: relógio (a pagar, a receber ou vencido) ou check (pago, recebido). Toque no status para alternar.
- **Nova aba Planejar:** quanto posso gastar por dia sem me endividar (até o próximo salário), como o valor foi calculado, contas até o salário e o simulador "Posso comprar isso?" (à vista ou parcelado).
- **Ajustes do planejamento:** saldo inicial das contas, reservas e dia do salário (ou automático, pela próxima receita a receber). Ficam salvos na nuvem. Não exige mudar as regras do Firestore.

## Novidades da versão 5 (JD Finances)

- **Novo nome e identidade:** JD Finances, com logo exclusivo (J e D com uma linha de crescimento), ícones do app, favicon, tela de abertura e tela de login novos.
- **Visual de fintech premium:** cartões em camadas, vidro fosco moderado, gradientes verde-esmeralda, tema claro e escuro (Mais > Aparência: Auto, Claro ou Escuro).
- **Início:** cartão com saldo total atual, receitas e despesas do mês com a variação em relação ao mês anterior, saldo do mês e saldo previsto. O olho esconde ou mostra todos os valores do app.
- **Cartões de resumo:** despesas do mês (pagas e a pagar), receitas previstas (recebidas e a receber), contas pendentes, próximos vencimentos, limite de gastos e economia acumulada. O ícone "i" de cada um explica o cálculo.
- **Gráficos interativos:** toque ou passe o mouse para ver os detalhes. Novos: evolução do saldo e indicadores de economia mensal. Os gráficos do mês e do ano continuam em Gráficos.
- **Lançamentos:** ícone da categoria com seta de receita ou despesa, selos de parcelado (2/4) e recorrente, novos filtros (Vencidos, Concluídos, Recorrentes), contagem em cada filtro e filtro por categoria.
- **Formulário redesenhado** com os mesmos campos e recursos.
- **Menu:** barra inferior no celular e menu lateral no computador.
- **Carregamento:** tela de abertura e esqueletos de carregamento.

Nada mudou na estrutura dos dados nem nas regras do Firestore: não precisa republicar as regras. A preferência de tema e de ocultar valores fica salva só no aparelho.

## Instalar no celular

Android (Chrome): menu > Instalar app. iPhone (Safari): Compartilhar > Adicionar à Tela de Início.

## Arquivos

- `index.html`: o app inteiro.
- `icon*.svg`, `icon*.png`, `favicon-32.png`: logo e ícones do JD Finances.
- `sw.js`: guarda os arquivos do app para abrir offline.
- `firebase-config.js`: chaves do seu projeto Firebase.
- `firestore.rules`: cada usuário só acessa os próprios dados.
- `firebase.json`, `.firebaserc`: configuração de publicação.
- `manifest.webmanifest`, `icon*`: instalação como app.


## Versão 6: Relatório Inteligente

Nova aba **Relatório** (menu inferior no celular, menu lateral no computador).

- **Período:** Mensal ou Anual, usando as mesmas setas de mês e ano do app.
- **Base:** *Realizado* (só o que foi pago e recebido) ou *Previsto* (tudo o que foi lançado). Períodos em andamento abrem em Previsto.
- **Seções:** resumo do período, onde você mais gastou (top 3 e participação %), o que aumentou ou diminuiu, capacidade de economia e evolução patrimonial com reservas.
- **Regras de cálculo:** todos os valores vêm dos lançamentos já salvos. Nada é gravado neles. Não há percentual quando o período anterior não tem dados ou a base é zero. Parcelas e recorrências contam uma vez, no mês de vencimento. O total de um lançamento com itens já inclui os itens.
- **Banco de dados:** o histórico das reservas é gravado em `users/{uid}/meta/hist` (campo `rs`, um valor por mês `AAAA-MM`). As regras do Firestore já liberam `meta/*` só para o dono, então **não é preciso mudar as regras**. Nenhum documento existente foi alterado.
- **Publicar:** `firebase deploy`. Abra o site uma vez com internet depois do deploy para o modo offline pegar a versão nova (cache `jd-v6`).


## Versão 7: interface simplificada

- Só o cartão do saldo (e o de Planejamento) ficam em destaque. O resto virou seções abertas, separadas por linhas finas.
- Os indicadores do Início, da Análise, dos Gráficos e do Relatório mantêm todas as informações, sem caixas dentro de caixas.
- A lista de lançamentos é uma lista contínua, agrupada por dia.
- Corrigida a etiqueta "Recorrente" nos lançamentos, que estava grande demais desde a versão 6.
- Nenhuma mudança no Firebase, nas regras ou nos dados. Cache do modo offline: `jd-v7`.
