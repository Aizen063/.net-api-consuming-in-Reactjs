
# CRUD API Integration Guide (Beginner Friendly)
## ASP.NET Core Web API + React.js Frontend

This guide explains **CRUD operations** and **CORS** step-by-step in very simple language.

---

## What is CRUD?

CRUD stands for:

- **Create** → Add new data
- **Read** → Get data
- **Update** → Change existing data
- **Delete** → Remove data

Example:
- Adding a product → CREATE
- Viewing products → READ
- Editing product price → UPDATE
- Removing product → DELETE

---

## What is CORS? (VERY IMPORTANT 🔥)

### 🔍 Meaning of CORS
**CORS** stands for **Cross-Origin Resource Sharing**.

In simple words:

> CORS is a security rule used by browsers that controls **which frontend websites are allowed to talk to your backend API**.

---

### ❓ Why CORS is Needed

Your applications run on **different origins**:

| App | URL |
|----|----|
| React Frontend | http://localhost:5173 |
| .NET Backend | http://localhost:5000 |

Since the **port number is different**, the browser treats them as **different origins**.

➡️ Without CORS:
- Browser blocks API requests
- You get **CORS error**

➡️ With CORS:
- Browser allows React to call .NET API
- Data flows correctly

---

### ❌ Error Without CORS

You may see this error in browser console:

```
Access to XMLHttpRequest has been blocked by CORS policy
```

This means:
> "Backend did not allow this frontend"

---

## How CORS Works (Simple Flow)

1. React sends API request
2. Browser checks CORS rules
3. Backend says:
   - Allowed ❌ / Allowed ✅
4. If allowed → Data is returned

---

## When to Use CORS

You MUST use CORS when:
- Frontend and backend are on different ports
- React + .NET
- Angular + Java
- Mobile app calling Web API

---

## Backend Setup (ASP.NET Core)

### Create Web API Project
```bash
dotnet new webapi -n ProductApi
```

---

## Enable CORS (Proper Way)

### Step 1: Add CORS Service

📁 `Program.cs`
```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("ReactPolicy",
        policy =>
        {
            policy.WithOrigins("http://localhost:5173")
                  .AllowAnyHeader()
                  .AllowAnyMethod();
        });
});
```

### Step 2: Use CORS Middleware

📁 `Program.cs`
```csharp
app.UseCors("ReactPolicy");
```

⚠️ Important:
- Place **before** `app.UseAuthorization()`

---

## ❗ Allow All Origins (For Learning Only)

⚠️ NOT recommended for production

```csharp
builder.Services.AddCors(options =>
{
    options.AddPolicy("AllowAll",
        policy =>
        {
            policy.AllowAnyOrigin()
                  .AllowAnyHeader()
                  .AllowAnyMethod();
        });
});

app.UseCors("AllowAll");
```

Use this only:
- While learning
- During development

---

## Product Model

```csharp
public class Product
{
    public int Id { get; set; }
    public string Name { get; set; }
    public decimal Price { get; set; }
}
```

---

## CRUD Controller Example

### Create Product (POST)
```csharp
[HttpPost]
public IActionResult Create(Product product)
{
    return Ok(product);
}
```

### Get Products (GET)
```csharp
[HttpGet]
public IActionResult GetAll()
{
    return Ok();
}


## React API Call Example

```javascript
import axios from "axios";

axios.get("http://localhost:5000/api/products")
  .then(res => console.log(res.data))
  .catch(err => console.log(err));
