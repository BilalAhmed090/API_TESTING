# API Testing Project

This project was developed as part of the Software Testing course. It demonstrates API testing using C# and NUnit, covering GET, POST, PUT, PATCH, and DELETE requests.

## Project Files

- `Api_Testing.csproj` – C# project configuration.
- `db.json` – JSON database used by JSON Server.
- `Get_Api.cs` – GET API testing.
- `Post_Api.cs` – POST API testing.
- `Put_Api.cs` – PUT API testing.
- `Patch_Api.cs` – PATCH API testing.
- `Delete_Api.cs` – DELETE API testing.

## Prerequisites

- Node.js and npm
- .NET SDK
- Visual Studio
- JSON Server

## Setup Instructions

### Step 1: Download the Project

Download or clone this repository and open the project folder named `Api_Testing`.

### Step 2: Install JSON Server

Open CMD or PowerShell and run the following commands:

```bash
npm uninstall -g json-server
npm install -g json-server@0.17.4
```

### Step 3: Verify Installation

```bash
json-server --version
```

### Step 4: Start the JSON Server

Open CMD inside the project folder where `db.json` is located and execute:

```bash
json-server --watch db.json --port 3000
```

The JSON Server will start at:

`http://localhost:3000`

Keep this terminal running while executing the API tests.

### Step 5: Run API Tests

Open `Api_Testing.csproj` in Visual Studio, restore the required NuGet packages, and run the tests using Test Explorer.

## Technologies Used

- C#
- .NET
- NUnit
- JSON Server
- REST API
- Visual Studio

## Course

Software Testing
