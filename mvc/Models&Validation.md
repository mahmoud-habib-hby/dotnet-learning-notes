ASP.NET Core MVC – Models and Validation

1. Creating Models

A Model represents the application's data and is used to transfer data between Controllers, Views, and the Database.

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
    public decimal Price { get; set; }
}

2. Data Annotations

Data Annotations are attributes used inside Models to define validation rules and display information.

using System.ComponentModel.DataAnnotations;

3. Required

Ensures that a property must have a value.

[Required(ErrorMessage = "Name is required")]
public string Name { get; set; }

4. StringLength

Defines the minimum and maximum length of a string.

[StringLength(50, MinimumLength = 3)]
public string Name { get; set; }

5. Range

Defines the allowed range for a value.

[Range(1, 10000)]
public decimal Price { get; set; }

6. RegularExpression

Validates a string using a specific pattern.

[RegularExpression(@"^[a-zA-Z0-9]+$")]
public string Username { get; set; }

This example allows English letters and numbers only.

7. Display

Changes the property name displayed in the View without changing its actual name.

[Display(Name = "Product Name")]
public string Name { get; set; }

<label asp-for="Name"></label>

8. Custom Validation

Used when built-in validation attributes are not enough.

Create a custom attribute by inheriting from "ValidationAttribute".

public class MinimumPriceAttribute : ValidationAttribute
{
    public override bool IsValid(object value)
    {
        if (value == null)
            return true;

        return (decimal)value >= 100;
    }
}

Usage:

[Required]
[MinimumPrice(ErrorMessage = "Minimum price is 100")]
public decimal Price { get; set; }

9. ModelState

ModelState stores model binding and validation errors.

Use "ModelState.IsValid" to check whether the submitted model passed validation.

[HttpPost]
public IActionResult Create(Product product)
{
    if (!ModelState.IsValid)
    {
        return View(product);
    }

    // Save product

    return RedirectToAction("Index");
}

- "true": No model binding or validation errors.
- "false": One or more errors exist.

Add a manual error:

ModelState.AddModelError("Name", "Invalid product name");

10. Client-side Validation

Client-side Validation checks user input inside the browser before submitting the form.

ASP.NET Core MVC commonly uses:

- jQuery Validation: Performs validation in the browser.
- jQuery Unobtrusive Validation: Reads validation rules from HTML "data-val-*" attributes.
- Data Annotations: Define validation rules in the Model.

Example:

<input asp-for="Name" />
<span asp-validation-for="Name"></span>

@section Scripts {
    <partial name="_ValidationScriptsPartial" />
}

"_ValidationScriptsPartial" loads the required validation JavaScript libraries.

11. Server-side Validation

Server-side Validation checks submitted data on the server.

MVC performs model validation during model binding and stores errors in ModelState.

[HttpPost]
public IActionResult Create(Product product)
{
    if (ModelState.IsValid)
    {
        // Save to database
        return RedirectToAction("Index");
    }

    return View(product);
}

Server-side validation is essential because users can bypass client-side validation by disabling JavaScript or sending requests directly.

12. Displaying Validation Errors

Property-specific errors

<span asp-validation-for="Name"></span>

Displays errors related to the Name property.

Validation summary

<div asp-validation-summary="All"></div>

Displays a summary of validation errors.

13. Client-side vs Server-side

Client-side| Server-side
Runs in the browser| Runs on the server
Before form submission| After receiving the request
Improves user experience| Ensures data is validated
Can be bypassed| Must always be performed

Important: Never rely only on Client-side Validation. Always validate data on the server before saving it.

---

Quick Summary

Concept| Purpose
Model| Represents application data
Data Annotations| Defines validation rules
Required| Makes a property mandatory
StringLength| Controls string length
Range| Restricts allowed values
RegularExpression| Validates a specific pattern
Display| Changes the displayed property name
Custom Validation| Creates custom validation rules
ModelState| Stores binding and validation errors
Client-side Validation| Validates input in the browser
Server-side Validation| Validates input on the server
