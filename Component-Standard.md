# Component Standard

the directory structure of Component

> Login
> -- Login.tsx

## Components

`Component` is state-less render unit which is driven by props.

## Widgets

`Widget` is self-contained `Component` and be used in `Page`.

### LoginPanel

props:

+ logoImageUrl
+ logoName

i81n keys:

### TwoFactorPanel

TBD

## Pages

`Page` is the glue `Component` which bind the route and composite of `Component` and `Widget`.

### LoginPage

## HomePage