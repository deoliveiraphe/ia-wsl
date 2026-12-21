# Data Model

## Impressão digital
Nomes dos arquivos com cópia `.orig-troca-agente` mais o conteúdo dos `.py`. As conhecidas ficam
em `versions.env`. Não há arquivo de registro.

## Estados
| Estado | Condição | Instalar/atualizar | Verificação |
|---|---|---|---|
| ausente | nenhuma cópia | aplica a fixada | FALHA |
| fixada | impressão do commit fixado | reaplica | OK |
| anterior | impressão de versão anterior | atualiza | FALHA |
| externa | nenhuma bate | não toca | OK com aviso |
