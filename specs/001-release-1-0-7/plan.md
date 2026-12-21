# Implementation Plan: Versão 1.0.7 como versão principal

**Branch**: `feat/v1.0.7` | **Date**: 2026-12-21 | **Spec**: [spec.md](./spec.md)

## Summary

Fixar a personalização em `20f19db`, ensinar o instalador a reconhecer o que já está instalado
antes de tocar, sortear o UID de distros novas e publicar a 1.0.7. Detalhes em
[research.md](./research.md).

## Technical Context

**Language/Version**: Bash, PowerShell 5.1, Python 3.12 (só biblioteca padrão)
**Primary Dependencies**: Omnigent 0.26.0, omnigent-personalizado `20f19db`, `uv`, `node`, systemd
**Storage**: nenhum; impressões digitais em `versions.env`
**Testing**: cópias isoladas do Omnigent (HOME próprio) e instalação completa em distro descartável
**Target Platform**: Ubuntu 26.04 no WSL 2, criado pelo Windows
**Project Type**: scripts de instalação
**Constraints**: distros WSL 2 compartilham cgroup e rede; `.wslconfig` não é alterado

## Constitution Check

| Princípio | Como o plano atende | Situação |
|---|---|---|
| I. Reproduzível | commit completo em `versions.env` | OK |
| II. Não estraga | instalação feita por fora não é tocada | OK |
| III. Sem segredos | nada novo; só hashes de arquivos | OK |
| IV. Falha visível | `verify.sh` informa o estado e a ação segura | OK |
| V. Testado antes | distro nova é condição para a tag | OK |

Revisto após o desenho: sem violações.

## Project Structure

```text
bootstrap/
├── versions.env          # novo commit fixado
├── ia-wsl-personalizar   # reconhece o estado antes de aplicar
├── 10-user.sh            # ordem dos passos; não sobrescreve scripts da personalização
├── ia-wsl-collector-run  # PATH com ~/.local/bin
└── verify.sh             # informa o estado
windows/new-distro.ps1    # UID sorteado em distro nova
README.md, CHANGELOG.md, VERSIONS.md
```

**Structure Decision**: mesma estrutura; nenhum arquivo novo de código.

## Ordem de entrega

1. Segunda distro (história 3), porque o teste das outras depende dela.
2. Reconhecimento do estado e novo commit (histórias 1 e 2).
3. Documentação, teste completo, `dev`, `main` e tag (história 4).

## Riscos

- O teste completo leva cerca de 20 minutos por distro e depende do download do Ubuntu.
- A atualização reinicia o Omnigent da distro atualizada. Só ocorre quando pedida.
