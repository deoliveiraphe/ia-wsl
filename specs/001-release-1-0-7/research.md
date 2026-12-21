# Research

## 1. Por que a segunda distro não sobe os serviços

Confirmado no journal da distro de teste: `user@4000.service: Failed to spawn executor: Device or
resource busy`. As distros dividem a árvore de cgroups, e `user-4000.slice` já é da primeira.

- **Decision**: distro nova recebe um UID sorteado entre 4001 e 59999.
- **Rationale**: não precisa iniciar as outras distros para perguntar o UID delas.
- **Alternatives**: consultar todas as distros (as liga e é lento); contador no Windows (mais um
  estado para se perder). Colisão no sorteio: cerca de 1 em 56 mil.
- Distros existentes não mudam de UID. A `ia-wsl-teste` atual precisa ser recriada.

## 2. Como saber se a personalização instalada é nossa

O `instalar.sh` não registra a versão, e a distro em uso foi atualizada por fora do IA-wsl.

- **Decision**: comparar uma impressão digital (ver data-model.md) com as conhecidas em
  `versions.env`, sem arquivo de registro. Assim a distro em uso, que já está no `20f19db`,
  volta a ser reconhecida sem reaplicar nada.
- **Consequência**: se não bate, é "instalada por fora" e nada é tocado.

## 3. O que o `instalar.sh` novo faz a mais

Cria o link do login do `agy`, registra os logins atuais, instala dois ajustes de systemd e mais
três scripts. Precisa funcionar sem systemd de usuário na primeira instalação; o `daemon-reload`
já é tolerado.

## 4. Conflito de scripts

O `10-user.sh` instala `ia-wsl-collector-run` depois da personalização e apagaria a correção que
faz o uso do `agy` ser lido. Ele também instala versões antigas de `ia-wsl-host-run` e
`ia-wsl-login`, sem contas extras.

- **Decision**: aplicar a personalização como último passo antes de iniciar os serviços; levar a
  linha de `PATH` para o nosso `ia-wsl-collector-run`; não sobrescrever esses três scripts quando
  já houver personalização instalada.

## 5. Observadores de login parados (FR-002)

Na distro em uso pararam às 14:09 de 2026-12-21; a causa não foi identificada. Eles estão
habilitados. O teste em distro nova verifica se sobem após o reinício.
