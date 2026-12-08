# Dotfiles — contexto para o Claude Code

Repositório-fonte do **Chezmoi** (`~/.local/share/chezmoi`), público em github.com/mathcolombo/dotfiles.
Responda sempre em português do Brasil.

## Ambiente
- Notebook com **CachyOS** (Arch, rolling), para estudo, código e trabalho. Pacotes via `pacman` + `paru` (AUR).
- **Base da instalação:** CachyOS instalado sempre com **KDE Plasma**; o **Umbriel** vai por cima. O Plasma continua instalado e precisa seguir funcionando, mas **nenhuma configuração dele é versionada**.
- Uso diário: **Umbriel** (compositor Wayland, AUR `umbriel-git`) + **Noctalia v5** (shell). Os dois mudam rápido: antes de afirmar caminhos, opções ou sintaxe, consulte docs.noctalia.dev.
- Terminal: **kitty + zsh** (oh-my-zsh do sistema + prompt **starship**). Também **fastfetch**.
- A aparência dos apps vem do **Noctalia** (templates nativos, da comunidade e próprios, mais os temas do KDE sincronizados com ele). A maioria dos apps não precisa de configuração versionada.

## Princípios

### 1. Versionar a fonte, nunca o resultado
- **Entram:** `~/.config/noctalia/*.toml`, templates próprios do Noctalia, configuração do Umbriel, kitty.conf, `.zshrc`, fastfetch, wallpapers, overrides de Flatpak.
- **Ficam fora:** arquivos gerados pelo Noctalia (temas de apps e do compositor), `~/.local/state/noctalia/state.toml`, cache de templates da comunidade, tudo do Plasma.

### 2. Noctalia: link simbólico para as mudanças da interface
- A interface grava em `~/.local/state/noctalia/settings.toml`. Esse arquivo é um **link simbólico** para dentro deste repositório (ex.: `noctalia-gui/settings.toml`); o Noctalia grava através do link.

### 3. Pacotes
- Fonte da verdade: `.chezmoidata/packages.yaml`, com as listas `repo`, `aur` e `flatpak`.
- Só o que eu escolhi instalar, nada que a instalação do CachyOS com KDE já traz.
- Scripts `run_onchange_` instalam: `pacman -S --needed` (repo), `paru -S --needed` (AUR) e `flatpak install --user flathub` (Flatpak).
- Comando `pkg-diff` (`dot_local/bin/executable_pkg-diff`, no PATH via `~/.local/bin`): compara `pacman -Qqe` e os Flatpaks com a lista, lida na hora com `chezmoi data`. A base do CachyOS vem do `/var/log/pacman.log`: tudo o que foi instalado antes do primeiro intervalo de mais de 30 min entre comandos do pacman (`PKG_DIFF_GAP_MIN`). Só lê.
- A lista inicial sai do que está instalado hoje: você classifica cada app e eu reviso.

### 4. Nativo primeiro, Flatpak por último
- **Ordem de preferência:** repositório oficial (`pacman`) > AUR > Flatpak (`--user`, Flathub). Flatpak só quando o app não tem versão nativa nem no AUR (pacote mantido, sem ser `-git` órfão).
- Motivo: os templates do Noctalia gravam nos caminhos das versões nativas, e o sandbox atrapalha integrações (temas, native messaging, chaveiro).
- Não deixar de usar a versão nativa por causa de template. Se um app só existe em Flatpak, tudo bem o tema não chegar nele.
- Manter declarados aqui os `flatpak override --user` necessários para os poucos Flatpaks que restarem.

### 5. Apps com tratamento especial
- **VS Code:** usa Settings Sync (settings, keybindings e extensões). O Chezmoi só garante o pacote instalado.
- **Obsidian:** a configuração fica dentro de cada vault, fora do Chezmoi.

### 6. Objetivo final
- Numa instalação nova do CachyOS com KDE, `chezmoi init --apply mathcolombo/dotfiles` instala os pacotes, coloca as configurações no lugar, e o Noctalia regenera os temas sozinho.

## Segurança (o repositório é público)
- Nunca versionar segredos, tokens, chaves ou dados pessoais sensíveis.
- Antes de cada commit, revisar o diff, com atenção ao `settings.toml` do Noctalia (localização, contas etc.). Se aparecer algo sensível: tirar o dado do arquivo, usar template do Chezmoi ou criptografar com `age`.

## Arquivos deste repositório que não vão para a home
- `CLAUDE.md` e `README.md` estão no `.chezmoiignore`. Qualquer outro arquivo de apoio ao repositório (docs, scripts de manutenção) também precisa entrar lá.

## Estado atual e pendências
- Hoje o repo versiona: wallpapers e imagens usadas pelo Noctalia (`Pictures/Wallpapers`, `Pictures/Profiles`, `Pictures/Stickers` dos widgets da tela de bloqueio), Umbriel (`dot_config/umbriel/`, dividido em `src/*.toml`), fastfetch e o `settings.toml` do Noctalia (`noctalia-gui/`).
- A paleta gerada `~/.config/umbriel/noctalia.toml` (incluída pelo `config.toml` via `[include.optional]`) está no `.chezmoiignore`.
- A configuração do Umbriel também é editada direto na home (pela interface ou à mão). Antes de `chezmoi apply`, conferir o `chezmoi diff` e, se a home estiver à frente, usar `chezmoi re-add`.
- `outputs.toml` é reescrito pelo plugin `umbriel-displays` do Noctalia, mas **fica versionado por decisão minha** (guarda a configuração dos monitores). Exceção ao princípio 1: quando divergir, `chezmoi re-add`. Tem permissão 600 na home, por isso na fonte é `private_outputs.toml`.
- **Noctalia:** `~/.local/state/noctalia/settings.toml` é um link simbólico para `noctalia-gui/settings.toml`, declarado em `dot_local/private_state/private_noctalia/symlink_settings.toml.tmpl` (`private_` porque essas pastas são 700 na home). `noctalia-gui/` está no `.chezmoiignore`. Toda a config do Noctalia está nesse arquivo; `~/.config/noctalia/` só tem o `secrets.toml`.
- **Segredos de plugins do Noctalia:** ficam em `~/.config/noctalia/secrets.toml` (600, no `.chezmoiignore`, só local). Hoje: `client_secret` do plugin AniList. O manifesto desse plugin não marca o campo como secreto, então `noctalia config export --credentials omit` não o esconde. Se a interface regravar um segredo no `settings.toml`, mover de volta antes do commit. Numa máquina nova, recriar o `secrets.toml` à mão.
- `.chezmoidata/packages.yaml`: lista só o que eu escolhi. Dependência de outro pacote só entra na lista se houver um bom motivo, ou seja, se eu uso ela por conta própria, independente do pacote que a puxa (ex.: `flatpak`, que é comum usar sem o Flatseal). Sem esse motivo, fica só como dependência e o pacman instala. A base do CachyOS foi definida pelo `/var/log/pacman.log`: tudo o que o instalador colocou até o fim da instalação fica fora da lista. Pacotes de jogos (`cachyos-gaming-*`) não entram: o notebook é só para trabalho e desenvolvimento.
- **Versões das stacks (dotnet, java, node, python etc.) são do mise**, não do pacman. O pacman só instala o `mise`; a config global (`~/.config/mise/config.toml`, em `dot_config/mise/`) está versionada: .NET 10, Java temurin-21, Node 24 e `npm:@angular/cli` 22. Python fica com o do sistema; cada projeto fixa o seu no próprio `mise.toml`. Ativação: `eval "$(mise activate zsh)"` no `.zshrc` e `eval "$(mise activate zsh --shims)"` no `.zprofile` (para IDEs abertas pelo launcher). Os dois arquivos estão versionados (`dot_zshrc`, `dot_zprofile`). O nvm foi substituído pelo mise.
- **zsh:** `.zshrc` próprio, sem `source` do `cachyos-config.zsh` (o pacote `cachyos-zsh-config` continua instalado só porque traz os plugins como dependência). Usa o oh-my-zsh do sistema (`/usr/share/oh-my-zsh`, plugins `git fzf extract`), os plugins zsh dos pacotes (syntax-highlighting, autosuggestions, history-substring-search, pkgfile) e os aliases do CachyOS (`cleanup` virou função). Sem correção automática; histórico de 50.000 linhas salvo inteiro.
- **Prompt:** starship (`dot_config/starship.toml`), com cores ANSI para seguir a paleta que o Noctalia aplica no kitty. O template `starship` do Noctalia **não** é usado: ele reescreve o `starship.toml`, o que brigaria com o chezmoi. O p10k foi abandonado.
- **Gerenciador de arquivos:** no Umbriel é o **luciole** (do Noctalia, no `packages.yaml`); na sessão KDE continua o **Dolphin**, que vem com a base. A separação usa `~/.config/umbriel-mimeapps.list` (versionado), que só vale com `XDG_CURRENT_DESKTOP=umbriel`; no KDE vale o `kde-mimeapps.list` do sistema. O `Mod+E` do Umbriel, o dock e o template `luciole` do Noctalia apontam para o luciole.
- **kitty:** `kitty.conf` define a fonte (JetBrainsMono Nerd Font) e precisa manter `include themes/noctalia.conf`; `themes/noctalia.conf` é gerado e fica fora.
- **fastfetch:** cores em ANSI (seguem o tema). O logo é `~/.config/fastfetch/logo.jpg`, versionado em `dot_config/fastfetch/`; sem o arquivo, aparece o logo do CachyOS. O template `fastfetch` do Noctalia fica desativado: exige JSON sem comentários e reescreveria o arquivo versionado.
- **Scripts:** `run_onchange_before_10-install-packages.sh.tmpl` instala as listas do `packages.yaml` (repo com `pacman --noconfirm`; AUR com `paru` sem `--noconfirm`, para revisar PKGBUILDs; Flatpak `--user`). Roda de novo quando alguma lista muda; nunca remove pacotes. `run_onchange_after_20-mise-install.sh.tmpl` roda `mise install` quando o `config.toml` do mise muda (hash no comentário). Provedores virtuais que o `--noconfirm` escolheria errado vão explícitos na lista (ex.: `virtualbox-host-dkms`).
- Pendente: os Flatpaks instalados hoje (modo system) ainda não foram removidos; as versões nativas de Bitwarden, DBeaver e ZapZap já estão instaladas. Ao formatar, o que está fora do `packages.yaml` (Thunderbird, OnlyOffice, gimp, yt-dlp etc.) não volta, por decisão minha.
- **Fora do chezmoi por decisão minha, refeito à mão numa máquina nova:** `~/.gitconfig` (com `gh auth login`), `~/.config/noctalia/secrets.toml`, `~/Notes` e `~/Pictures/Screenshots`.

## Planos futuros (não implementar sem eu pedir)
- Talvez migrar o PC de jogos para CachyOS, só com KDE (sem Umbriel/Noctalia). Se eu usar o Chezmoi nele, a ideia é um perfil enxuto neste mesmo repo (pacotes de jogos + shell/terminal), separado por `.chezmoi.hostname`. Até lá, não adicionar lógica por máquina, mas evitar decisões que impeçam isso.
- Migração para Fedora: fora de escopo.

## Como trabalhar comigo
- Antes de propor mudanças, veja os arquivos e a saída dos comandos relevantes (`chezmoi managed`, `chezmoi status`, `chezmoi diff`, `ls`, conteúdo das configs). Não presuma a estrutura.
- Explique o que cada comando faz. Sempre `chezmoi diff` antes de `chezmoi apply`, e backup quando algo for sobrescrito.
- Mudanças pequenas e incrementais, com commits no padrão já usado (`feat: ...`). Não faça commit nem push sem eu pedir.
- Quando algo pedir uma decisão minha, apresente as opções com prós e contras, de forma curta, e pergunte antes de seguir.
- Quando uma decisão nova for tomada, atualize este arquivo.
- Ao concluir um item, marque-o no roadmap do `README.md` e remova o "(planejado)" da estrutura.
