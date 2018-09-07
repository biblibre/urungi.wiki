## Code

Verify syntax

```./node_modules/.bin/eslint .```

## Debug

```DEBUG=urungi:* npm start```

## Architecture

### Routes 

* FRONT : public/js/webapp
* BACK  : server/custom/<modules>/routes.js

## Localization

See language/README.md

## Drop database

`
> use widestage_development
switched to db widestage_development
> db.dropDatabase()
{ "dropped" : "widestage_development", "ok" : 1 }
`
