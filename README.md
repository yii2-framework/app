<!-- markdownlint-disable MD041 -->
<p align="center">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://www.yiiframework.com/image/design/logo/yii3_full_for_dark.svg">
        <source media="(prefers-color-scheme: light)" srcset="https://www.yiiframework.com/image/design/logo/yii3_full_for_light.svg">
        <img src="https://www.yiiframework.com/image/design/logo/yii3_full_for_light.svg" alt="Yii Framework" width="80%">
    </picture>
    <h1 align="center">Application</h1>
    <br>
</p>
<!-- markdownlint-enable MD041 -->

<p align="center">
    <a href="https://github.com/yii2-framework/app/actions/workflows/build.yml" target="_blank">
        <img src="https://img.shields.io/github/actions/workflow/status/yii2-framework/app/build.yml?style=for-the-badge&label=Build&logo=github" alt="Build">
    </a>
    <a href="https://github.com/yii2-framework/app/actions/workflows/quality.yml" target="_blank">
        <img src="https://img.shields.io/github/actions/workflow/status/yii2-framework/app/quality.yml?style=for-the-badge&label=Quality&logo=github" alt="Quality">
    </a>
</p>

<p align="center">
    <strong>The Yii 22.0 application that <code>yii-installer</code> creates</strong><br>
    <em>Assembled by Composer from the starter and its <code>bootstrap</code>, <code>nginx</code>, <code>vscode</code> and <code>skills</code> layers</em>
</p>

## Quick start

### Run this application

It needs PHP 8.3 or higher with Composer, npm and Docker. On PHP 8.6, add `--ignore-platform-req=php` to every Composer
command.

```bash
git clone https://github.com/yii2-framework/app.git
cd app
composer install
php yii migrate --interactive=0
docker compose up --detach --wait
```

The application answers at <http://127.0.0.1:8080>. The repository holds no application code: `composer install` copies
the files of the starter and its layers into the clone, and `.gitignore` keeps them out of Git.

### Create your own

Install [`yii-installer`](https://github.com/yii2-framework/installer), then run the command of the web server you want.
The script installs the Linux x86-64 binary; on another system, download `yii-installer.phar` from the
[latest release](https://github.com/yii2-framework/installer/releases/latest) and run it with PHP 8.3 or higher.

```bash
curl -fsSL https://raw.githubusercontent.com/yii2-framework/installer/main/install.sh | sh
```

#### nginx

```bash
yii-installer new my-app -n \
    --layer=yii2-framework/starter-frontend:bootstrap \
    --layer=yii2-framework/starter-runtime:nginx \
    --layer=yii2-framework/starter-runtime:vscode
cd my-app
docker compose up --detach --wait
```

#### Apache

```bash
yii-installer new my-app -n \
    --layer=yii2-framework/starter-frontend:bootstrap \
    --layer=yii2-framework/starter-runtime:apache \
    --layer=yii2-framework/starter-runtime:vscode
cd my-app
docker compose up --detach --wait
```

#### FrankenPHP

```bash
yii-installer new my-app -n \
    --layer=yii2-framework/starter-frontend:bootstrap \
    --layer=yii2-framework/starter-runtime:franken-php \
    --layer=yii2-framework/starter-runtime:vscode
cd my-app
docker compose up --detach --wait
```

#### FrankenPHP worker

```bash
yii-installer new my-app -n \
    --layer=yii2-framework/starter-frontend:bootstrap \
    --layer=yii2-framework/starter-runtime:franken-php-worker \
    --layer=yii2-framework/starter-runtime:vscode
cd my-app
docker compose up --detach --wait
```

#### RoadRunner

The PHP of the binary lacks the `sockets` extension that `yii2-extensions/road-runner` requires; the last option skips
that check.

```bash
yii-installer new my-app -n \
    --layer=yii2-framework/starter-frontend:bootstrap \
    --layer=yii2-framework/starter-runtime:road-runner \
    --layer=yii2-framework/starter-runtime:vscode \
    --ignore-platform-req=ext-sockets
cd my-app
docker compose up --detach --wait
```

## Documentation

- 🍳 [Change an application with scaffold](https://yii2-framework.github.io/docs/change-application/): change the web
  server or the frontend of a clone, and add PHP extensions, Xdebug on every request or PhpStorm.
- 🚀 [Create an application with the installer](https://yii2-framework.github.io/docs/create-application/)
- 🧱 [Starter](https://yii2-framework.github.io/docs/development-tools/starter/),
  [Starter Frontend](https://yii2-framework.github.io/docs/development-tools/starter-frontend/) and
  [Starter Runtime](https://yii2-framework.github.io/docs/development-tools/starter-runtime/): what each layer ships and
  its settings.

## Package information

[![PHP](https://img.shields.io/badge/%3E%3D8.3-777BB4.svg?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/releases/8.3/en.php)
[![Yii 22.0.x](https://img.shields.io/badge/22.0.x-0073AA.svg?style=for-the-badge&logo=yii&logoColor=white)](https://github.com/yiisoft/yii2/tree/22.0)

## Built with AI

[![Built with Claude Code](https://img.shields.io/badge/Built%20with-Claude%20Code-D97757.svg?style=for-the-badge&logo=claude&logoColor=white)](https://claude.com/claude-code)
[![Built with Codex](https://img.shields.io/badge/Built%20with-Codex-10A37F.svg?style=for-the-badge&logo=openaigym&logoColor=white)](https://openai.com/codex)
[![Reviewed by CodeRabbit](https://img.shields.io/badge/Reviewed%20by-CodeRabbit-FF570A.svg?style=for-the-badge&logo=coderabbit&logoColor=white)](https://www.coderabbit.ai)

## Our social networks

[![Follow on X](https://img.shields.io/badge/-Follow%20on%20X-1DA1F2.svg?style=for-the-badge&logo=x&logoColor=white&labelColor=000000)](https://x.com/Terabytesoftw)
[![Follow on Facebook](https://img.shields.io/badge/-Follow%20on%20Facebook-1877F2.svg?style=for-the-badge&logo=facebook&logoColor=white&labelColor=000000)](https://www.facebook.com/wilmer.arambula.9)
[![Join our Subreddit](https://img.shields.io/badge/-Join%20our%20Subreddit-FF4500.svg?style=for-the-badge&logo=reddit&logoColor=white&labelColor=000000)](https://www.reddit.com/r/Yii2/)
[![Join on Telegram](https://img.shields.io/badge/-Join%20on%20Telegram-26A5E4.svg?style=for-the-badge&logo=telegram&logoColor=white&labelColor=000000)](https://t.me/yii_framework_in_english)

## License

[![License](https://img.shields.io/badge/License-BSD--3--Clause-brightgreen.svg?style=for-the-badge&logo=opensourceinitiative&logoColor=white&labelColor=555555)](LICENSE)
