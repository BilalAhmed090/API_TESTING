# API Testing Project

## Project Overview

This project was developed as part of the **Software Testing course**. It demonstrates practical REST API testing using C#, NUnit, and JSON Server.

The project focuses on testing API endpoints, validating responses, verifying HTTP status codes, and performing different API operations.

## Project Files

| File | Description |
|---|---|
| `Api_Testing.csproj` | C# project configuration |
| `db.json` | JSON database for API testing |
| `Get_Api.cs` | GET request testing |
| `Post_Api.cs` | POST request testing |
| `Put_Api.cs` | PUT request testing |
| `Patch_Api.cs` | PATCH request testing |
| `Delete_Api.cs` | DELETE request testing |

## Technologies Used

- C#
- NUnit
- REST API
- JSON Server
- Node.js and npm
- Visual Studio

## Prerequisites

Before running the project, make sure you have installed:

- Node.js and npm
- .NET SDK
- Visual Studio

## Installation and Setup

### Step 1: Clone or Download the Repository

Download the project and open the `Api_Testing` folder.

### Step 2: Install JSON Server

Open CMD or PowerShell and execute:

```bash
npm uninstall -g json-server
npm install -g json-server@0.17.4
```

### Step 3: Verify JSON Server Installation

```bash
json-server --version
```

### Step 4: Start JSON Server

Open CMD inside the project folder where `db.json` is located and run:

```bash
json-server --watch db.json --port 3000
```

The server will run at:

`http://localhost:3000`

**Note:** Keep the terminal running while executing the API tests.

## Running the Tests

1. Open `Api_Testing.csproj` in Visual Studio.
2. Restore the required NuGet packages.
3. Open Test Explorer.
4. Run the API testing test cases.
5. Review the test results.

## Project Demo Video

Watch the complete demonstration of the API Testing project, including code execution and test results:

<https://youtu.be/OsF0So9fmOI>

## HTTP Methods Covered

- **GET:** Retrieve data.
- **POST:** Create new records.
- **PUT:** Update existing records.
- **PATCH:** Modify specific fields.
- **DELETE:** Delete records.

---

**Course:** Software Testing

**Project:** API Testing

**Language:** C#

