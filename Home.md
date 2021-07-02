# 01.ローカル環境の準備

ローカル開発環境は Mac であることを前提に説明

## Mac の設定

### Homebrew をインストールする

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"

brew tap "homebrew/bundle"
brew tap "homebrew/cask"
brew tap "homebrew/core"
brew tap "sanemat/font"
brew tap "homebrew/cask-fonts"
brew tap "heroku/brew"
```

### PHP をインストールする

```bash
brew install "php"

php -v # インストールを確認

brew install "php-cs-fixer"
brew install "phpmd"
brew install "phpstan"
brew install "phpunit"
brew install "composer"

pecl install xdebug
```

### Docker のインストール

```bash
brew install "docker"
```

### PhpStorm のインストール

有料のツールですが、使用期間1ヶ月あります。

```bash
brew install "phpstorm"
```
