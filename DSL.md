# Introduction
F# is a great language to built DSLs (Domain Specific Languages), this library contains a [elm like](https://package.elm-lang.org/packages/elm/html/latest/) DSL used to describe Views.

```fsharp
let view (state: CounterState) (dispatch): View =
    Views.dockpanel [
        Attrs.children [
            Views.button [
                Attrs.dockPanel_dock Dock.Bottom
                Attrs.click (fun sender args -> dispatch Decrement)
                Attrs.content "-"
            ]
            Views.button [
                Attrs.dockPanel_dock Dock.Bottom
                Attrs.click (fun sender args -> dispatch Increment)
                Attrs.content "+"
            ]
            Views.textBlock [
                Attrs.dockPanel_dock Dock.Top
                Attrs.fontSize 48.0
                Attrs.verticalAlignment VerticalAlignment.Center
                Attrs.horizontalAlignment HorizontalAlignment.Center
                Attrs.text (string state.count)
            ]
        ]
    ]   
```

<img width="200" src="https://github.com/JaggerJo/Avalonia.FuncUI/blob/master/github/img/counter_screenshot.png"/>

# Using Avalonia Controls
Support for all Avalonia Controls is built-in. You can use them like this:
> Views.**{controlName}** [ attributes ]

```fsharp
Views.button [ attributes ]
Views.textBox [ attributes ]
Views.border [ attributes ]
Views.tabControl [ attributes ]
...
```

