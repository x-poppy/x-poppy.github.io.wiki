For the Web Side We Support the App Config Variables to control the only the ui side behavior.

There're 3 layers config 

1. from the script element

```Html
<script type="application/json">
{
  "xxxx": "xxxx"
}
</script>
```

2. from the global window scope

```Javascript
window.appConfig = {
  xxx: 'xxxxxxx'
}
</script>
```

3. from the url query parameters

```
http://xxxx?xxxx=xxxx
```

Below this the App Config Variables

**Camel Case fro Variables naming**

* `apiPrefix` fro the web api prefix
 



