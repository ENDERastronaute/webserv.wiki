# Hooks and Modules

There's a lot of hooks and server modules you can use to build your application, here are they.

## Contexts

### actionContext

Contains an object with close and open functions, use it to close/open instances of an application.  

Exemple :  
```ts
const actions = useContext(ActionContext);

actions?.close(app.pid);
```

> The only reason you would use it is within custom menus, go see [custom menus](https://github.com/ENDERastronaute/webserv/wiki/Create-applications#Custom-menus)

## States

### useMovable

Allows you to make something movable (like an app, not drag n'drop).

Exemple :  
```tsx
    const draggedRef = useRef<HTMLDivElement>(null);

    const { startDrag } = useMovable((x, y) => {
        app.left = x;
        app.top = y;  

        updateApp(app);
    }, draggedRef);
    

    return (
        <article ref={draggedRef} className={`${styles.app} app_container`} style={{width: application.width, height: application.height, left: application.left + 'px', top: application.top + 'px' }}>
            <Topbar app={application} title={app.name} startDrag={startDrag}></Topbar>
            <ApplicationComponent></ApplicationComponent>
        </article>
    )
```

### useWallpaper

Use it to get/set the current wallpaper.

### useWallpapers

Use it to get/set wallpapers (i.e add one or remove one).

## Modules