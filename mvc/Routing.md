# ASP.NET Core MVC – Routing

## 1. What is Routing?

Routing is the system responsible for matching incoming URLs to the appropriate Controller and Action.

Example:

```text
/Products/Details/5
```

- Controller: `Products`
- Action: `Details`
- Parameter: `id = 5`

---

## 2. Conventional Routing

Defining routing rules centrally inside `Program.cs`.

```csharp
app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");
```

### Pattern Explanation

- `{controller=Home}`: Default Controller.
- `{action=Index}`: Default Action.
- `{id?}`: Optional Parameter.

### Examples

| URL | Controller | Action |
|---|---|---|
| `/` | Home | Index |
| `/Products` | Products | Index |
| `/Products/Create` | Products | Create |
| `/Products/Details/5` | Products | Details |

---

## 3. Attribute Routing

Defining routes directly above Controllers or Actions using Attributes.

```csharp
[Route("products")]
public class ProductsController : Controller
{
    [HttpGet]
    public IActionResult Index()
    {
        return View();
    }

    [HttpGet("details/{id}")]
    public IActionResult Details(int id)
    {
        return View();
    }
}
```

### URLs

```text
/products
/products/details/5
```

### Difference

| Conventional Routing | Attribute Routing |
|---|---|
| Defined in `Program.cs` | Defined using Attributes |
| Centralized rules | More control over individual routes |
| Common in MVC | Common in MVC and Web API |

---

## 4. Route Parameters

Parameters allow us to receive data from the URL and pass it to an Action.

```csharp
[Route("products/{id}")]
public IActionResult Details(int id)
{
    return Content($"Product ID: {id}");
}
```

URL:

```text
/products/10
```

Result:

```csharp
id = 10;
```

Multiple Parameters:

```csharp
[Route("categories/{categoryId}/products/{productId}")]
public IActionResult Details(int categoryId, int productId)
{
    return View();
}
```

URL:

```text
/categories/3/products/15
```

---

## 5. Optional Parameters

Making a Route Parameter optional using `?`.

```csharp
[Route("products/{id?}")]
public IActionResult Index(int? id)
{
    return Content(id?.ToString() ?? "All Products");
}
```

Examples:

```text
/products      → id = null
/products/10   → id = 10
```

**Important:**
- `{id}`: Required Parameter.
- `{id?}`: Optional Parameter.
- `int?`: Allows the variable to contain null.

---

## 6. Default Routes

Default Routes define the Controller and Action used when they are not specified in the URL.

```csharp
app.MapControllerRoute(
    name: "default",
    pattern: "{controller=Home}/{action=Index}/{id?}");
```

Default Values:

- Controller = Home
- Action = Index
- ID = Optional

Examples:

| URL | Result |
|---|---|
| `/` | Home/Index |
| `/Products` | Products/Index |
| `/Products/Create` | Products/Create |
| `/Products/Edit/5` | Products/Edit with id = 5 |

---

## 7. Route Constraints

Route Constraints define conditions that a URL Parameter must satisfy to match a Route.

Example:

```csharp
[Route("products/{id:int}")]
public IActionResult Details(int id)
{
    return View();
}
```

Valid:

```text
/products/10
```

Invalid for this route:

```text
/products/hello
```

### Common Route Constraints

| Constraint | Description |
|---|---|
| `:int` | Integer |
| `:long` | Long integer |
| `:decimal` | Decimal number |
| `:double` | Double number |
| `:bool` | Boolean |
| `:guid` | GUID |
| `:alpha` | Letters only |
| `:min(5)` | Minimum value is 5 |
| `:max(100)` | Maximum value is 100 |
| `:length(5)` | Exact length is 5 |
| `:minlength(3)` | Minimum length is 3 |
| `:maxlength(10)` | Maximum length is 10 |

Example:

```csharp
[Route("products/{id:int:min(1)}")]
public IActionResult Details(int id)
{
    return View();
}
```

**Note:** Route Constraints are used for route matching, not as a replacement for Model Validation.

---

## 8. URL Generation

URL Generation is the process of creating URLs that point to specific Controllers and Actions instead of manually writing URLs.

### A. Url.Action()

Generates a URL based on Controller, Action, and Parameters.

```csharp
var url = Url.Action(
    "Details",
    "Products",
    new { id = 5 }
);

return Content(url);
```

Result:

```text
/Products/Details/5
```

- `Url.Action()`: Generates a URL as a string.
- `Content(url)`: Displays the URL as plain text.
- It does NOT perform a redirect.

### B. RedirectToAction()

Redirects the user to another Action.

```csharp
return RedirectToAction("Index", "Products");
```

This redirects the user to:

```text
/Products/Index
```

### C. Tag Helpers

Used inside Razor Views (`.cshtml`) to generate links.

```html
<a asp-controller="Products"
   asp-action="Details"
   asp-route-id="5">
   View Product
</a>
```

Generated URL:

```text
/Products/Details/5
```

### Common Tag Helpers

| Attribute | Description |
|---|---|
| `asp-controller` | Specifies the Controller |
| `asp-action` | Specifies the Action |
| `asp-route-id` | Passes a Route Parameter |

### D. Redirect(url)

Redirects the user to a specific URL.

```csharp
return Redirect(url);
```

### Difference Between Methods

| Method | Function |
|---|---|
| `Url.Action()` | Generates a URL |
| `RedirectToAction()` | Redirects to another Action |
| `Redirect()` | Redirects to a specific URL |
| `asp-controller` | Specifies Controller in a link |
| `asp-action` | Specifies Action in a link |
| `asp-route-id` | Passes an ID in a link |

---

## Routing Summary

| Topic | Purpose |
|---|---|
| Routing | Matches URLs to Controllers and Actions |
| Conventional Routing | Defines centralized routing rules |
| Attribute Routing | Defines routes using Attributes |
| Route Parameters | Receives data from URLs |
| Optional Parameters | Makes Parameters optional |
| Default Routes | Defines default Controller and Action |
| Route Constraints | Adds conditions to Route Parameters |
| URL Generation | Generates URLs for Controllers and Actions |