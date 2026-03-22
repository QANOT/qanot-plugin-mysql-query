# qanot-plugin-mysql-query

MySQL query plugin for Qanot AI — SELECT-only, 500-row limit

## Install

```bash
qanot plugin install mysql_query
# or
qanot plugin install https://github.com/QANOT/qanot-plugin-mysql-query.git
```

## Configure

Add to your `config.json`:

```json
{
  "plugins": [
    {"name": "mysql_query", "enabled": true, "config": {}}
  ]
}
```

Then restart the bot.

## Part of [Qanot AI](https://github.com/QANOT/qanot)

Licensed under MIT.
