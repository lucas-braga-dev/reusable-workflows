# Exemplo de Workflow Reutilizável no GitHub Actions

Este repositório serve como exemplo prático de como criar e compartilhar um **Reusable Workflow** (Workflow Reutilizável) no GitHub Actions. 

O workflow disponível aqui apenas exibe uma mensagem de confirmação no console (`"Workflow reutilizável usado com sucesso!"`), servindo como base para testes de integração entre repositórios.

---

## 📁 Estrutura do Repositório

Para que um workflow possa ser reutilizado por outros repositórios, ele deve estar localizado obrigatoriamente dentro do diretório `.github/workflows/` e conter o gatilho `workflow_call`.

```text
.
├── .github/
│   └── workflows/
│       └── hello-reusable.yml   # Workflow reutilizável
└── README.md
```

---

## 🚀 Como utilizar este workflow em outro repositório

Para chamar este workflow a partir de outro projeto, crie um arquivo de workflow (por exemplo, `.github/workflows/testar-reutilizavel.yml`) no repositório de destino com o seguinte conteúdo:

```yaml
name: Executar Workflow Reutilizável

on:
  workflow_dispatch: # Permite executar manualmente pela aba "Actions" do GitHub

jobs:
  chamar-workflow-externo:
    uses: SEU-USUARIO/SEU-REPOSITORIO/.github/workflows/hello-reusable.yml@main
```

> **Nota:** Lembre-se de substituir `SEU-USUARIO`, `SEU-REPOSITORIO` e `@main` (caso sua branch principal seja `master` ou você queira apontar para uma *tag* específica, como `@v1`) pelos dados reais deste repositório.

---

## 📌 Pontos de Atenção

* **Visibilidade do Repositório:** Como este repositório é **público**, qualquer outro repositório (seja ele público ou privado) pode referenciar e executar este workflow sem a necessidade de configurações adicionais de permissão.
* **Sintaxe de Chamada (`uses`):** Diferente de *Actions* tradicionais que são chamadas dentro de `steps`, um workflow reutilizável é sempre chamado diretamente no nível de um `job`.
* **Versionamento:** Em ambientes de produção, recomenda-se apontar para uma *tag* de release (ex: `@v1.0.0`) ou para o *SHA* de um commit específico em vez de usar `@main`, garantindo que atualizações futuras não quebrem os repositórios dependentes.