# Changelog

## v1.0.9
- Personalizacao atualizada para `1a065fe`: seletor exato de modelo, versao e esforco do Claude; catalogo local de versoes (`ia-wsl-claude-modelos`).

## v1.0.8
- Personalizacao: atualizar o patch nao estraga mais a copia do original (o `--reverter` volta a funcionar).
- A conversao de CRLF nao altera mais os arquivos internos do git em `/opt/ia-wsl`.

## v1.0.7
- Personalizacao fixada em `20f19db`: modelos e modos de permissao do Antigravity, botao Ordenar, correcao dos reinicios do host.
- Distro nova recebe UID sorteado: uma segunda distro passa a subir os servicos.
- Personalizacao instalada por fora do IA-wsl nao e mais alterada.
- O instalador nao sobrescreve mais os scripts da personalizacao; coletor de uso le o `agy`.

## v1.0.6
- Omnigent personalizado: por cima do 0.26.0 oficial, aplica `deoliveiraphe/omnigent-personalizado` no commit fixado em `versions.env`.
- `ia-wsl-patch-ui` reaplica a traducao e a personalizacao na ordem certa.
- `verify.sh` confere a personalizacao (`personaliz`).

## v1.0.5
- Chrome com janela no WSLg: instala os drivers graficos Mesa (`libgl1-mesa-dri`, `libegl-mesa0`, `libglx-mesa0`, `mesa-vulkan-drivers`, `mesa-utils`...) e `wl-clipboard`. Sem eles o Chrome abria sem mostrar a janela.
- `verify.sh` confere os drivers Mesa.

## v1.0.4
- `ia-wsl-login --status` e o `verify.sh` nao travam mais: checagens de login rodam sem terminal (sem prompt interativo) e com limite de tempo.

## v1.0.3
- `verify.sh`: checa o host pela API (`/v1/hosts`); `server status` so enxerga host em modo local.
- `verify.sh`: antes do primeiro reinicio (systemd ainda nao subiu) os servicos aparecem como PENDENTE, nao FALHA.
- `verify.sh`: corrige a checagem do `ia-wsl-login`.
- Recarga do host observa a credencial real do agy (`~/.gemini/antigravity-cli/antigravity-oauth-token`).

## v1.0.2
- Host do Omnigent como servico systemd (`omnigent-host.service`), conectado ao servidor da propria distro; sem comando manual.
- Recarga automatica do host quando as credenciais de claude, codex ou agy mudam.
- `ia-wsl-login` (menu de logins, `--status`, `--all`) e `ia-wsl-omni-restart`.
- `new-distro.ps1 -Name <distro> -Update` atualiza uma distro existente.

## v1.0.1
- Correcao de CRLF em clones feitos no Windows (normaliza para LF antes do bootstrap).

## v1.0.0
- Versao inicial: distro Ubuntu 26.04 com Omnigent, Claude Code, Codex, agy, Databricks CLI, Docker, Node, tradução pt-BR e aba Uso.
