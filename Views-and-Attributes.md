F# is a great language to built DSLs (Domain Specific Languages), this library contains a [elm like](https://package.elm-lang.org/packages/elm/html/latest/) DSL used to describe Views.

```fsharp
let view (state: CounterState) (dispatch): View =
    Views.dockpanel [
        Attrs.children [
            Views.button [
                Attrs.dockPanel_dock Dock.Bottom
                Attrs.onClick (fun sender args -> dispatch Decrement)
                Attrs.content "-"
            ]
            Views.button [
                Attrs.dockPanel_dock Dock.Bottom
                Attrs.onClick (fun sender args -> dispatch Increment)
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

# 🔰 Basics

Support for all Avalonia Controls is built-in. You can use them like this:
> Views.**{controlName}** [ attributes ]

```fsharp
Views.button [ attributes ]
Views.textBox [ attributes ]
Views.border [ attributes ]
Views.tabControl [ attributes ]
...
```

Attributes are type safe, so you don't have to remember what Attributes a Button has. The compiler will complain if you try to use an unsupported attribute 😉. (This applies to all kinds of attributes, including events, attached properties, ...)

```fsharp
Views.button [
    Attrs.margin 5.0
    Attrs.content "button text"
    Attrs.children … // ⚠ compiler error - not supported on button
]
...
```

Also if you for example try to set the margin there are several overloads available to simplify what you are trying to do.

```fsharp
Attrs.margin 5.0
Attrs.margin (5.0, 5.0)
Attrs.margin (horizontal = 5.0, vertical = 5.0)
Attrs.margin (5.0, 5.0, 5.0, 5.0)
Attrs.margin (left = 5.0, top = 5.0, right = 5.0, bottom = 5.0)
```
Pretty neat, Hah. Those overloads exist for a lot of attributes (you can also add them yourself), my favorite on is:
```
Attrs.background "green" // or "#00ff00"
```
## 🔧 Properties
For each .NET Property defined on an Avalonia Control there is a corresponding Attribute. Most of them are Property Attributes, but not all of them.

```fsharp
Views.button [
    Attrs.margin 5.0
    Attrs.content "button text"
]
...
```

## ⚡ Events
Events are just like other attributes. You can easily recognize them by their prefix. Events are named like this
> Attrs.on**{eventName}**
```fsharp
Attrs.onClick (fun sender args -> // do something )
Attrs.onKeyDown (fun sender args -> // do something )
Attrs.onKeyUp (fun sender args -> // do something )
Attrs.onSelectionChanged (fun sender args -> // do something )
...
```
## 🧲 Attached Properties
Attached Attributes are used like Events and normal Properties. As Events you can easily recognize them by their prefix. They begin with the control they are defined on ("Dockpanel", "Grid", …) and end with the name of the attached Property ("Dock, "Row", "Column", ...).
> Attrs.**{control}**_**{name}**
```fsharp
Attrs.dockPanel_dock Dock.Top
Attrs.grid_row 1
Attrs.grid_column 1
...
```
> ⚠ Currently not all attached properties are supported / declared. This is currently in process, feel free to create an issue if something is missing

## 📦 Content Properties
Content Properties are attributes containing either a single View or a list of Views. They are often named `Content`,
`Children`, `Items`, … you get it.

Here are some examples.
``` fsharp
// single view content
Views.button [
    // takes 'View' 
    Attrs.content (
        Views.textBlock [
            Attrs.text "some text"
        ]
    )
]

// content view list
Views.stackPanel [
    // takes 'View list' 
    Attrs.children [
        Views.textBlock [
            Attrs.text "one"
        ]
        Views.textBlock [
            Attrs.text "two"
        ]
        ...
    ]
]   

```

