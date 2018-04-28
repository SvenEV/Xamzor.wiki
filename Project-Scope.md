## Goals
* Provide WPF-style layout primitives including `Grid`, `StackPanel` and `Border`, supporting properties like  `Width`, `Height`, `HorizontalAlignment`, `VerticalAlignment`, `Margin` and more

* Render to HTML, mapping the layout properties to CSS (using grid/flexbox).

* Be a library, not a framework

* Allow mixing-and-matching Xamzor components and "normal" HTML.

## Non-Goals
* I don't want Xamzor markup to be 100% syntax-compatible to XAML. In many ways, Razor syntax is more flexible than XAML.
* I don't want to replicate WPF features for scenarios that can be solved more elegantly in Razor (e.g. we don't need `{Binding}` or `ICommand`)


## Open Questions
* Where do we stop abstracting from plain HTML/CSS? For example, should `Border.Background` be of type `string` accepting any valid CSS value, or do we prefer strong typing with types like `SolidColorBrush`, `LinearGradientBrush` etc.?
* Which "XAML concepts" are actually reasonable in Blazor and which are not? For example, would a dependency property system be useful or would it fight against the framework? Can we style Xamzor components using only CSS or do we need an additional higher-level styling system? What's the point of an `ItemsControl` if we can just use `foreach` to render a list of items?