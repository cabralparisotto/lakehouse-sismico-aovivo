# lakehouse-sismico-aovivo
Pipeline medalhão de terremotos no Databricks.

## Executar com Databricks Asset Bundles

O bundle define o Job `pipeline_terremotos`, que executa as cargas Bronze
USGS e EMSC, processa ambas na Silver e atualiza a Gold usando compute
serverless. Os parâmetros padrão são `ano=2025` e `extrair=nao`.

### Pré-requisitos

- Databricks CLI instalado.
- Acesso a um workspace Databricks com Unity Catalog e compute serverless.
- Um perfil CLI autenticado para esse workspace.

Autentique-se (substitua a URL pelo endereço do workspace):

```bash
databricks auth login --host https://<workspace-url> --profile sismico
```

Valide e publique o bundle no target de desenvolvimento:

```bash
databricks bundle validate --target dev --profile sismico
databricks bundle deploy --target dev --profile sismico
```

Execute o Job:

```bash
databricks bundle run --target dev --profile sismico pipeline_terremotos
```

Os parâmetros `ano` e `extrair` podem ser alterados antes da execução. Com
`extrair=nao`, o Job consome os arquivos já existentes na landing; use
`extrair=sim` para buscar dados nas APIs. O usuário que executa o Job precisa
de permissão para criar/escrever os volumes e tabelas `sismos` usados pelos
notebooks.
