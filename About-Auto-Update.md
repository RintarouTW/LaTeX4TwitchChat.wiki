
## Chrome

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

[Firefox Auto Update](https://extensionworkshop.com/documentation/publish/self-distribution/)