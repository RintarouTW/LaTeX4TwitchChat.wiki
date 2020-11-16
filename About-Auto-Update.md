
## Chrome

Chrome only support auto update through Chrome Store. (so.. won't support it.)

[Chrome Auto Update](https://developer.chrome.com/apps/autoupdate)

**manifest.json**

```
{
  "name": "My extension",
  ...
  "update_url": "http://myhost.com/mytestextension/updates.xml",
  ...
}
```

**update.xml** example

```
<?xml version='1.0' encoding='UTF-8'?>
<gupdate xmlns='http://www.google.com/update2/response' protocol='2.0'>
  <app appid='aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa'>
    <updatecheck codebase='http://myhost.com/mytestextension/mte_v2.crx' version='2.0' />
  </app>
</gupdate>
```

## Firefox

Firefox version support auto update now.

[Firefox Auto Update](https://extensionworkshop.com/documentation/manage/updating-your-extension/)

### On AMO

**manifest.json**
```
{
  "addons": {
    "{abcd1234-1abc-1234-12ab-abcdef123456}": {
      "updates": [
        {
          "version": "0.1",
          "update_link": "https://example.com/addon-0.1.xpi"
        },
        {
          "version": "0.2",
          "update_link": "http://example.com/addon-0.2.xpi",
          "update_hash": "sha256:fe93c2156f05f20621df1723b0f39c8ab28cdbeec342efa95535d3abff932096"
        },
        {
          "version": "0.3",
          "update_link": "https://example.com/addon-0.3.xpi",
          "browser_specific_settings": {
            "gecko": { "strict_min_version": "44" }
          }
        }
      ]
    }
  }
}
```

### Self Host

**manifest.json**

```
"browser_specific_settings": {
  "gecko": {
    "update_url": "https://example.com/updates.json"
  }
}
```

**update.json**

```
{
  "addons": {
    "{abcd1234-1abc-1234-12ab-abcdef123456}": {
      "updates": [
        {
          "version": "0.1",
          "update_link": "https://example.com/addon-0.1.xpi"
        },
        {
          "version": "0.2",
          "update_link": "http://example.com/addon-0.2.xpi",
          "update_hash": "sha256:fe93c2156f05f20621df1723b0f39c8ab28cdbeec342efa95535d3abff932096"
        },
        {
          "version": "0.3",
          "update_link": "https://example.com/addon-0.3.xpi",
          "browser_specific_settings": {
            "gecko": { "strict_min_version": "44" }
          }
        }
      ]
    }
  }
}
```
