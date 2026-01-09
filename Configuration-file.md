# Pair framework: .env configuration file

The configuration file is named `.env` and contains customizable parameters required by Pair. In case of subsequent changes after the installation, you can edit it manually.

```ini
# Product
APP_NAME=Your application name
APP_VERSION=1.0.0
APP_ENV=development
APP_DEBUG=false
UTC_DATE=false

# Database
DB_HOST=your_host
DB_NAME=your_name
DB_USER=your_user
DB_PASS=your_pass
DB_UTF8=true

PAIR_AUDIT_ALL=false
PAIR_SINGLE_SESSION=true
PAIR_AUTH_BY_EMAIL=true
PAIR_LOGGER_EMAIL_RECIPIENTS=
PAIR_LOGGER_EMAIL_THRESHOLD=
PAIR_LOGGER_TELEGRAM_CHAT_IDS=
PAIR_LOGGER_TELEGRAM_THRESHOLD=

# Crypt keys
OPTIONS_CRYPT_KEY=
AES_CRYPT_KEY=

# Sentry
SENTRY_DSN=

# Insight Hub
INSIGHT_HUB_API_KEY=
INSIGHT_HUB_PERFORMANCE=false

# MySqlDump
MYSQLDUMP_PATH=
```

By creating different versions of the `.env` file you can install your web project on different web servers for different purposes. This is useful, for example, to run a development version, a staging version, and a production version.

## Optional parameters

#### DB_UTF8

The definition of this constant may be necessary if there are restrictions in the [MySQL](https://www.mysql.com/) configuration panel that do not allow all [UTF-8](https://en.wikipedia.org/wiki/UTF-8) variables to be set as required. This forces all the `character_set_*` and `collation_*` configuration parameters of MySQL to the latest standards that support the extensive charset introduced by smartphones and tablets virtual keyboards. This also solves the problem of storing [emoji](https://en.wikipedia.org/wiki/Emoji) chars in database fields.

```ini
DB_UTF8=true
```

This value is added by the installer automatically in case the database does not have the correct configuration to accommodate Pair.

#### UTC_DATE

The definition of the value `UTC_DATE` can be omitted from the configuration. By default, the Pair framework converts dates to [UTC](https://en.wikipedia.org/wiki/Coordinated_Universal_Time) TimeZone and stores them through the ActiveRecord child classes in accordance with the UTC TimeZone. Pair uses the PHP DateTime class to handle all dates and automatically executes their conversion when they are displayed to the user based on their TimeZone.

```ini
UTC_DATE=false
```

Change this line if your application should store date according to your Time Zone instead of UTC. This may be easier in the case of applications used only by users who live in the same Time Zone.

#### Default timezone

If you are using Pair without forcing the UTC timezone (`UTC_DATE`=false or undefined) and the default timezone was not specified in the php.ini you will get a configuration error. You can avoid the error by adding the following optional code line to the index.php file:

```PHP
date_default_timezone_set('Europe/Rome');
```

You can customize the default timezone for your project by picking an entry from [this list](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones).