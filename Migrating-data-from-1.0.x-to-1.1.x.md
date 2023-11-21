# Introduction
Due to a change inside the plugin's data structure, all menus and sectors from the 1.0.x release have to be migrated to the 1.1.x release. Doing this is fairly simple.

## Requirements
You need Alliance Auth 3.8 or newer and an existing installation of aa-simplewiki prior to version 1.1.0. If you are preforming a fresh install of aa-simplewiki, this guide is not important, as it is only relevant for systems who need to migrate data. This guide assumes you already updated aa-simplewiki to the 1.1.x version with pip.

## Docker Guide
1. Access the alliance auth docker container with `docker compose exec allianceauth bash`
2. Run `auth migrate`
3. Run `auth simplewiki_migrate_v1_1`
4. Done. 

## Standalone Guide
1. Go into your alliance auth installation folder
2. Navigate into the "myauth" folder
3. Run `python manage.py migrate`
4. Run `python manage.py simplewiki_migrate_v1_1`
5. Done

## Additional information
* The simplewiki migration command does not delete you existing data, it will be deleted with a future release. 