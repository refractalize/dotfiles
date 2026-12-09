# Migrating the yadm dotfiles repo to chezmoi

Status: **planned, not started** (written 2026-12-09). Based on what was in this repo on
2026-12-09: 329 tracked files, yadm 3.5.0, and the class settings on the Linux workstation
(`host`, `niri`).

**Why move:** with yadm, an alternate is a symlink to `NAME##class.x`, and some programs
follow the link and end up with the `##` filename. `yadm.alt-copy` avoids that, but then edits
to the copy aren't tracked and the next `yadm alt` overwrites them without warning. chezmoi writes
real files, and asks before overwriting a file you've changed locally.

See §6 for the order to move each machine in. The chezmoi file names and template code here
were written from memory and haven't been run yet; check them in the dry run (§4 step 4).

## 0. What's in the repo now, and where each part goes

| yadm feature | What you have | chezmoi equivalent |
|---|---|---|
| Plain tracked files | ~290 files | `chezmoi add` (adds `dot_`/`executable_` names automatically) |
| `##os.*` alternates | ghostty, kitty, `.gitconfig.local` | `.tmpl` file that switches on `.chezmoi.os` |
| `##class.*` alternates, 2 variants | enclo `Containerfile.dev`, `mise.toml`, `secrets.toml`; mise `config.toml`; nvim `lazy-lock.json` | `.tmpl` file that switches on `.classes` |
| `##class.*` alternates, 1 variant | enclo `forbes.toml` ×3, `default.toml` ×3, `mise/conf.d/niri.toml`, `gpg-agent.conf` | plain file + a rule in `.chezmoiignore` |
| `local.class` (multi-valued) | `host`, `niri` (others in use: `container`, `macbook`) | `classes` list in each machine's `chezmoi.toml` |
| Tracked symlinks | 10 theme/systemd links (+1 stray, see §5) | `symlink_` files |
| Executables | 26 in `bin/`, 8 in `.local/bin/` | `executable_` prefix |
| `.gnupg` permissions (`auto-perms`) | `.gnupg/gpg-agent.conf` | `private_dot_gnupg/` |
| Submodules | `src/nvim-plugins/{runtest,oil-git-status}.nvim` | `.chezmoiexternal.toml` with `type = "git-repo"` |
| `bootstrap` | enables `codex-app-server` in systemd containers | `run_once_after_` script |
| Repo-only files | `README.md`, `.gitignore` (`/.theme`), `.gitmodules` | keep in the source folder but don't deploy (`.chezmoiignore`), or drop |

The main difference from yadm: all variants of a file are combined into **one target in the
source folder, which decides at `chezmoi apply` time what to write**, and what ends up in your
home folder is a real file.

## 1. Before you start

1. **Commit or stash the work in progress in yadm.** On 2026-12-09, 9 files were modified on
   the workstation and `niri.toml##class.niri` was staged but not committed:
   ```bash
   yadm status --short
   ```
2. Install chezmoi (`sudo dnf install chezmoi`, or `mise use -g chezmoi`).

## 2. Machine data: replacing `local.class`

chezmoi has no built-in "class". `classes` is a list we define in
`~/.local/share/chezmoi/.chezmoi.toml.tmpl`. Most classes are detected; anything that can't be
is asked once per machine:

```
{{- $classes := list -}}

{{- /* detected */ -}}
{{- if lookPath "niri" }}{{ $classes = append $classes "niri" }}{{ end -}}
{{- if stat "/proc/driver/nvidia" }}{{ $classes = append $classes "nvidia" }}{{ end -}}
{{- if or (stat "/run/.containerenv") (stat "/.dockerenv") (env "container") -}}
{{-   $classes = append $classes "container" -}}
{{- else -}}
{{-   $classes = append $classes "host" -}}
{{- end -}}
{{- if eq .chezmoi.os "darwin" }}{{ $classes = append $classes "macbook" }}{{ end -}}

{{- /* anything that can't be detected, asked once per machine */ -}}
{{- $extra := promptStringOnce . "extraClasses" "Extra classes, comma-separated (blank for none)" -}}
{{- range splitList "," $extra }}{{ if trim . }}{{ $classes = append $classes (trim .) }}{{ end }}{{ end -}}

[data]
extraClasses = {{ $extra | quote }}
classes = {{ $classes | uniq | toJson }}
```

- Expected result: the Linux workstation gets `host,niri` (as with yadm now), the macbook
  `host,macbook`, and enclo containers `container`. Check each with `chezmoi data | jq .classes`.
- **This file runs only on `chezmoi init`, so the classes are worked out once and saved.** After
  adding hardware or installing niri, run `chezmoi init` again to update them (earlier answers
  are kept). For one-off checks, use `lookPath`/`stat` directly in a template; those run on every
  `apply`.
- In containers there's no terminal to prompt on, so pass the answer on the command line:
  `chezmoi init --apply --promptString extraClasses= <repo-url>`.
- In templates, `{{ if has "host" .classes }}` replaces yadm's `##class.host`, and conditions
  can combine (`and (has "niri" .classes) (has "nvidia" .classes)`).
  `.chezmoi.os` is lowercase (`linux` / `darwin`) and replaces `##os.Linux` / `##os.Darwin`.

## 3. The source folder

Files and folders whose names start with `.` are not deployed by chezmoi (except
`.chezmoi*` files). So `.variants/` holds each variant's full contents exactly as they are now,
and each target is a short template that picks one. Because `.variants/` files are only
`include`d, not parsed, any `{{` in a config file is left alone.

```
~/.local/share/chezmoi/
├── .chezmoi.toml.tmpl
├── .chezmoiignore
├── .chezmoiexternal.toml
├── README.md                                  # kept, not deployed (in .chezmoiignore)
├── run_once_after_10-enable-codex.sh          # was .config/yadm/bootstrap
├── .variants/
│   ├── gitconfig.local.linux / .darwin
│   ├── ghostty.config.linux / .darwin
│   ├── kitty.conf.linux / .darwin
│   ├── enclo/Containerfile.dev.host / .macbook
│   ├── enclo/mise.toml.host / .macbook
│   ├── enclo/secrets.toml.host / .macbook
│   ├── mise.config.toml.host / .container
│   └── lazy-lock.json.host / .container       # or see §5 for a better option
├── dot_gitconfig
├── dot_gitconfig.local.tmpl
├── dot_ignore
├── dot_zshrc, dot_tmux.conf, dot_rgrc, dot_stylua.toml, dot_zsh/, dot_vsnip/
├── bin/executable_*
├── dot_local/bin/executable_*
├── private_dot_gnupg/gpg-agent.conf
└── dot_config/
    ├── ghostty/config.tmpl
    ├── kitty/kitty.conf.tmpl
    ├── mise/config.toml.tmpl
    ├── mise/conf.d/empty_niri.toml            # empty_ because the file is 0 bytes
    ├── nvim/lazy-lock.json.tmpl
    ├── enclo/
    │   ├── Containerfile.dev.tmpl
    │   ├── mise.toml.tmpl
    │   ├── secrets.toml.tmpl
    │   ├── forbes.toml
    │   ├── connections/{forbes,default}.toml
    │   ├── hosts/{forbes,default}.toml
    │   └── containers/default.toml
    ├── systemd/user/
    │   ├── default.target.wants/symlink_syncthing.service
    │   ├── graphical-session.target.wants/symlink_vicinae.service
    │   └── niri.service.wants/symlink_mate-polkit.service
    ├── timnvim/themes/symlink_{current,dark,default,light}.vim
    └── … (everything else from .config, added by chezmoi add)
```

### 3a. OS alternates → templates

`dot_config/kitty/kitty.conf.tmpl` (the ghostty and `.gitconfig.local` templates follow the same pattern):

```
{{- include (printf ".variants/kitty.conf.%s" .chezmoi.os) -}}
```

| yadm | chezmoi variant file |
|---|---|
| `.config/kitty/kitty.conf##os.Linux` / `##os.Darwin` | `.variants/kitty.conf.linux` / `.darwin` |
| `.config/ghostty/config##os.Linux` / `##os.Darwin` | `.variants/ghostty.config.linux` / `.darwin` |
| `.gitconfig.local##os.Linux` / `##os.Darwin` | `.variants/gitconfig.local.linux` / `.darwin` |

`.gitconfig.local` is only 2 lines per OS, so it could be a single inline template instead:

```
{{- if eq .chezmoi.os "darwin" }}
…darwin lines…
{{- else }}
…linux lines…
{{- end }}
```

### 3b. Class alternates with two variants → templates

`dot_config/enclo/Containerfile.dev.tmpl` (`enclo/mise.toml.tmpl` and `enclo/secrets.toml.tmpl` are identical except for the file name):

```
{{- if has "host" .classes -}}
{{-   include ".variants/enclo/Containerfile.dev.host" -}}
{{- else if has "macbook" .classes -}}
{{-   include ".variants/enclo/Containerfile.dev.macbook" -}}
{{- end -}}
```

`dot_config/mise/config.toml.tmpl` and `dot_config/nvim/lazy-lock.json.tmpl` work the same way
with `host` / `container`.

If no class matches, the template renders empty, and chezmoi then doesn't create the file.
That's the same as yadm not creating a link.

### 3c. Class alternates with one variant → plain file + `.chezmoiignore`

These become ordinary files, so `chezmoi re-add` still works on them.
`.chezmoiignore` is itself a template and lists **target** paths:

```
README.md
.gitignore
.gitmodules
.config/yadm/

{{- if not (has "host" .classes) }}
.config/enclo/forbes.toml
.config/enclo/connections/forbes.toml
.config/enclo/hosts/forbes.toml
.gnupg/gpg-agent.conf
{{- end }}

{{- if not (has "macbook" .classes) }}
.config/enclo/connections/default.toml
.config/enclo/hosts/default.toml
.config/enclo/containers/default.toml
{{- end }}

{{- if not (has "niri" .classes) }}
.config/mise/conf.d/niri.toml
{{- end }}
```

| yadm | chezmoi |
|---|---|
| `.config/enclo/forbes.toml##class.host` | `dot_config/enclo/forbes.toml` + ignore unless host |
| `.config/enclo/connections/forbes.toml##class.host` | `dot_config/enclo/connections/forbes.toml` + ignore unless host |
| `.config/enclo/hosts/forbes.toml##class.host` | `dot_config/enclo/hosts/forbes.toml` + ignore unless host |
| `.config/enclo/connections/default.toml##class.macbook` | `dot_config/enclo/connections/default.toml` + ignore unless macbook |
| `.config/enclo/hosts/default.toml##class.macbook` | `dot_config/enclo/hosts/default.toml` + ignore unless macbook |
| `.config/enclo/containers/default.toml##class.macbook` | `dot_config/enclo/containers/default.toml` + ignore unless macbook |
| `.config/mise/conf.d/niri.toml##class.niri` | `dot_config/mise/conf.d/empty_niri.toml` + ignore unless niri |
| `.gnupg/gpg-agent.conf##class.host` | `private_dot_gnupg/gpg-agent.conf` + ignore unless host |

### 3d. Submodules → externals

`.chezmoiexternal.toml`:

```toml
["src/nvim-plugins/runtest.nvim"]
type = "git-repo"
url = "https://github.com/refractalize/runtest.nvim.git"
refreshPeriod = "168h"

["src/nvim-plugins/oil-git-status.nvim"]
type = "git-repo"
url = "https://github.com/refractalize/oil-git-status.nvim.git"
refreshPeriod = "168h"
```

chezmoi clones each one, and every `refreshPeriod` it runs `git pull` in it. They stay ordinary git
checkouts, so you can still commit and push inside them. Unlike submodules, a specific
commit is no longer pinned.

### 3e. Bootstrap → run script

Copy `.config/yadm/bootstrap` unchanged to `run_once_after_10-enable-codex.sh`. It already exits
on anything that isn't a systemd container. chezmoi runs it once after `apply`, and runs it again
whenever its contents change.

## 4. Steps

Build and test everything in temporary folders before anything touches `~`.

```bash
# 1. Start an empty source folder
chezmoi init                     # creates ~/.local/share/chezmoi (a git repo)

# 2. Bulk-add the plain files: every tracked file except alternates, submodules,
#    yadm-only files, and the stray lazy-lock symlink
cd ~
yadm ls-files \
  | grep -v '##' \
  | grep -vE '^(src/nvim-plugins/|\.config/yadm/|\.gitmodules$|\.gitignore$|README\.md$|\.config/nvim/lazy-lock\.json$)' \
  | xargs chezmoi add
#    chezmoi add handles dot_, executable_, symlink_ and private_ automatically.

# 3. Copy each alternate's contents into .variants/ or into plain files (tables in §3),
#    then write the .tmpl, .chezmoiignore, .chezmoiexternal.toml and run_ files by hand.
cp README.md ~/.local/share/chezmoi/

# 4. Check: render into a throwaway home folder and compare with the real one
chezmoi apply --destination /tmp/chezmoi-test --verbose
diff -r --no-dereference ~/.config/enclo /tmp/chezmoi-test/.config/enclo   # etc.
chezmoi diff                      # what apply would change in the real ~

# 5. Switch over: remove yadm's alt symlinks so chezmoi writes real files in their place
yadm ls-files | grep '##' | sed 's/##.*//' | sort -u | while read -r t; do [ -L "$t" ] && rm "$t"; done
chezmoi apply

# 6. Retire yadm (keep its history around rather than deleting it)
mv ~/.local/share/yadm ~/.local/share/yadm.retired
```

Steps 5–6 are the per-machine switchover. §6 covers when to run them on each machine.

The chezmoi repo starts with a fresh history. The old yadm repo keeps the old one. (You could
carry the history over with `git filter-repo` path renames, but it's rarely worth the effort.)

## 5. Things to watch out for

- **`.config/nvim/lazy-lock.json` is tracked twice.** The yadm repo contains the generated
  symlink (`lazy-lock.json -> lazy-lock.json##class.host`) as well as its two alternates. That
  symlink was committed by mistake; leave it out (the step-2 filter does).
- **lazy-lock.json is rewritten by lazy.nvim, so as a template it will often differ from
  the repo.** `chezmoi re-add` doesn't work on templates, so each Lazy update would need a
  `chezmoi merge`. Better: set lazy's `lockfile` option to a per-class path
  (`lazy-lock.host.json` / `lazy-lock.container.json`, using the host/container detection your
  `lua/plugins/host/` setup already does). Then both lock files are plain tracked files, need no
  template, and `re-add` works.
- **Day-to-day editing of templated files.** For the 8 two-variant files, edit
  `.variants/…` (or the deployed file, then `chezmoi merge <file>`), and `chezmoi apply`.
  Plain files can be edited where they are and pulled back with `chezmoi re-add`. Either way,
  `chezmoi apply` asks before overwriting a file you changed in your home folder, instead of
  silently replacing it like yadm's alt-copy.
- **`mate-polkit.service` symlink uses an absolute `/home/tim/...` path.** Make it
  `symlink_mate-polkit.service.tmpl` containing
  `{{ .chezmoi.homeDir }}/.config/systemd/user/mate-polkit.service`, or make it relative (`../mate-polkit.service`).
- **`.ignore` stays, `.gitignore` goes.** `~/.ignore` (the rg/fd allow-list) is still useful.
  `~/.gitignore` (`/.theme`) only made sense with the repo rooted at `~`.
- **No more `yadm` / `git` straight on `~`.** Use `chezmoi git …`, or `chezmoi cd`, then plain git.
- **enclo edits its own profile files.** enclo has code for profiles that are yadm symlinks:
  `connection_runtime.rs` keeps the name the symlink was selected by, and `host rename` skips
  symlinked profiles (`local_container/rename.rs`). Under chezmoi the profiles are real files, so
  `enclo host rename` will edit them in place. Afterwards, run `chezmoi re-add ~/.config/enclo` to
  record the change (the `forbes.toml`/`default.toml` profiles are plain files, so `re-add` works).
  For `Containerfile.dev`, `mise.toml` and `secrets.toml`, which are templates, edit `.variants/`
  instead.

## 6. Rolling out across machines

Machines on this config today:

| Machine | Classes now (yadm) | Classes under chezmoi | How it gets the dotfiles |
|---|---|---|---|
| Linux workstation | `host`, `niri` | `host`, `niri` (detected) | `yadm clone` (by hand) |
| macbook | `macbook` | `host`, `macbook` (detected) | `yadm clone` (by hand) |
| enclo containers | `container` | `container` (detected) | yadm installed in `Containerfile.dev` (both variants); **where the clone and `local.class` are set is still to be found** |

Two systems shouldn't be in use at once for long, since every change would have to be made twice.
So the plan is: **prepare the new repo alongside, switch each machine quickly, and freeze yadm
once the first machine has moved.**

**Phase 0: prepare (no machine affected)**
1. Commit or stash the yadm changes in progress, and push. Decide what to do with the `oak` branch.
2. Build the chezmoi source folder (§3, §4 steps 1–3) and push it to a **new** repo (e.g.
   `refractalize/dotfiles-chezmoi`, or a `chezmoi` branch in `refractalize/dotfiles`). Leave yadm's
   `main` alone; it's what the other machines still pull from.
3. Dry-run it for every class set, without touching `~`:
   ```bash
   for c in host,niri host,macbook container; do
     chezmoi apply --destination /tmp/cz-$c --source ~/.local/share/chezmoi \
       --override-data "{\"classes\": $(jq -nc --arg c $c '$c|split(",")')}"
   done
   ```
   Then compare each `/tmp/cz-*` with what yadm produces on that machine, e.g. on the workstation:
   ```bash
   diff -r --no-dereference ~/.config/enclo /tmp/cz-host,niri/.config/enclo
   ```

**Phase 1: Linux workstation (first; it has the most alternates)**
1. Freeze yadm: from now on, all edits go in the chezmoi repo. If something must change on a
   machine not yet moved, make the change in both repos.
2. Run §4 steps 5–6. Check niri, kitty, ghostty, git (`git config --show-origin user.email`),
   gpg-agent, enclo (`enclo` connections and hosts list), mise, nvim.
3. Use it for a few days before moving the others.

**Phase 2: enclo containers**
1. Find where containers run `yadm clone` and set `local.class=container` (enclo's
   `container.init` hook or the image setup), and replace that with
   `chezmoi init --apply --promptString extraClasses= <repo-url>`.
2. In both `Containerfile.dev` variants, swap the yadm install for chezmoi.
3. Rebuild one container, check `chezmoi data | jq .classes` = `["container"]`, and check that the
   bootstrap run script enabled `codex-app-server`. Then rebuild the rest.

**Phase 3: macbook**
1. `brew install chezmoi`, then §4 steps 5–6 (`chezmoi init --apply <repo-url>` instead of building).
2. Check `.classes` = `["host","macbook"]`, plus kitty, ghostty, `.gitconfig.local`, enclo.

**Phase 4: clean up**
1. Archive the yadm repo on GitHub (or add a README pointing to the new one).
2. Delete `~/.local/share/yadm.retired` on each machine once you're happy with chezmoi.
3. Delete this file. Its contents live on in the chezmoi repo's README.

**Rolling back a machine:** `mv ~/.local/share/yadm.retired ~/.local/share/yadm`, remove the
files chezmoi wrote that came from alternates, then `yadm alt`. Leave `~/.local/share/chezmoi`
in place; it does nothing until you run `chezmoi apply`.

## 7. Editing day to day (Neovim)

- [alker0/chezmoi.vim](https://github.com/alker0/chezmoi.vim): correct file types and highlighting for
  source files (`dot_zshrc`, `*.tmpl`).
- [xvzc/chezmoi.nvim](https://github.com/xvzc/chezmoi.nvim): a picker of managed files that opens
  their source, and applies when you save (`edit = { watch = true }`). Its picker uses
  Telescope; with fzf-lua, write a picker over `chezmoi managed` instead.
- Saving files in `.variants/` doesn't trigger that apply. This autocmd applies whenever any file
  in the source folder is saved:
  ```lua
  vim.api.nvim_create_autocmd("BufWritePost", {
    pattern = vim.fn.expand("~/.local/share/chezmoi") .. "/*",
    callback = function()
      vim.system({ "chezmoi", "apply", "--force" }, {}, function(r)
        if r.code ~= 0 then
          vim.schedule(function() vim.notify(r.stderr, vim.log.levels.ERROR) end)
        end
      end)
    end,
  })
  ```
  `--force` skips the "you changed this file locally" prompt for every file. Drop it if you'd
  rather be stopped.
