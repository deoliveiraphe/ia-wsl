# Implementation Plan: v1.0.8

**Branch**: `fix/instalador-crlf` | **Date**: 2026-12-21 | **Spec**: [spec.md](./spec.md)

## Summary

Excluir `.git` da conversão de CRLF e fixar o personalizado corrigido.

## Desenho

- `windows/new-distro.ps1`: `find /opt/ia-wsl -path /opt/ia-wsl/.git -prune -o -type f ...`.
- `bootstrap/versions.env`: novo commit. A impressão digital deve continuar `23c429d5b8a0807d`,
  porque a correção muda como o patch é aplicado, não o resultado. Assim uma distro 1.0.7 aparece
  como "fixada" e recebe o commit novo ao atualizar. O teste confirma; se a impressão mudar, a atual
  vai para a lista de anteriores.
- README, CHANGELOG, VERSIONS: 1.0.8.

## Constitution Check

Versão fixada em um lugar (I); atualizar não rebaixa (II); sem dados pessoais (III); distro nova
antes da tag (V); publicação por `dev` e `main` via PR.
