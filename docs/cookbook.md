# Cookbook

How to change a clone of this repository with `vendor/bin/scaffold`. To create an application from nothing, use the
commands of the [README](../README.md#create-your-own). Every command here ran as written, with PHP 8.5; on PHP 8.6, add
`--ignore-platform-req=php` to every Composer command.

## Branches of `yii2-extensions/app-basic`

Each branch of the old repository is a runtime layer of `yii2-framework/starter-runtime`:

| Old branch            | Runtime layer        |
| --------------------- | -------------------- |
| `apache`              | `apache`             |
| `nginx`               | `nginx`              |
| `franken-php-classic` | `franken-php`        |
| `franken-php`         | `franken-php-worker` |
| `road-runner`         | `road-runner`        |

## Change the web server

After the steps of [Run this application](../README.md#run-this-application), replace `nginx` with another layer:

```bash
docker compose down
vendor/bin/scaffold add yii2-framework/starter-runtime --layer=apache --yes
composer update --lock
vendor/bin/scaffold prune --force
docker compose up --detach --wait
```

- `docker compose down` goes first: the `web` container of `nginx` is not part of the other layers and would keep
  port 8080.
- `add` replaces the layer of the group `runtime` and keeps the others, such as `vscode`.
- `apache` and `franken-php` need `composer update --lock`. `franken-php-worker` and `road-runner` require packages, so
  they need `composer update`, and `road-runner` a PHP with the `sockets` extension.
- `prune --force` deletes the files only the old layer shipped, here `docker/nginx/default.conf`.

## Add other layers

The same command adds a layer of another group or package. Start the containers again afterwards with
`docker compose up --detach --wait`.

| To get                        | Layer                                        | Then run                                       |
| ----------------------------- | -------------------------------------------- | ---------------------------------------------- |
| Inertia pages in React or Vue | `inertia-react` or `inertia-vue` (see below) | `composer update`, then `prune --force`        |
| A PHP extension in the image  | `memcached`, `mongodb`, `soap` or `yaml`     | `composer update --lock`                       |
| Xdebug on every request       | `xdebug-request`                             | `composer update --lock`                       |
| PhpStorm instead of VS Code   | `phpstorm`                                   | `composer update --lock`, then `prune --force` |

The frontend layers belong to `yii2-framework/starter-frontend` and replace `bootstrap`:

```bash
vendor/bin/scaffold add yii2-framework/starter-frontend --layer=inertia-react --yes
composer update
vendor/bin/scaffold prune --force
```

The others belong to `yii2-framework/starter-runtime`:

```bash
vendor/bin/scaffold add yii2-framework/starter-runtime --layer=yaml --yes
composer update --lock
```

- An extension is built into the image at the next `docker compose up`; several extension layers can be added.
- With `xdebug-request` and no IDE listening, Xdebug waits 200 ms at every request.
- `phpstorm` writes `.idea/php.xml` with the server `app` mapped to `/app`. `prune` keeps `.vscode/extensions.json` when
  an earlier `add` rewrote it; delete it by hand.

The guides of [Starter Frontend](https://yii2-framework.github.io/docs/development-tools/starter-frontend/) and
[Starter Runtime](https://yii2-framework.github.io/docs/development-tools/starter-runtime/) describe each layer.

## What the old branches had that the layers do not

- HTTPS on port 8443 with a local certificate committed in each branch. The layers serve plain HTTP on port 8080 of
  `127.0.0.1` only.
- In `nginx` and `franken-php-classic`, Supervisor with a queue worker for `yiisoft/yii2-queue`, off by default.
- The Codeception suites, PHPStan and ECS, and the workflows that ran them.
