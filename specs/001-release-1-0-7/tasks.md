# Tasks: Versão 1.0.7

## Segunda distro (US3)
- [x] T001 `windows/new-distro.ps1`: UID sorteado em distro nova

## Personalização (US1, US2)
- [x] T002 `bootstrap/versions.env`: commit `20f19db` e impressões conhecidas
- [x] T003 `bootstrap/ia-wsl-personalizar`: estados ausente, fixada, anterior e externa
- [x] T004 `bootstrap/10-user.sh`: personalizar por último; não sobrescrever scripts dela; `patch-ui`
- [x] T005 `bootstrap/ia-wsl-collector-run`: `~/.local/bin` no PATH
- [x] T006 `bootstrap/verify.sh`: mostrar o estado

## Validação
- [x] T007 Cópias isoladas (quickstart A)
- [x] T008 Distro nova com a `ia-wsl` rodando (quickstart B)
- [x] T009 Atualização a partir da 1.0.6 (quickstart C)

## Publicação (US4)
- [x] T010 README, CHANGELOG, VERSIONS
- [x] T011 `dev`, `main`, tag `v1.0.7`; conferir clone sem login (quickstart D)
- [ ] T012 Atualizar a `ia-wsl` sem reiniciar o Omnigent e verificar

## Resultados (2026-12-21)
- Distro nova (`ia-wsl-107`), com a `ia-wsl` rodando: `TUDO OK`, serviços ativos; `-Update` também.
- Atualização da 1.0.6 (`ia-wsl-teste`, UID 4000): estado passou a `fixada`; serviços não sobem nela,
  como esperado antes do UID sorteado. Não foi testada atualização da 1.0.6 com serviços ativos
  nem a preservação de logins.
- Impressão digital calculada a partir do pacote oficial limpo (a primeira, tirada da distro em uso,
  estava errada).
