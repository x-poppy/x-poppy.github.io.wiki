# CSS Variable Standard

The web app's CSS Variable coms from two place. one is from the service side one is one from the web side.

For the server side's CSS Variable which can be updated by the customer. And for the client side's CSS Variable which is only reusable for web side, also the web side's css Variable include the default value of CSS Variables for server side.

## Naming Standard Of CSS Variables

Kebab Case

eg. `main-bg-color`

## List of CSS Variable Definition

```css
:root {
  --login-page-bg: red;
  --home-page-bg: red;
  --other-page-bg: red;
}
```