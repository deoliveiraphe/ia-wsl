# IA-wsl Constitution

## Core Principles

### I. Instalação reproduzível
Toda ferramenta e personalização MUST ter versão fixada em um único lugar. A exceção é o que o
fornecedor não permite fixar, que MUST ficar documentado.

### II. Repetir e atualizar não estraga
Rodar a instalação ou a atualização de novo MUST ser seguro e MUST NOT rebaixar, apagar ou
sobrescrever em silêncio o que a pessoa já tem.

### III. Sem segredos nem dados pessoais
O repositório é público. MUST NOT conter tokens, senhas, e-mails pessoais ou endereços internos.

### IV. Falhar de forma visível
Um passo opcional que falha MUST NOT abortar a instalação, e a verificação MUST acusar a falha e
indicar uma correção que não cause dano.

### V. Testado antes de publicar
Uma versão MUST passar por uma instalação completa em distro nova antes de receber a tag.

## Restrições

Alvo: Ubuntu no WSL 2, com systemd, criado a partir do Windows. O `.wslconfig` pode ser gerido
pela TI e MUST NOT ser alterado pelos scripts.

## Fluxo

Spec Kit, com revisão humana após spec, plano e tarefas. O trabalho sai em branch própria, passa
por `dev` e chega à `main` como release com tag.

## Governance

Esta constituição prevalece sobre outras práticas do repositório. Mudanças passam por revisão e
seguem versionamento semântico.

**Version**: 1.0.0 | **Ratified**: 2026-12-21 | **Last Amended**: 2026-12-21
