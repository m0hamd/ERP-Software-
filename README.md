My ERP System
Project Overview

This is a custom-built Enterprise Resource Planning (ERP) system developed from scratch. It is designed to manage core business processes, providing a centralized and integrated solution for various operational needs. The front-end is built with Blazor Server, leveraging the power of C# for a rich, interactive user interface, while the back-end data is securely managed by an Oracle Database.
Technologies Used

    Front-end: Blazor Server App

    Back-end: C#

    Database: Oracle Database

Prerequisites

Before you can run this application, you need to ensure you have the following installed on your machine:

    .NET SDK (latest version recommended)

    Oracle Database Client or the appropriate connection drivers.

    Visual Studio or another IDE capable of running .NET projects.

Setup & Configuration

Follow these steps to get the ERP system running locally.
1. Database Setup

    Connect to your Oracle Database instance.

    Execute the database creation scripts located in the Database/Scripts folder of this repository to set up the necessary tables and schema.

    Ensure the database user has the correct permissions.

2. Application Configuration

    Clone this repository to your local machine.

    Open the project in your preferred IDE (e.g., Visual Studio).

    Navigate to the appsettings.json file.

    Update the connection string with your specific Oracle Database details. It should look something like this:

    {
      "ConnectionStrings": {
        "OracleConnection": "Data Source=(DESCRIPTION=(ADDRESS=(PROTOCOL=TCP)(HOST=your_host)(PORT=your_port))(CONNECT_DATA=(SERVICE_NAME=your_service_name)));User Id=your_user;Password=your_password;"
      }
    }

    Save the changes.

How to Run the Application

Once the database and application are configured, you can run the project.

    Open a terminal or command prompt in the root directory of the project.

    Run the following command:

    dotnet run

    The application will start, and you will see a URL in the console (e.g., http://localhost:5000). Open this URL in your web browser to access the ERP system.

Alternatively, you can run the project directly from Visual Studio by pressing F5 or clicking the "Run" button.
Features & Modules

This ERP system includes a variety of modules to support different business functions.

    Financials: Manage accounts payable, accounts receivable, and general ledger.

    Inventory: Track stock levels, manage orders, and monitor warehouse activity.

    Human Resources: Employee data, payroll, and time management.

    Sales & CRM: Customer relationship management and sales order processing.

Contributing

This is a personal project, but if you have suggestions or want to contribute, feel free to open an issue or reach out.
Contact

For any questions, please contact [mohamed abdo albareye] at [mohamed09616@gmai.com].
