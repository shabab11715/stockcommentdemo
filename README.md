# Stock Comment Demo

This is a simple .NET demo project I made to practice.  
It is an API where you can add stocks and write comments for them.  
The goal of this project is to learn how to build and manage data with ASP.NET Core.

---

## Features
- Add new stocks
- View list of stocks
- Add comments to a stock
- Basic structure for learning APIs
- Built-in Swagger UI for easy testing

---

## How to Run

Follow these steps to run the project:

### Step 1: Clone the repository
```bash
git clone https://github.com/shabab11715/stockcommentdemo.git
```

### Step 2: Go into the project folder
```bash
cd stockcommentdemo
```
### Step 3: Restore dependencies (only needed the first time)
```bash
dotnet restore
```
### Step 4: Set up the database
This project uses SQL Server with Entity Framework Core.

If migrations already exist, run:
```bash
dotnet ef database update
```

If there are no migrations yet, create one and update:
```bash
dotnet ef migrations add InitialCreate
dotnet ef database update
```

This will create the database using the connection string in appsettings.json.

### Step 5: Run the API

Normal run:
```bash
dotnet run
```
Run with auto-reload on changes (recommended while developing):
```bash
dotnet watch run
```
### Step 6: Open Swagger in your browser
```bash
https://localhost:5001/swagger
```
(or the port shown in your console)

Swagger will show you all available endpoints and let you test them directly without Postman.

Notes
- This is a beginner demo, not a production app.
- Built using ASP.NET Core Web API.
- Swagger is included for API documentation and testing.
- Database setup is required before running the API.