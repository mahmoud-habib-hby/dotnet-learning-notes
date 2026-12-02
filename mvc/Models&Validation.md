ASP.NET Core MVC – Models and Validation

A guide to creating Models, applying validation rules, handling validation errors, and validating user input in ASP.NET Core MVC.

---

1. Creating Models

A Model represents the application's data and is used to transfer data between Controllers, Views, and the Database.

Example:

public class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
    public decimal Price { get; set; }
}

---

2. Data Annotations

Data Annotations are attributes used inside Models to define validation rules and display information.

using System.ComponentModel.DataAnnotations;

Common Data Annotations

Attribute| Purpose
"[Required]"| Makes a property mandatory
"[StringLength]"| Controls string length
"[Range]"| Restricts allowed values
"[RegularExpression]"| Validates a specific pattern
"[Display]"| Changes the displayed property name

---

3. Required

Ensures that a property must have a value.

[Required(ErrorMessage = "Name is required")]
public string Name { get; set; }

---

4. StringLength

Defines the minimum and maximum length of a string.

[StringLength(50, MinimumLength = 3)]
public string Name { get; set; }

- Minimum length: 3 characters.
- Maximum length: 50 characters.

---

5. Range

Defines the allowed range for a value.

[Range(1, 10000)]
public decimal Price { get; set; }

The value must be between 1 and 10000.

---

6. RegularExpression

Validates a string using a specific pattern.

[RegularExpression(@"^[a-zA-Z0-9]+$")]
public string Username { get; set; }

Example: Allows English letters and numbers only.

---

7. Display

Changes the property name displayed in the View without changing its actual name.

[Display(Name = "Product Name")]
public string Name { get; set; }

In the View:

<label asp-for="Name"></label>

The displayed label will be "Product Name" instead of "Name".

---

8. Custom Validation

Used when built-in validation attributes are not enough.

Create a custom attribute by inheriting from "ValidationAttribute".

Custom Attribute:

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

---

9. ModelState

"ModelState" stores model binding and validation errors.

Use "ModelState.IsValid" to check whether the submitted model passed validation.

Example:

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

Results:

- "true": No model binding or validation errors.
- "false": One or more errors exist.

Adding a manual error:

ModelState.AddModelError("Name", "Invalid product name");

---

10. Client-side Validation

Client-side Validation checks user input inside the browser before submitting the form.

Technologies Used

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

How it works:

1. The user enters data.
2. The user clicks Submit.
3. JavaScript checks the input.
4. If invalid, error messages appear without submitting the form.
5. If valid, the form can be submitted to the server.

---

11. Server-side Validation

Server-side Validation checks submitted data on the server.

MVC performs model validation during model binding and stores errors in "ModelState".

Example:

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

Why is it important?

Users can bypass client-side validation by:

- Disabling JavaScript.
- Editing HTML using Developer Tools.
- Sending requests directly using Postman.

Therefore, always validate data on the server before saving it.

---

12. Displaying Validation Errors

Property-specific Errors

<span asp-validation-for="Name"></span>

Displays errors related to the "Name" property.

Validation Summary

<div asp-validation-summary="All"></div>

Displays a summary of validation errors.

---

13. Client-side vs Server-side

Client-side Validation| Server-side Validation
Runs in the browser| Runs on the server
Before form submission| After receiving the request
Improves user experience| Ensures data is validated
Can be bypassed| Essential for security and correctness

«Important: Never rely only on Client-side Validation. Always validate data on the server before saving it.»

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

---

Next Topic: Working with Forms and Data in ASP.NET Core MVC.
