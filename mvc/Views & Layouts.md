# ASP.NET Core MVC – Views, Razor & Helpers

# 1. Razor View Engine

The **Razor View Engine** is responsible for processing `.cshtml` files and generating HTML that the browser can understand.

It allows us to combine HTML with C# code.

### Example

```cshtml
<h1>Welcome Mahmoud</h1>

<p>Today: @DateTime.Now</p>
```

**Important:**
- Razor files use the `.cshtml` extension.
- Razor processes C# code on the server.
- The browser receives the generated HTML, not the C# code.

---

# 2. Razor Syntax

Razor Syntax allows us to write C# inside HTML using the `@` symbol.

## Variables

```cshtml
@{
    string name = "Mahmoud";
    int age = 21;
}

<h1>@name</h1>
<p>@age</p>
```

## Conditions

```cshtml
@if (age >= 18)
{
    <p>Adult</p>
}
else
{
    <p>Not Adult</p>
}
```

## For Loop

```cshtml
@for (int i = 1; i <= 5; i++)
{
    <p>@i</p>
}
```

## Foreach Loop

```cshtml
@foreach (var product in Model)
{
    <p>@product.Name</p>
}
```

## Switch

```cshtml
@switch (ViewBag.Status)
{
    case "Active":
        <p>Product is Active</p>
        break;

    case "Inactive":
        <p>Product is Inactive</p>
        break;

    default:
        <p>Unknown Status</p>
        break;
}
```

### Important Syntax

| Syntax | Purpose |
|---|---|
| `@variable` | Display a variable |
| `@{ }` | Write C# statements |
| `@if` | Conditional statement |
| `@foreach` | Loop through a collection |
| `@DateTime.Now` | Display an expression |
| `@model` | Declare the View Model type |
| `@Model` | Access the current Model |

---

# 3. HTML Helpers

**HTML Helpers** are C# methods used to generate HTML elements inside Razor Views.

## Common HTML Helpers

### TextBox

```cshtml
@Html.TextBox("Name")
```

Generates an input element.

### TextArea

```cshtml
@Html.TextArea("Description")
```

### CheckBox

```cshtml
@Html.CheckBox("IsActive")
```

### Label

```cshtml
@Html.Label("Name")
```

### ActionLink

```cshtml
@Html.ActionLink(
    "View Products",
    "Index",
    "Products"
)
```

Generates a link to the Index Action in ProductsController.

## Strongly Typed HTML Helpers

```cshtml
@model Product

@Html.TextBoxFor(m => m.Name)

@Html.LabelFor(m => m.Name)

@Html.ValidationMessageFor(m => m.Name)
```

**Note:** HTML Helpers are still supported, but Tag Helpers are commonly preferred in ASP.NET Core MVC.

---

# 4. Tag Helpers

**Tag Helpers** allow us to generate dynamic HTML using special ASP.NET Core attributes.

Instead of writing C# methods, we use HTML tags with attributes.

## Anchor Tag Helper

```html
<a asp-controller="Products"
   asp-action="Index">
    Products
</a>
```

Generates a link to Products/Index.

### Route Parameters

```html
<a asp-controller="Products"
   asp-action="Details"
   asp-route-id="5">
    View Product
</a>
```

Generates a link with `id = 5`.

## Form Tag Helper

```html
<form asp-controller="Products"
      asp-action="Create"
      method="post">

    <input type="text" name="Name" />

    <button type="submit">Save</button>

</form>
```

Generates a form that submits data to the Create Action.

## Input Tag Helper

```cshtml
@model Product

<input asp-for="Name" />

<input asp-for="Price" />

<input asp-for="Description" />
```

Generates inputs connected to Model properties.

## Label Tag Helper

```cshtml
<label asp-for="Name"></label>
```

## Validation Tag Helpers

```cshtml
<span asp-validation-for="Name"></span>

<div asp-validation-summary="All"></div>
```

Used to display validation errors.

## Select Tag Helper

```cshtml
<select asp-for="CategoryId"
        asp-items="ViewBag.Categories">
</select>
```

Used to generate a dropdown list.

### HTML Helpers vs Tag Helpers

| HTML Helpers | Tag Helpers |
|---|---|
| C# Methods | HTML Attributes |
| `@Html.TextBoxFor()` | `<input asp-for="">` |
| Written using Razor expressions | Written inside HTML tags |
| Older approach | Commonly preferred in ASP.NET Core |

---

# 5. ViewData

`ViewData` is a Dictionary used to transfer data from Controller to View.

## Controller

```csharp
public IActionResult Index()
{
    ViewData["Title"] = "Products";

    ViewData["Count"] = 10;

    return View();
}
```

## View

```cshtml
<h1>@ViewData["Title"]</h1>

<p>@ViewData["Count"]</p>
```

## Accessing Strongly Typed Values

```csharp
ViewData["Count"] = 10;
```

```cshtml
@{
    int count = (int)ViewData["Count"];
}
```

### Important

- Uses Key and Value.
- Keys are strings.
- Available during the current Request.
- Requires casting when retrieving certain types.

---

# 6. ViewBag

`ViewBag` is a dynamic object used to transfer data from Controller to View.

## Controller

```csharp
public IActionResult Index()
{
    ViewBag.Title = "Products";

    ViewBag.Count = 10;

    ViewBag.IsActive = true;

    return View();
}
```

## View

```cshtml
<h1>@ViewBag.Title</h1>

<p>@ViewBag.Count</p>

<p>@ViewBag.IsActive</p>
```

### ViewData vs ViewBag

| ViewData | ViewBag |
|---|---|
| Dictionary | Dynamic Object |
| `ViewData["Name"]` | `ViewBag.Name` |
| Uses string keys | Uses dynamic properties |
| Casting may be needed | No explicit casting usually needed |

**Important:** ViewData and ViewBag share the same underlying data storage.

---

# 7. TempData

`TempData` is used to transfer temporary data between different Requests.

It is especially useful after Redirect.

## Controller

```csharp
public IActionResult Create()
{
    TempData["Message"] = "Product Created Successfully";

    return RedirectToAction("Index");
}
```

## Index View

```cshtml
@if (TempData["Message"] != null)
{
    <div class="alert alert-success">
        @TempData["Message"]
    </div>
}
```

### How Does It Work?

1. Create Action stores a message in TempData.
2. Create Action redirects to Index.
3. A new Request starts.
4. Index reads the message.
5. The message is displayed.

### Keep()

Keeps the value for another Request.

```csharp
TempData.Keep("Message");
```

### Peek()

Reads the value without marking it for deletion.

```csharp
var message = TempData.Peek("Message");
```

### ViewData vs ViewBag vs TempData

| Feature | ViewData | ViewBag | TempData |
|---|---|---|---|
| Type | Dictionary | Dynamic | Dictionary |
| Current Request | Yes | Yes | Yes |
| Survives Redirect | No | No | Yes |
| Common Use | View data | View data | Success/Error messages |

---

# 8. Strongly Typed Views

A **Strongly Typed View** is a View connected to a specific Model type.

We use the `@model` directive to specify the Model type.

## Product Model

```csharp
public class Product
{
    public int Id { get; set; }

    public string Name { get; set; }

    public decimal Price { get; set; }
}
```

## Controller

```csharp
public IActionResult Details()
{
    var product = new Product
    {
        Id = 1,
        Name = "Laptop",
        Price = 20000
    };

    return View(product);
}
```

## View

```cshtml
@model Product

<h1>@Model.Name</h1>

<p>Price: @Model.Price</p>

<p>ID: @Model.Id</p>
```

### Strongly Typed List

Controller:

```csharp
public IActionResult Index()
{
    var products = new List<Product>
    {
        new Product
        {
            Id = 1,
            Name = "Laptop",
            Price = 20000
        },

        new Product
        {
            Id = 2,
            Name = "Phone",
            Price = 10000
        }
    };

    return View(products);
}
```

View:

```cshtml
@model List<Product>

@foreach (var product in Model)
{
    <div>
        <h3>@product.Name</h3>
        <p>@product.Price</p>
    </div>
}
```

### Advantages

- Type Safety.
- IntelliSense.
- Better code organization.
- Easier access to Model properties.
- Helps detect errors during development.

**Best Practice:** Use ViewModels when the View needs specific data instead of exposing database entities directly.

---

# 9. Layouts

A **Layout** is a shared template used by multiple Views.

It prevents repeating common HTML elements such as:

- Navbar.
- Sidebar.
- Footer.
- CSS files.
- JavaScript files.

## _Layout.cshtml

Location:

`Views/Shared/_Layout.cshtml`

```cshtml
<!DOCTYPE html>
<html>
<head>
    <title>@ViewData["Title"]</title>
</head>

<body>

    <header>
        <h1>My Website</h1>

        <nav>
            <a href="/">Home</a>
            <a href="/Products">Products</a>
        </nav>
    </header>

    <main>
        @RenderBody()
    </main>

    <footer>
        Copyright 2026
    </footer>

</body>
</html>
```

## RenderBody()

```cshtml
@RenderBody()
```

Specifies where the current View content will appear.

Example Index.cshtml:

```cshtml
<h2>Products Page</h2>

<p>Welcome to Products</p>
```

This content appears inside `RenderBody()`.

---

# 10. Partial Views

A **Partial View** is a reusable part of a View.

It helps us avoid repeating the same HTML in multiple pages.

Examples:

- Product Card.
- Navbar.
- User Profile.
- Notifications.

## Create Partial View

Location:

`Views/Shared/_ProductCard.cshtml`

```cshtml
@model Product

<div class="card">

    <h3>@Model.Name</h3>

    <p>@Model.Price</p>

</div>
```

## Use Partial View

Index.cshtml:

```cshtml
@model List<Product>

@foreach (var product in Model)
{
    <partial name="_ProductCard" model="product" />
}
```

Each Product will be displayed using the same Partial View.

## RenderPartialAsync Alternative

```cshtml
@await Html.PartialAsync(
    "_ProductCard",
    product
)
```

### Layout vs Partial View

| Layout | Partial View |
|---|---|
| Main page template | Reusable page component |
| Contains RenderBody | Contains a specific part |
| Header and Footer | Product Card and Profile |
| Shared page structure | Reusable UI component |

---

# 11. Sections

**Sections** allow a View to inject additional content into specific locations inside the Layout.

For example, each page might need its own JavaScript code.

## Layout

```cshtml
<!DOCTYPE html>
<html>
<body>

    @RenderBody()

    @await RenderSectionAsync(
        "Scripts",
        required: false
    )

</body>
</html>
```

## Index View

```cshtml
<h1>Products</h1>

@section Scripts {

    <script>
        console.log("Products Page");
    </script>

}
```

### required: false

Means the Section is optional.

A View does not have to define it.

### required: true

```cshtml
@await RenderSectionAsync(
    "Scripts",
    required: true
)
```

Every View using this Layout must define the Scripts Section.

**Important:** Sections are defined by the main View, not by Partial Views.

---

# 12. _ViewImports.cshtml

`_ViewImports.cshtml` contains common directives and settings for Views within its scope.

Location:

`Views/_ViewImports.cshtml`

## Example

```cshtml
@using MyProject.Models

@using MyProject.ViewModels

@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

### @using

Imports namespaces so we don't need to write the full namespace in every View.

Instead of:

```cshtml
@model MyProject.Models.Product
```

We can write:

```cshtml
@model Product
```

### @addTagHelper

```cshtml
@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

Enables the built-in ASP.NET Core MVC Tag Helpers.

Examples:

- `asp-for`
- `asp-action`
- `asp-controller`
- `asp-route-id`

---

# 13. _ViewStart.cshtml

`_ViewStart.cshtml` executes before Views within its scope.

It is commonly used to specify the default Layout.

Location:

`Views/_ViewStart.cshtml`

## Example

```cshtml
@{
    Layout = "_Layout";
}
```

This means Views in this scope will use `_Layout` by default.

Instead of writing this in every View:

```cshtml
@{
    Layout = "_Layout";
}
```

We write it once in `_ViewStart.cshtml`.

### Disable Layout for a Specific View

```cshtml
@{
    Layout = null;
}
```

---

# 14. _ViewImports vs _ViewStart

| _ViewImports | _ViewStart |
|---|---|
| Common View directives | Executes before Views |
| Imports namespaces | Sets the default Layout |
| Enables Tag Helpers | Configures View startup |
| Uses `@using` | Uses `Layout` |

---

# 15. Complete Practical Example

Let's build a simple Products page using several MVC View features together.

## ProductViewModel.cs

```csharp
namespace MyProject.ViewModels;

public class ProductViewModel
{
    public int Id { get; set; }

    public string Name { get; set; }

    public decimal Price { get; set; }
}
```

## ProductsController.cs

```csharp
public class ProductsController : Controller
{
    public IActionResult Index()
    {
        var products = new List<ProductViewModel>
        {
            new ProductViewModel
            {
                Id = 1,
                Name = "Laptop",
                Price = 20000
            },

            new ProductViewModel
            {
                Id = 2,
                Name = "Phone",
                Price = 10000
            }
        };

        ViewBag.PageTitle = "All Products";

        return View(products);
    }

    public IActionResult Create()
    {
        return View();
    }

    [HttpPost]
    public IActionResult Create(ProductViewModel product)
    {
        if (!ModelState.IsValid)
            return View(product);

        TempData["Message"] = "Product Created Successfully";

        return RedirectToAction("Index");
    }
}
```

## _ViewImports.cshtml

```cshtml
@using MyProject.ViewModels

@addTagHelper *, Microsoft.AspNetCore.Mvc.TagHelpers
```

## _ViewStart.cshtml

```cshtml
@{
    Layout = "_Layout";
}
```

## _Layout.cshtml

```cshtml
<!DOCTYPE html>
<html>
<head>
    <title>@ViewBag.PageTitle</title>
</head>

<body>

    <header>
        <h1>My Store</h1>
    </header>

    <main>
        @RenderBody()
    </main>

    <footer>
        My Store 2026
    </footer>

    @await RenderSectionAsync(
        "Scripts",
        required: false
    )

</body>
</html>
```

## Index.cshtml

```cshtml
@model List<ProductViewModel>

<h2>@ViewBag.PageTitle</h2>

@if (TempData["Message"] != null)
{
    <div class="alert alert-success">
        @TempData["Message"]
    </div>
}

<a asp-controller="Products"
   asp-action="Create">
    Add Product
</a>

<div class="products">

    @foreach (var product in Model)
    {
        <partial name="_ProductCard" model="product" />
    }

</div>
```

## _ProductCard.cshtml

```cshtml
@model ProductViewModel

<div class="card">

    <h3>@Model.Name</h3>

    <p>Price: @Model.Price</p>

    <a asp-controller="Products"
       asp-action="Details"
       asp-route-id="@Model.Id">
        Details
    </a>

</div>
```

## Create.cshtml

```cshtml
@model ProductViewModel

<h2>Create Product</h2>

<form asp-controller="Products"
      asp-action="Create"
      method="post">

    <div>
        <label asp-for="Name"></label>

        <input asp-for="Name" />
    </div>

    <div>
        <label asp-for="Price"></label>

        <input asp-for="Price" />
    </div>

    <button type="submit">
        Save Product
    </button>

</form>
```

---

# 16. Final Revision Table

| Topic | Main Purpose |
|---|---|
| Razor View Engine | Converts Razor Views into HTML |
| Razor Syntax | Writes C# inside HTML |
| HTML Helpers | Generates HTML using C# Methods |
| Tag Helpers | Generates dynamic HTML using Attributes |
| ViewData | Transfers data to a View |
| ViewBag | Transfers data using Dynamic Properties |
| TempData | Transfers temporary data between Requests |
| Strongly Typed Views | Connects a View to a specific Model |
| Layouts | Shared page templates |
| Partial Views | Reusable View components |
| Sections | Adds content to specific Layout locations |
| _ViewImports | Imports namespaces and enables Tag Helpers |
| _ViewStart | Sets the default Layout |

# 17. Important Things to Remember

1. `@model` declares the Model type, while `@Model` accesses the Model object.
2. `ViewData` and `ViewBag` share the same underlying storage.
3. `TempData` is useful after `RedirectToAction()`.
4. `RenderBody()` specifies where the main View content appears.
5. `RenderSection()` specifies where additional View content appears.
6. Partial Views are reusable components.
7. `_ViewImports` is used for common directives.
8. `_ViewStart` is commonly used to configure the Layout.
9. Tag Helpers are commonly preferred over HTML Helpers in ASP.NET Core MVC.
10. ViewModels are useful for passing only the data required by a View.