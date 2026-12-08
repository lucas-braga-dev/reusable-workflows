# Exemplos de Reutilização no GitHub Actions

Este repositório serve como exemplo prático de como criar e compartilhar automações reutilizáveis no GitHub Actions utilizando duas abordagens diferentes:

1. **Reusable Workflow (Workflow Reutilizável):** Executado no nível de `job`, exibindo a mensagem `"Workflow reutilizável usado com sucesso!"`.
2. **Composite Action (Ação Composta):** Executada dentro de `steps` no mesmo ambiente do job atual, exibindo a mensagem `"Parabéns, você usou uma composite action!"`.

---

## 📁 Estrutura do Repositório

```text
.
├── .github/
│   └── workflows/
│       └── hello-reusable.yml          # Workflow reutilizável (nível de job)
├── actions/
│   └── mensagem-sucesso/
│       └── action.yml                  # Composite Action (nível de step)
└── README.md
```

---

## 🚀 1. Como usar o Workflow Reutilizável (`job`)

Ideal quando você quer reutilizar um ou mais **jobs inteiros** (que rodam em máquinas virtuais separadas).

### Código do workflow de destino:

Crie um arquivo `.github/workflows/testar-workflow.yml` no repositório onde deseja usá-lo:

```yaml
name: Executar Workflow Reutilizável

on:
  workflow_dispatch: # Permite executar manualmente pela aba "Actions" do GitHub

jobs:
  chamar-workflow-externo:
    uses: SEU-USUARIO/SEU-REPOSITORIO/.github/workflows/hello-reusable.yml@main
```

---

## ⚡ 2. Como usar a Composite Action (`step`)

Ideal quando você quer reutilizar uma sequência de comandos/passos **dentro de um job existente**, compartilhando o mesmo runner e os arquivos já baixados (workspace).

### Definição da action (`actions/mensagem-sucesso/action.yml`):

```yaml
name: 'Mensagem de Sucesso'
description: 'Exibe uma mensagem de confirmação no console'

runs:
  using: 'composite'
  steps:
    - name: Exibir mensagem
      run: echo "Parabéns, você usou uma composite action!"
      shell: bash
```

### Código do workflow de destino:

Crie ou edite um workflow no repositório de destino chamando a pasta da action dentro de `steps`:

```yaml
name: Executar Composite Action

on:
  workflow_dispatch:

jobs:
  meu-job:
    runs-on: ubuntu-latest
    steps:
      - name: Chamar composite action
        uses: SEU-USUARIO/SEU-REPOSITORIO/actions/mensagem-sucesso@main
```

---

## 📊 Resumo das Diferenças

| Característica        | Workflow Reutilizável                   | Composite Action                                      |
| :-------------------- | :-------------------------------------- | :---------------------------------------------------- |
| **Onde fica no repo** | `.github/workflows/nome.yml`            | `qualquer-pasta/action.yml` (ou na raiz)              |
| **Onde é chamado**    | Diretamente no `job`                    | Dentro de `steps` de um `job`                         |
| **Sintaxe no `uses`** | Aponta para o **arquivo** (`.yml@main`) | Aponta para a **pasta** (`.../mensagem-sucesso@main`) |
| **Ambiente (Runner)** | Sobe um runner próprio                  | Roda no mesmo runner do job atual                     |

---

## 📌 Pontos de Atenção

* **Dados do Repositório:** Lembre-se de substituir `SEU-USUARIO`, `SEU-REPOSITORIO` e `@main` (caso sua branch principal seja `master` ou utilize tags) pelos dados reais deste repositório.
* **Visibilidade Pública:** Como este repositório é **público**, qualquer outro repositório (público ou privado) pode referenciar e executar tanto o workflow quanto a composite action sem configurações extras de permissão.
* **Versionamento:** Em projetos reais, prefira fixar uma *tag* de release (ex: `@v1.0.0`) ou um *commit SHA* em vez de `@main` para evitar que mudanças futuras quebrem workflows dependentes.
