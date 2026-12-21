# Feature Specification: CRLF sem tocar no git e personalização corrigida (v1.0.8)

**Feature Branch**: `fix/instalador-crlf`

**Created**: 2026-12-21

**Status**: Draft

**Input**: User description: "vamos corrigir os defeitos"

## Problema

1. Ao copiar o repositório para a distro, o instalador remove CRLF de quase todos os arquivos,
   inclusive os internos do git, e corrompe o histórico em `/opt/ia-wsl`.
2. A correção do patch no `omnigent-personalizado` só chega às instalações com um novo commit fixado.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - A cópia na distro continua íntegra (Priority: P1)

**Independent Test**: instalar numa distro nova e conferir o repositório copiado.

**Acceptance Scenarios**:

1. **Given** um clone feito no Windows com CRLF, **When** instala, **Then** os scripts rodam e o
   histórico em `/opt/ia-wsl` continua legível.

### User Story 2 - Instalar a personalização corrigida (Priority: P1)

**Acceptance Scenarios**:

1. **Given** a v1.0.8, **When** instala ou atualiza, **Then** recebe o commit corrigido e a
   verificação mostra "fixada".
2. **Given** uma distro 1.0.7, **When** atualiza, **Then** passa para a nova sem reinstalar nada à mão.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: A conversão de fim de linha MUST NOT alterar os arquivos internos do git.
- **FR-002**: O commit fixado MUST ser o da correção `004-backup-original` do personalizado.
- **FR-003**: Uma distro 1.0.7 MUST ser reconhecida e atualizada, sem virar "instalada por fora".
- **FR-004**: A publicação MUST passar por pull request para `dev` e depois para `main`.

## Success Criteria *(mandatory)*

- **SC-001**: A verificação de integridade do git em `/opt/ia-wsl` não acusa erro.
- **SC-002**: Instalação nova e atualização da 1.0.7 terminam sem falhas na verificação.

## Assumptions

- Depende da correção no `omnigent-personalizado` estar integrada antes.
