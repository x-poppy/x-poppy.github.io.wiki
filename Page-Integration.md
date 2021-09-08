One of core feature of `poppy` system is easy to integration with third part system not only for the front end but also the web side.

## Page Type in `Poppy`

* Build-In Page
* MarkDown Page
* HtmlUrl Page
* HtmlSrc Page

## Page Route URL for Client Side

Page Can only be showed in the home page for `poppy` system.

```bash
http://{domain}/home/page/{pageCode}
```

`pageCode` is a meaningful name of page.

fro web client side we should get pageInfo from API. Belows.

http://106.14.147.173:7001/swagger#/Page/get_api_v1_page_page__appCode_

```JSON
{
  "content": "test",
  "desc": null,
  "pageCode": "test",
  "appNo": "6841282333392240640",
  "type": "htmlUrl",
  "createAt": "2021-09-08T08:13:33.322Z",
  "updateAt": "2021-09-08T09:20:52.820Z"
}
```

```Typescript
export enum PageType {
  BUILD_IN = ' buildIn',
  HTML_URL = 'htmlUrl',
  HTML_SOURCE = 'htmlSource',
  MARKDOWN = 'markdown',
}
```

The web client mapping the response page info type to web client Page Component and set the content.










