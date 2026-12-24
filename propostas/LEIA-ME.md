# Propostas de visual para o README

Abra `preview.html` no navegador para comparar as três (com botão de tema claro/escuro).

| Proposta | Ideia | Combina com |
|---|---|---|
| `1-visao-computacional` | O perfil como a saída de um detector: caixas delimitadoras e um rastreador KCF animado | Destacar Visão Computacional |
| `2-estratos` | Caderno de campo de paleontologia: camadas geológicas como linha do tempo de aprendizado | Ter a identidade mais autoral |
| `3-model-card` | O perfil como um *model card* de ML, com tema claro e escuro | Recrutadores, leitura rápida |

## Como aplicar uma delas

Na raiz do repositório, troque `3-model-card` pela pasta escolhida:

```powershell
Copy-Item propostas\3-model-card\assets . -Recurse -Force
Copy-Item propostas\3-model-card\README.md . -Force
```

Depois faça o commit de `README.md` e `assets/`.

## Observações

- Os SVGs são arquivos do próprio repositório. Só as estatísticas e a cobra dependem de serviços externos.
- O card de *streak* do README atual não foi incluído: o serviço responde `503 DEPLOYMENT_PAUSED`.
- O card de estatísticas mostra os commits do último ano, sem o *rank*. Com `include_all_commits=true` o serviço público falhou ao buscar o total.
