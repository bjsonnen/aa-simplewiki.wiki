# Introduction
Due to an update to the plugin's models, you need to add a bit of data. You can do this automatically by running one command.

## Requirements
You need Alliance Auth 3.8 or newer and an existing installation of aa-simplewiki version 1.1.2. If you are preforming a fresh install of aa-simplewiki, this guide is not important, as it is only relevant for systems who need to migrate data. This guide assumes you already updated aa-simplewiki to the 1.1.3 version with pip.

## Docker Guide
1. Access the alliance auth docker container with `docker compose exec allianceauth bash`
2. Run `auth migrate`
3. Run `auth simplewiki_migrate_v1_3`
4. Done. 

## Standalone Guide
1. Go into your alliance auth installation folder
2. Navigate into the "myauth" folder
3. Run `python manage.py migrate`
4. Run `python manage.py simplewiki_migrate_v1_3`
5. Done