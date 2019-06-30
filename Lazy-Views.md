If views get more complex and only specific parts of the state update frequently they tend to become a performance problem.

```fsharp
Views.viewLazy state dispatch (fun state dispatch ->
    // big / complex view declaration ...
    Views.button [
        Attrs.content state.x
        Attrs.onClick (fun sender args -> dispatch ..)
    ]
)
```

This is where view caching comes in handy. It can improve performance significantly. Below is a simple example that would normally not require view caching, but enough to show the point.

![lazy view gif](https://github.com/JaggerJo/Avalonia.FuncUI/blob/master/github/img/lazy-view-example.gif?raw=true)

```fsharp
type Point = {
    x : float
    y : float
}

type Element = 
| Polygone of {| points: Point list |}
| ..

type State = {
    elements : Element list // elements in a document
    preview : Element option // current preview (before element is actually added to the document)
}

let viewElement state dispatch =
    // create view for single element
    Views.checkBox [ ... ]

// view function for the element list on the top left
let viewElementList state dispatch =
    // ℹ note that only the part of state the function is interested in
    // is passe into 'View.lazyView'. It will only re-evaluate if the passed
    // state or function changes (or the internal cache in cleaned).
    Views.lazyView state.elements dispatch (fun elements dispatch ->
        Views.stackPanel [
            Attrs.children [
                for element in elements do
                    yield viewElement element dispatch
            ]
        ]

    )
```
