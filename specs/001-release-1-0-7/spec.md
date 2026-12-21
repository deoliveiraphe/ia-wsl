# Feature Specification: Versão 1.0.7 como versão principal

**Feature Branch**: `feat/v1.0.7`

**Created**: 2026-12-21

**Status**: Draft

**Input**: User description: "certo e a 1.0.7 vira a principal", sobre os itens: atualizar a
personalização do Omnigent instalada e permitir uma segunda distro na mesma máquina.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Instalação nova com a personalização atual (Priority: P1)

Quem instala do zero recebe o mesmo Omnigent personalizado que usamos hoje.

**Why this priority**: a versão publicada instala uma personalização antiga.

**Independent Test**: instalar em distro nova e rodar a verificação.

**Acceptance Scenarios**:

1. **Given** um computador sem a distro, **When** a pessoa instala a 1.0.7, **Then** ela tem o
   seletor de modelos e os modos de permissão do Antigravity, o botão Ordenar e as demais
   mudanças da personalização fixada, com a interface em português.
2. **Given** a instalação concluída e a distro reiniciada, **When** roda a verificação, **Then**
   o resultado é sem falhas, inclusive os observadores de login.

---

### User Story 2 - Atualizar sem perder o que já existe (Priority: P1)

Quem já tem a distro atualiza para a 1.0.7 sem perder logins, contas extras ou mudanças.

**Why this priority**: hoje a correção sugerida pela verificação desfaz parte da personalização
quando a distro está mais nova que o repositório.

**Independent Test**: atualizar uma distro 1.0.6 e uma com personalização mais nova.

**Acceptance Scenarios**:

1. **Given** uma distro 1.0.6, **When** atualiza, **Then** passa a ter a personalização da 1.0.7
   e mantém logins, conversas e contas extras.
2. **Given** uma distro com personalização instalada por fora do IA-wsl, **When** atualiza ou reaplica
   a interface, **Then** nada é rebaixado e a pessoa é avisada.
3. **Given** essa mesma distro, **When** roda a verificação, **Then** não há falha falsa nem
   sugestão que cause perda.

---

### User Story 3 - Segunda distro na mesma máquina (Priority: P2)

Quem já tem uma distro IA-wsl cria outra, para testar, e ela funciona.

**Why this priority**: sem isso não dá para testar uma versão antes de publicar.

**Independent Test**: com uma distro em uso, criar outra e verificar as duas.

**Acceptance Scenarios**:

1. **Given** uma distro IA-wsl em execução, **When** instala uma segunda, **Then** os serviços
   das duas ficam ativos e a primeira continua igual.

---

### User Story 4 - A 1.0.7 é a versão principal (Priority: P1)

Quem segue o README recebe a 1.0.7.

**Why this priority**: pedido explícito.

**Independent Test**: copiar os comandos do README e conferir a versão instalada.

**Acceptance Scenarios**:

1. **Given** a versão publicada, **When** a pessoa segue o README, **Then** todos os comandos
   apontam para a 1.0.7, que também é o conteúdo da linha principal do repositório.

### Edge Cases

- Sem rede para baixar a personalização: a instalação termina e a verificação acusa.
- A distro existente tem arquivos de personalização alterados à mão.
- A segunda distro é criada enquanto a primeira está parada, e depois as duas rodam juntas.
- As duas distros disputam a porta da interface.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: A instalação MUST aplicar a versão da personalização publicada em 2026-12-21
  (`20f19db`), fixada em um único lugar.
- **FR-002**: A instalação nova MUST terminar com os serviços da personalização ativos depois do
  reinício da distro.
- **FR-003**: Atualizar ou reaplicar MUST NOT alterar uma personalização instalada por fora do IA-wsl.
- **FR-004**: A verificação MUST distinguir "ausente", "anterior", "fixada" e "instalada por
  fora", e só sugerir correção que não cause perda.
- **FR-005**: Uma segunda distro criada pelo instalador MUST ter os serviços funcionando ao lado
  da primeira.
- **FR-006**: A documentação MUST descrever a segunda distro como ela de fato funciona.
- **FR-007**: A 1.0.7 MUST ser publicada na linha principal, com tag, e o README, o histórico de
  mudanças e a lista de versões MUST apontar para ela.
- **FR-008**: As tags anteriores MUST continuar disponíveis.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Instalação nova termina com zero falhas na verificação.
- **SC-002**: Duas distros em execução juntas, ambas com zero falhas.
- **SC-003**: Atualizar uma distro mantém 100% dos logins e contas extras.
- **SC-004**: Nenhum comando do README aponta para versão anterior à 1.0.7.

## Assumptions

- A personalização continua fixada em uma versão exata, sem seguir a mais recente sozinha.
- O Omnigent oficial continua na 0.26.0.
- Publicar a 1.0.7 não atualiza sozinho a distro em uso; isso é feito à parte, quando pedido,
  porque derruba as sessões abertas.
- O teste usa uma distro descartável; apagar a `ia-wsl-teste` atual depende de autorização.
