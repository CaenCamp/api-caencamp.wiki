Cela faisait longtemps, mais j'ai recommencé récemment à coder un projet en Php (avec Symfony / API Platform). Du coup, il a fallu que je configure un peu mon Vim (NeoVim en vrai)

## Pré-requis

Un environnement Php à jour avec un `Composer` en global, ainsi qu'un `Node` !

De même, un vim déjà configuré pour utiliser [coc.vim](https://github.com/neoclide/coc.nvim) et [ALE](https://github.com/dense-analysis/ale#installation).

## php language server / code completion sous vim

Pour cela, il faut tout d'abord installer [Intelephense](https://intelephense.com/).

```bash
npm i intelephense -g
```

Ensuite installer [coc-phpls](https://github.com/marlonfan/coc-phpls): 

```vim
:CocInstall coc-phpls
```

Et enfin le configurer

```json
// coc-settings.json
{
  "intelephense.licenceKey": "sivoueenavezune",
  "phpls.path": "~/.nvm/versions/node/v14.15.0/bin/intelephense"
}
```

## Linter

Tout d'abord, on doit installer les deux packages php en global 

1. [PHP_CodeSniffer](https://github.com/squizlabs/PHP_CodeSniffer)

```bash
composer global require "squizlabs/php_codesniffer=*"
```

1. [PHP-CS-Fixer](https://github.com/FriendsOfPHP/PHP-CS-Fixer)

```bash
composer global require friendsofphp/php-cs-fixer
```

Ensuite, il faut configurer `ALE`. Ici, une copie de ma configuration complète :

```vimrc
" --------------
"  -- ALE linter
"  -------------
let g:ale_linters = {
\   'javascript': ['eslint'],
\   'typescript': ['tsserver', 'tslint'],
\   'svelte': ['eslint'],
\   'yaml': ['eslint'],
\   'php': ['phpcs'],
\   'c': ['gcc'],
\   'c++': ['g++'],
\}

let g:ale_fixers = {
 \ 'javascript': ['eslint'],
 \ 'scss': ['prettier'],
 \ 'html': ['prettier'],
 \ 'svelte': ['prettier'],
 \ 'md': ['prettier'],
 \ 'json': ['prettier'],
 \ 'yaml': ['prettier'],
 \ 'php': ['php_cs_fixer'],
 \ }
let g:ale_sign_error = '❌'
let g:ale_sign_warning = '⚠️'
let g:ale_lint_on_enter = 1
let g:ale_fix_on_save = 1
let g:ale_javascript_eslint_use_local_config = 1
let g:ale_php_phpcs_executable='~/.composer/vendor/bin/phpcs'
let g:ale_php_php_cs_fixer_executable='~/.composer/vendor/bin/php-cs-fixer'
```
