# Web extension signing for Firefox

1. Install web-ext
```
npm install -g web-ext
```
2. Get API_KEY and API_SECRET on [https://addons.mozilla.org](https://addons.mozilla.org)
3. Signing
```
cd /path_of_extension
web-ext --api-key=$WEB_EXT_API_KEY --api-secret=$WEB_EXT_API_SECRET
```

Generates

- **./.web-extension-id** : the add-on id
- **./web-ext-artifacts/[extension_name].xpi** : the installation file for users.


## Chrome
[TODO]

## Auto Update

**update_url** of manifest.json is required.