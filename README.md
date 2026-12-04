# Central de Alertas e Filtros — Industrial Control Tower

Sprint 3 — módulo demonstrativo de monitoramento de ocorrências operacionais industriais.

## Funcionalidades

- Painel de indicadores: alertas ativos, críticos, em andamento e resolvidos.
- Lista de alertas com busca por identificador, título, pedido/material, departamento e responsável.
- Filtros combináveis por criticidade, departamento, categoria, status e período.
- Abas para todos, não lidos, abertos, em andamento e resolvidos.
- Ordenação por data mais recente ou mais antiga.
- Painel de detalhes com origem, impacto operacional e recomendação de ação.
- Fluxo de tratamento: assumir alerta, marcar como resolvido e marcar como lido.
- Histórico mantido na lista após a resolução.
- Layout responsivo para desktop, tablet e celular.

## Cenários simulados

A base inicial contém exemplos fictícios de:
- Pedido com risco de atraso.
- Estoque crítico de matéria-prima.
- Ordem de produção atrasada.
- Sobrecarga de capacidade produtiva.
- Divergência logística.

Os dados ficam no estado da interface e são reiniciados ao recarregar a página. Não há integração com ERP/MES, banco de dados ou sistemas industriais reais nesta entrega. As recomendações são exemplos baseados em regras de negócio e devem ser avaliadas pelos responsáveis.

## Tecnologias

- React 18
- Vite 6
- CSS responsivo
- Lucide React

## Executar localmente

```bash
npm install
npm run dev
```

Para gerar a versão de produção:

```bash
npm run build
npm run preview
```

## Estrutura

```
index.html
src/
  App.jsx
  main.jsx
  styles.css
package.json
```


## Módulos relacionados da Sprint

- [Gerenciamento de Entregas](https://github.com/rlzp123/Gerenciamento-de-Entregas-) — cadastro, consulta, atualização de status e acompanhamento das datas previstas e realizadas.
- [Testes de Entregas e Alertas](https://github.com/rlzp123/Testar-Funcionalidades-de-Entregas-e-Alertas) — testes automatizados das regras de prazo, geração de alertas, filtros e fluxo de tratamento.

> Os módulos usam dados demonstrativos e ainda não estão conectados a um backend compartilhado.
