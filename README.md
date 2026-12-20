# Moedux — ferramentas para agentes de IA

[Moedux](https://www.moedux.com/?utm_source=github&utm_medium=repo&utm_campaign=agent-tools) é um aplicativo brasileiro de finanças pessoais: transações, contas e estimativas de gasto viram um diagnóstico legível e uma próxima ação concreta.

Este repositório reúne os artefatos que um agente de IA precisa para usar o Moedux sem adivinhar formato de campo nem permissão de API. É um espelho público e versionado do que o próprio app publica em `/developers`.

**Seu orçamento mensal fecha?** [Some renda, moradia, alimentação, transporte e outros gastos; veja o total, quanto sobra ou falta e o valor por dia — sem cadastro.](https://www.moedux.com/calculadoras/gastos-mensais?utm_source=github&utm_medium=repo&utm_campaign=orcamento-mensal-evergreen)

**Prefere registrar os gastos no Excel?** [Baixe a planilha grátis com fórmulas para os totais e o saldo do mês — sem cadastro.](https://www.moedux.com/planilhas/controle-financeiro-pessoal?utm_source=github&utm_medium=repo&utm_campaign=controle-financeiro-2026)

## Servidor MCP (registro oficial)

O Moedux publica um servidor MCP remoto (Streamable HTTP) no **Registro Oficial de MCP**, sem cadastro nem chave de API:

- Endpoint: `https://www.moedux.com/mcp`
- Registro: `io.github.jhonnysabino/moedux@1.30.1` — https://registry.modelcontextprotocol.io/v0.1/servers/io.github.jhonnysabino%2Fmoedux/versions/1.30.1
- Server Card SEP-1649: https://www.moedux.com/.well-known/mcp.json
- Conector Glama (qualidade das ferramentas): https://glama.ai/mcp/connectors/io.github.jhonnysabino/moedux
- Lista de servidores MCP remotos, categoria Finance: https://github.com/punkpeye/awesome-remote-mcp-servers/pull/5498
- Saúde e ferramentas verificadas por terceiros: https://mcptry.com/servers/com.moedux/financas

[![Moedux MCP connector](https://glama.ai/mcp/connectors/io.github.jhonnysabino/moedux/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.jhonnysabino/moedux)
[![mcptry](https://mcptry.com/badge/com.moedux/financas)](https://mcptry.com/servers/com.moedux/financas)

Ferramentas disponíveis:

- `prever_mar_vermelho` — a data do Mar Vermelho e o próximo passo (o menor corte de gasto que o afasta), com link pré-preenchido e sem cadastro.
- `projetar_saldo_12_meses` — curva mês a mês do saldo em 12 meses, a data do Mar Vermelho e o menor corte de gasto, com link pré-preenchido e citação da fonte.
- `calcular_rescisao` — quanto recebo de rescisão: total e quebra por verba (saldo, 13º, férias, aviso, multa do FGTS).
- `calcular_seguro_desemprego` — quantas parcelas e o valor de cada parcela do seguro-desemprego.
- `calcular_salario_liquido` — quanto cai na conta: salário líquido com INSS e IRRF de 2026 separados.
- `calcular_salario_bruto_para_liquido` — o caminho inverso: quanto pedir de bruto para receber um valor líquido desejado, com INSS e IRRF de 2026.
- `calcular_consignado_clt` — margem consignável de 35% da remuneração disponível, o valor máximo que ela libera, a parcela, o total pago e o efeito no orçamento.
- `calcular_ferias` — quanto recebo de férias: dias gozados + 1/3, INSS e IRRF, e o abono de 10 dias isento (se vale vender).
- `calcular_fgts` — quanto tenho de FGTS: 8% do salário bruto por mês trabalhado.
- `calcular_saque_aniversario_fgts` — valor do saque-aniversário, saldo restante e alíquota efetiva.
- `calcular_decimo_terceiro` — 13º bruto, 1ª e 2ª parcelas já com INSS e Imposto de Renda.
- `calcular_inss` — desconto do INSS, alíquota efetiva e salário após o desconto.
- `calcular_inss_autonomo` — INSS do autônomo em 2026: 20% da base entre R$ 324,20 e R$ 1.695,11 no plano normal, ou 11% do mínimo (R$ 178,31) no simplificado.
- `calcular_pis_pasep` — abono PIS/PASEP: 1/12 do salário mínimo por mês trabalhado no ano-base e se a remuneração média dá direito.
- `calcular_custo_mei` — quanto custa o MEI em 2026: DAS fixo por atividade, o líquido do faturamento e quanto do teto de R$ 81.000 ele usa, com o limite de 2027 (R$ 110.000).
- `calcular_horas_extras` — valor da hora, horas extras a 50% ou 100% e o DSR que o banco de horas esquece.
- `calcular_reserva_emergencia` — reserva de emergência a partir dos gastos mensais: meta de 6 ou 12 meses, o que falta e em quanto tempo no ritmo de aporte informado.
- `calcular_quanto_guardar_por_mes` — aporte mensal que atinge uma meta no prazo, com o total depositado e comparação opcional com rendimento.
- `simular_emprestimo_pessoal` — parcela pela Tabela Price, total pago, juros e custo efetivo do contrato.
- `calcular_quanto_posso_gastar_por_dia` — teto de gasto diário a partir da Entrada mensal ou do saldo que já está na conta, depois de descontar as contas e o que quer guardar.
- `calcular_financiamento` — parcela pela Tabela Price a partir do valor do bem, entrada, prazo e taxa anual, com total pago, juros e a renda mínima que a parcela exige.
- `calcular_financiamento_veiculo` — parcela do financiamento de carro ou moto: valor do veículo, entrada, prazo em meses e taxa ao mês, com total pago, juros, renda mínima e o cenário sem entrada.
- `calcular_irpf` — Imposto de Renda na folha com a tabela de 2026 e a redução da Lei 15.270/2025: base, alíquota efetiva e salário líquido.
- `simular_consorcio` — parcela média do consórcio, custo da taxa de administração e economia em relação a um financiamento de mesmo valor e prazo.
- `dividir_contas_casal` — quanto cada um paga nas contas comuns do casal: divisão proporcional à renda, o 50/50 para comparar e o peso de cada método na renda de cada pessoa.
- `calcular_quanto_rende_por_mes` — quanto um valor rende por mês e em 12 meses na poupança, no CDI, no Tesouro Selic, em CDB ou em LCI/LCA, com a taxa de referência de novembro de 2026 ou a taxa mensal informada, e o tratamento de IR.
- `calcular_poupanca_ou_cdb` — se vale mais poupança ou CDB: a taxa do CDI em que o CDB ganha da poupança depois do Imposto de Renda (80,9% aos 6 meses, 78,3% aos 12, 76,0% aos 2 anos e 73,7% aos 5) e a comparação do valor informado, com o IR do prazo descontado.
- `calcular_quitar_dividas` — em quantos meses a dívida acaba com o saldo, os juros ao mês e a parcela informada, com o total pago, os juros e a parcela mínima que faz o saldo cair.
- `calcular_pagar_minimo_cartao` — quanto custa pagar o mínimo do cartão em 12 meses: total pago, juros, saldo restante e em quanto tempo o saldo cai pela metade, com a taxa média do rotativo do Banco Central.
- `calcular_juros_compostos` — quanto o dinheiro vira com valor inicial, aporte mensal, taxa e prazo: valor final, total investido, juros e o mês em que o saldo chega a R$ 1 milhão.
- `calcular_vale_transporte` — quanto o vale-transporte desconta do salário: 6% do salário, limitado ao custo do trajeto.
- `calcular_adicional_noturno` — adicional noturno com a hora de 52min30s no urbano (20%) e os 25% no rural sem hora reduzida.
- `calcular_banco_de_horas` — quanto vale o saldo do banco de horas em reais pelo divisor 220 até 15/12/2026 e 210 a partir de 16/12/2026, inclusive saldo negativo.
- `calcular_custo_carro` — custo mensal real de manter um carro, separando o que sai da conta (combustível, seguro, IPVA e manutenção) do custo total com depreciação.
- `calcular_alugar_ou_comprar_carro` — compara alugar e comprar o mesmo carro no mesmo horizonte, com a entrada, a parcela, os custos anuais e a depreciação de um lado e o aluguel do outro, descontando do carro a dívida que ainda resta.
- `calcular_custo_filho` — custo mensal e total até os 18 anos de criar um filho por fase, escola e plano de saúde, com a reserva de 6 meses e o link da calculadora.
- `calcular_custo_morar_sozinho` — custo mensal de morar sozinho por cidade (aluguel de 30 m² pela FipeZap), o salário bruto necessário para o líquido cobri-lo e a reserva de 3 meses para a mudança.

Exemplo de configuração para um cliente MCP:

```json
{
  "mcpServers": {
    "moedux": {
      "type": "streamable-http",
      "url": "https://www.moedux.com/mcp"
    }
  }
}
```

## Contrato da API

- Especificação OpenAPI 3.1: [`openapi.json`](openapi.json) — espelho de https://www.moedux.com/openapi.json
- Documentação para humanos: https://www.moedux.com/developers?utm_source=github&utm_medium=repo&utm_campaign=agent-tools
- Autenticação: HTTP Bearer com API Key criada em Configurações > API Keys no app.

Cada operação carrega `x-permission`. Peça sempre a permissão mínima: `diagnosis:read`, `transactions:read`, `transactions:write`, `scenarios:compare`, `scenarios:apply` ou `networth:read`.

## Skill do CLI

[`SKILL.md`](SKILL.md) ensina um agente a instalar e usar o `moedux-cli`, o cliente oficial da API `/api/v1` com entrada e saída JSON. Instalação:

```sh
curl -fsSL https://www.moedux.com/static/cli-install.sh | sh
```

O binário aceita `diagnosis`, `transactions list|add|edit|remove`, `networth` e `scenarios compare|apply`. A especificação em `openapi.json` é a fonte canônica quando houver divergência.

## Skill das calculadoras (MCP, sem chave)

[`SKILL.md`](https://www.moedux.com/static/skills/moedux-financas-br/SKILL.md) ensina um agente a responder perguntas de dinheiro do brasileiro com as 24 calculadoras públicas do servidor MCP `https://www.moedux.com/mcp` — rescisão, FGTS, 13º, férias, INSS, IRPF, seguro-desemprego, PIS/PASEP, salário líquido, horas extras, MEI, financiamento, empréstimo, consórcio, reserva, meta, gasto diário, rendimento, dívidas, cartão e Mar Vermelho. Não pede conta, API Key nem instalação.

Instalação em uma linha, no formato aberto de skills (Claude Code, Codex, Cursor, Gemini CLI, Hermes e compatíveis):

```sh
npx skills add jhonnysabino/moedux-financas-br
```

Repositório próprio da skill: https://github.com/jhonnysabino/moedux-financas-br — é o pacote que vai para marketplaces (Agensi, skills.sh) sem repackaging.

O arquivo pronto para marketplaces de skills está no release: [moedux-financas-br.zip](https://github.com/jhonnysabino/moedux-agent-tools/releases/download/skill-v1.0.0/moedux-financas-br.zip).

## Começando sem cartão

O cadastro cria 14 dias de teste gratuito, sem cartão: https://www.moedux.com/app/login?utm_source=github&utm_medium=repo&utm_campaign=agent-tools

Depois do teste, o plano custa **R$ 19,90/mês** ou **R$ 99/ano** (Pague 5, ganhe 7), com a **Garantia de Paz Financeira**: 30 dias, devolução de 100% se não servir. Consulte as condições atuais: https://www.moedux.com/pricing?utm_source=github&utm_medium=repo&utm_campaign=offer

## Guias de finanças pessoais

Conteúdo e ferramentas gratuitos, sem cadastro, reunidos em páginas públicas e no gist canônico do projeto:

- [Guia prático de controle financeiro com modelos CSV](https://gist.github.com/jhonnysabino/8e2a46d8947166f362cfaab7f3f7cee7#file-guia-controle-financeiro-md)
- [Reserva de emergência: como montar e quanto guardar](https://gist.github.com/jhonnysabino/8e2a46d8947166f362cfaab7f3f7cee7#file-guia-reserva-emergencia-md)
- [Comparativo de aplicativos de finanças pessoais](https://gist.github.com/jhonnysabino/8e2a46d8947166f362cfaab7f3f7cee7#file-guia-comparativo-apps-md)
- [Como organizar as contas e sair do vermelho](https://www.moedux.com/br/blog/organizar-contas-sair-do-vermelho?utm_source=github&utm_medium=repo&utm_campaign=leia-tambem) — diagnóstico em três passos, sem planilha.
- [Ver um exemplo do Mar Vermelho antes de começar](https://www.moedux.com/previa-mar-vermelho?pv_entrada=2500&pv_saida=3500&pv_saldo=3000&utm_source=github&utm_medium=repo&utm_campaign=amostra-mar-vermelho-agent-tools) — resultado pronto, sem informar dados nem criar conta.
- [Controle financeiro com IA](https://www.moedux.com/br/blog/controle-financeiro-com-ia?utm_source=github&utm_medium=repo&utm_campaign=leia-tambem) — como antecipar o Mar Vermelho com dados reais.
- [Quanto guardar por mês](https://www.moedux.com/br/blog/quanto-guardar-por-mes?utm_source=github&utm_medium=repo&utm_campaign=leia-tambem) — a conta do fluxo antes da meta e o papel do Gasto Diário.
- [Como calcular gastos mensais](https://www.moedux.com/br/blog/como-calcular-gastos-mensais?utm_source=github&utm_medium=repo&utm_campaign=leia-tambem) — separar Contas Fixas do gasto variável e chegar à variação mensal.
- [Orçamento mensal na prática (guia completo no gist)](https://gist.github.com/jhonnysabino/8e2a46d8947166f362cfaab7f3f7cee7#file-guia-orcamento-mensal-md) — passo a passo auto-contido, sem cadastro.

## Atualização

Os arquivos deste repositório são gerados a partir do código do app. Para atualizar, copie `cmd/moedux-cli/SKILL.md` e o `GET /openapi.json` da versão publicada.

---

Moedux · [Termos de uso](https://www.moedux.com/terms-of-use?utm_source=github&utm_medium=repo&utm_campaign=agent-tools) · [Privacidade](https://www.moedux.com/privacy-policy?utm_source=github&utm_medium=repo&utm_campaign=agent-tools)
