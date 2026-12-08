# dotfiles

Meu ambiente **CachyOS + KDE + Umbriel + Noctalia**, gerenciado com [chezmoi](https://www.chezmoi.io/).

O objetivo é simples: numa instalação nova, um único comando deixa o sistema do jeito que eu uso, com pacotes, configurações e wallpapers. Os temas dos apps são gerados pelo próprio Noctalia.

## Ambiente

| Camada | Ferramenta |
|---|---|
| Distribuição | [CachyOS](https://cachyos.org/) (instalado com KDE Plasma) |
| Compositor | [Umbriel](https://docs.noctalia.dev/umbriel/) |
| Shell / barra | [Noctalia](https://docs.noctalia.dev/) v5 |
| Terminal | kitty + zsh + starship |
| Extras | fastfetch |

O KDE Plasma fica instalado como sessão alternativa, mas nenhuma configuração dele é versionada aqui.

## Instalação numa máquina nova

Partindo de um CachyOS recém-instalado com KDE:

```sh
sudo pacman -S --needed chezmoi git
chezmoi init --apply mathcolombo
```

O `chezmoi init` clona este repositório e o `--apply` coloca as configurações no lugar e roda os scripts de instalação de pacotes.

> **Atenção:** revise antes de aplicar numa máquina que já tem configurações próprias. Use `chezmoi init mathcolombo` e depois `chezmoi diff` para ver o que seria alterado.

## Princípios

1. **Versionar a fonte, nunca o resultado.** Entram configurações escritas à mão e templates. Arquivos gerados (como as paletas que o Noctalia cria para cada app) ficam de fora e são recriados na máquina.
2. **Noctalia com link simbólico.** As mudanças feitas pela interface do Noctalia (`~/.local/state/noctalia/settings.toml`) gravam direto num arquivo deste repositório.
3. **Pacotes declarados.** Tudo que eu escolhi instalar fica listado em `.chezmoidata/packages.yaml`, dividido em `repo`, `aur` e `flatpak`. O que já vem com o CachyOS não entra.
4. **Nativo primeiro.** A ordem é repositório oficial, depois AUR, e só então Flatpak (Flathub, modo `--user`), para apps sem versão nativa. Assim os temas do Noctalia e as integrações do sistema chegam aos apps.
5. **Nada sensível.** Este repositório é público: sem tokens, chaves ou dados pessoais.

## Estrutura

```
.
├── .chezmoidata/
│   └── packages.yaml          # pacotes: repo, aur, flatpak
├── .chezmoiignore             # o que não vai para a home
├── run_onchange_before_10-install-packages.sh.tmpl  # pacman + paru + flatpak
├── run_onchange_after_20-mise-install.sh.tmpl       # mise install
├── dot_config/
│   ├── umbriel/               # config.toml + src/*.toml
│   ├── umbriel-mimeapps.list  # apps padrão só no Umbriel (pastas → luciole)
│   ├── mise/                  # versões globais das stacks (config.toml)
│   ├── kitty/                 # kitty.conf (o tema vem do Noctalia)
│   ├── fastfetch/             # config.jsonc + logo.jpg
│   └── starship.toml          # prompt do zsh
├── dot_local/
│   ├── bin/pkg-diff           # compara pacotes instalados com o packages.yaml
│   └── state/noctalia/        # link simbólico settings.toml → noctalia-gui/
├── noctalia-gui/
│   └── settings.toml          # o que a interface do Noctalia grava
├── dot_zshrc                  # zsh com oh-my-zsh do sistema + starship + mise
├── dot_zprofile               # shims do mise para apps fora do terminal
└── Pictures/
    ├── Wallpapers/
    ├── Profiles/
    └── Stickers/              # imagens dos widgets da tela de bloqueio
```

## Uso no dia a dia

```sh
chezmoi edit ~/.config/umbriel/src/keybinds.toml   # editar pela fonte
chezmoi add ~/.config/algum/arquivo                 # passar a versionar um arquivo
chezmoi diff                                        # ver o que mudaria
chezmoi apply                                       # aplicar
chezmoi cd                                          # abrir o repo para commit/push
```

Para conferir se a lista de pacotes está atualizada, rode `pkg-diff`. Ele compara o que está instalado com o `packages.yaml` e mostra o que falta, o que sobra (fora da base do CachyOS) e os Flatpaks fora do modo `--user`. Só lê, nunca instala nem remove.

## Roadmap

- [x] Remover do repositório a paleta gerada pelo Noctalia (`dot_config/umbriel/noctalia.toml`)
- [x] Versionar a configuração do Noctalia, com link simbólico para o `settings.toml`
- [x] Criar o `packages.yaml` a partir dos pacotes instalados hoje
- [x] Scripts `run_onchange_` para pacotes (pacman + paru + flatpak) e `mise install`
- [x] Versionar kitty e zsh
- [x] Configurar o mise (config global das stacks e ativação no zsh)
- [ ] Migrar os Flatpaks atuais (Bitwarden, ZapZap, DBeaver…) para as versões nativas
- [x] Comando `pkg-diff`
