# ActionResult vs IActionResult in ASP.NET Core MVC

## 1. Why Do We Need ActionResult?

In ASP.NET Core MVC, a Controller Action can return different types of responses depending on the situation.

For example, an Action might return:

- A View (HTML page).
- A Redirect to another Action.
- A 404 Not Found response.
- A 400 Bad Request response.
- Text content.

Example:

```csharp
public IActionResult Details(int id)
{
    if (id <= 0)
        return BadRequest();

    return View();
}
```

In this example:

- If `id` is invalid, the Action returns `BadRequest()`.
- Otherwise, it returns `View()`.

Since the Action can return different types of results, we need a common return type that can handle them.

This is where `IActionResult` and `ActionResult` come in.

---

## 2. What is IActionResult?

`IActionResult` is an **Interface** that represents the result of a Controller Action.

Different result classes implement this interface.

This allows an Action to return different types of responses using the same return type.

Example:

```csharp
public IActionResult Index()
{
    return View();
}
```

### How does this work?

1. `View()` returns an object of type `ViewResult`.
2. `ViewResult` implements `IActionResult`.
3. Therefore, we can return `ViewResult` from a method whose return type is `IActionResult`.

We can also return other results:

```csharp
public IActionResult Details(int id)
{
    if (id <= 0)
        return BadRequest();

    return NotFound();
}
```

Here:

- `BadRequest()` returns a `BadRequestResult`.
- `NotFound()` returns a `NotFoundResult`.

Both implement `IActionResult`.

### Common Results That Implement IActionResult

| Method | Result Type | Purpose |
|---|---|---|
| `View()` | ViewResult | Returns an HTML View |
| `Redirect()` | RedirectResult | Redirects to a URL |
| `RedirectToAction()` | RedirectToActionResult | Redirects to another Action |
| `RedirectToRoute()` | RedirectToRouteResult | Redirects to a named Route |
| `NotFound()` | NotFoundResult | Returns HTTP 404 |
| `BadRequest()` | BadRequestResult | Returns HTTP 400 |
| `Content()` | ContentResult | Returns text content |

---

## 3. What is ActionResult?

`ActionResult` is an **Abstract Class** that implements the `IActionResult` interface.

It provides another way to define the return type of a Controller Action.

Example:

```csharp
public ActionResult Index()
{
    return View();
}
```

This works because `ViewResult` inherits from `ActionResult`.

We can also return different results:

```csharp
public ActionResult Details(int id)
{
    if (id <= 0)
        return BadRequest();

    return NotFound();
}
```

Both results are derived from `ActionResult`.

---

## 4. Relationship Between IActionResult and ActionResult

The relationship can be understood through this simplified diagram:

```text
          IActionResult
                |
          ActionResult
                |
       -------------------
       |         |       |
   ViewResult  JsonResult  RedirectResult
```

Explanation:

- `IActionResult` is an Interface.
- `ActionResult` is an Abstract Class that implements this Interface.
- Classes such as `ViewResult` and `RedirectResult` inherit from `ActionResult`.

This is a simplified representation of some common result types.

---

## 5. What Is the Difference Between Them?

| IActionResult | ActionResult |
|---|---|
| Interface | Abstract Class |
| Can be implemented by different result classes | Can be inherited by different result classes |
| More flexible in terms of implementation | Based on class inheritance |
| Commonly used in MVC | Also commonly used in MVC |

### Do They Produce Different Results?

No. In typical MVC scenarios, both can return the same HTTP response or View.

Example using `IActionResult`:

```csharp
public IActionResult Index()
{
    return View();
}
```

Example using `ActionResult`:

```csharp
public ActionResult Index()
{
    return View();
}
```

Both Actions return the same View to the user.

The difference is in their programming design, not in the result displayed to the user.

---

## 6. Which One Should I Use?

In ASP.NET Core MVC, `IActionResult` is a common and flexible choice.

Example:

```csharp
public IActionResult Details(int id)
{
    var product = _context.Products.Find(id);

    if (product == null)
        return NotFound();

    return View(product);
}
```

In this example:

1. We search for the product.
2. If the product does not exist, we return `NotFound()`.
3. If the product exists, we return the View with the product data.

One Action can return different responses depending on the situation.

---

## 7. Important Note: ActionResult<T>

In ASP.NET Core Web API, you may also encounter:

`ActionResult<T>`

It allows an API Action to return either:

- A specific data type, such as `ProductDto`.
- An HTTP result, such as `NotFound()` or `BadRequest()`.

Example:

```csharp
[HttpGet("{id}")]
public ActionResult<ProductDto> GetProduct(int id)
{
    var product = _context.Products.Find(id);

    if (product == null)
        return NotFound();

    return new ProductDto
    {
        Id = product.Id,
        Name = product.Name
    };
}
```

This is especially useful in Web API because it clearly indicates the expected response data type.

---

## Final Understanding

- `IActionResult` is an Interface representing an Action response.
- `ActionResult` is an Abstract Class that implements `IActionResult`.
- Both can be used as Controller Action return types.
- Both can return different HTTP results and Views in typical MVC scenarios.
- `IActionResult` is a common choice for MVC.
- `ActionResult<T>` is useful in Web API when returning data or HTTP responses.