# Validação

## A. Cópias isoladas (sem tocar na distro em uso)

HOME temporário e variáveis `OMNIGENT*`/`CLAUDE*` removidas.

| Partida | Esperado |
|---|---|
| Omnigent limpo | aplica `20f19db`, registro gravado |
| 1.0.6 (`334441ca`, sem registro) | atualiza |
| repetir | nada muda |
| patch alterado à mão (externa) | hashes iguais antes e depois, aviso |
| sem rede | termina, verificação acusa |

## B. Distro descartável, com a `ia-wsl` rodando

Instalar, reiniciar a distro e rodar o `verify.sh`: zero falhas, serviços ativos nas duas.

## C. Atualização

Em outra distro descartável, instalar a v1.0.6, criar uma conta extra, atualizar e conferir.

## D. Publicação

Depois de publicar, clonar a tag sem login e conferir que o README só cita a 1.0.7.

Apagar distros de teste só com autorização.
