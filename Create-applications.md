# The basics

WebServ is made to be customizable, so one can create custom apps.

Here's a list of what you need to create an app :  

- Know NextJS, React and Typescript
- Creativity
- Not much more

## The directories

### apps/

You can put your applications in it.

### apps/{my_app}/api/

The application's API directory.

## Create an application

Create a directory in `apps/`  

Put an index.tsx file in it and create a component.  

> You can do anything you can do in a normal React/NextJS app, like applying styles with an index.module.[css|scss] file.  
> Warning, an application is always client side ! if you need to use a server-side module you can do that in your application's [api](#custom-api)!

Your app is now automatically usable !

## Custom API

You need an API if you want to use server-side modules.

First, create an api/ directory in your application's root and put a `route.ts` file in it.

Next, learn the [file conventions of route.ts](https://nextjs.org/docs/app/api-reference/file-conventions/route) and create your API.

Finally, fetch your api at this path : `/api/application/{my_app}`

> You can create subroutes by adding directories in `api/` with route.ts files  
> Warning, dynamic routes aren't supported yet.

## Special exports

Some configuration can be made by exporting a value with a certain name.

- \_dockmenu\_ -> A component that'll replace the default context menu of your app in the dock.

Exemple :  
```tsx
import Menu from './menu';

export let _dockmenu_ = Menu;

export default function MyApp() {
// my application
}
```

## Special css classes

There are some classes that will have an effect on your application. 

- app -> style your app to fit the standards.
- tab -> same as `app` but for tabs inside your app.
- contextBtn -> you need to put it on all the buttons that have events inside your custom context menus (or else the event won't trigger).

## Hooks

There are some hooks you can use to build your app.

### Contexts

- actionsContext -> an object with actions to open/close apps.
- instancesContext -> stores instances of an app.
- wallpaperContext -> stores the current wallpaper.

### States

- useLockscreen -> get current lockscreen or update it.
- useMovable -> make an element movable (like an app, not drag n'drop).
- useWallpaper -> get current wallpaper or update it.
- useWallpapers -> get all wallpapers or update them.

## Server modules

There are some server modules you can use.

- ApplicationsManager -> read and update apps and instances.
- ConfigManager -> read and update config.
- IconManager -> read and update icons.
- WallpapersManager -> read and update wallpapers.

> Hooks and modules have their own page for more details.

## Types

You can import types from `$types`.

## Styles

Some default styles can be found in `$styles`, like vars, that contains variables like colors, etc...

## Components

Some components that you want can be found in `$components`.

> Go see the components page for more details.


