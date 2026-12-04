# Controle de Consumo - Comanda Individual

Aplicação web para controlar o consumo de uma mesa/comanda, acompanhar quantidades e fechar a conta com totalizadores e gráfico de distribuição.

**Demo:** [willonfelix.github.io/comanda-individual](https://willonfelix.github.io/comanda-individual/)

## Funcionalidades

- **Adicionar itens à comanda**: nome, categoria (Bebida ou Comida), preço unitário e quantidade.
- **Agrupamento automático**: itens com o mesmo nome e categoria têm a quantidade somada.
- **Edição rápida**: alterar quantidade na tabela, editar nome/preço com clique e remover itens.
- **Totalizadores em tempo real**: total de itens, valor total da conta e ticket médio por item.
- **Gráfico de consumo**: distribuição do valor gasto por categoria (Chart.js).
- **Múltiplas mesas**: criar, selecionar e renomear mesas.
- **Histórico de contas**: ao zerar a conta, o fechamento é salvo no histórico; é possível restaurar ou excluir registros.
- **Exportação e compartilhamento**:
  - **PDF**: geração via impressão do navegador.
  - **WhatsApp**: compartilhamento do resumo da conta.
  - **JSON**: exportar e importar dados da mesa atual.
- **Tema claro/escuro**: alternância de tema com persistência local.
- **Persistência local**: dados salvos no `localStorage` do navegador.
- **PWA**: inclui metadados de tema/manifesto e registro de Service Worker (`sw.js`), quando disponível no deploy.

## Como usar

1. Acesse a [aplicação publicada](https://willonfelix.github.io/comanda-individual/).
2. Selecione ou crie uma mesa no topo da página.
3. Preencha o item, categoria, preço unitário e quantidade.
4. Clique em **Adicionar à Conta**.
5. Acompanhe os totais e o gráfico de distribuição.
6. Ao finalizar, use **PDF**, **WhatsApp** ou **JSON** para exportar/compartilhar. Use **Zerar** para fechar a conta e salvar no histórico.

## Tecnologias

- **HTML5**
- **Tailwind CSS** (via CDN)
- **JavaScript** (vanilla)
- **Chart.js** (gráfico doughnut)
- **Font Awesome** (ícones)
- **LocalStorage** (persistência no navegador)

## Executar localmente

Como é uma aplicação estática, basta servir os arquivos em um servidor HTTP local.

```bash
# opção 1: Python
python3 -m http.server 8000

# opção 2: Node (npx)
npx serve .

Depois, abra http://localhost:8000 no navegador.

.
├── index.html
├── manifest.json      # opcional, para PWA
├── sw.js              # opcional, para Service Worker
└── icon-192.png       # opcional, ícone do app

# Observações

    Os dados ficam salvos apenas no navegador/dispositivo atual (não há backend).
    A exportação/importação JSON ajuda a fazer backup ou mover dados entre dispositivos.
    O histórico mantém até 50 contas fechadas.
