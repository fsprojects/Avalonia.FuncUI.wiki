If views get more complex and only specific parts of the state update frequently they tend to become a performance problem.

This is where view caching comes in handy. It can improve performance significantly. Below is a simple example that would normally not require view caching, but enough to show the point.

```fsharp
type Point = {
    x : float
    y : float
}

type Element = 
| Line of {| from: Point to: Point |}
| Rect of {| from: Point to: Point |}
| Circle of {| center: Point radius: float |}

type State = {
    elements : Element list // elements in a document
    preview : Element option // current preview (before element is actually added to the document)
}



```





```fsharp
Views.viewLazy state dispatch (fun state dispatch ->
    // big / complex view declaration ...
    Views.button [
        Attrs.content state.x
        Attrs.onClick (fun sender args -> dispatch ..)
    ]
)
```