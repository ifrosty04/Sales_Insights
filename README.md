# Sales Insights Dashboard

This project contains a Power BI dashboard for analyzing sales data. The data is provided as a MySQL database dump, which can be imported into a local or remote MySQL server.

## Project Overview

The goal of this project is to visualize and explore sales insights. The analysis is built using a MySQL database as the backend data source and Power BI for the front-end visualization.

## Technologies Used

* **Database:** MySQL
* **Visualization:** Microsoft Power BI Desktop

## Files in This Repository

* `Sales_insights.pbix`: The main Power BI project file. This file contains all the visuals, reports, data models, and DAX measures.
* `db_dump_version_2.sql`: A full MySQL database dump. It creates the `sales` database and all necessary tables and populates them with data.
* `README.md`: This setup and information file.

## Setup Instructions

To get the dashboard running on your local machine, follow these two main steps:

### 1. Database Setup (Importing the Data)

You must first import the SQL data into a running MySQL server.

1.  **Ensure MySQL is running:** You must have an instance of MySQL Server running on your machine (e.g., via MySQL Community Server, XAMPP, MAMP, or Docker).
2.  **Import the `.sql` dump:** You can use a database client like MySQL Workbench or the command line to import the data.

    **Using Command Line (Recommended):**
    Open your terminal or command prompt and navigate to the directory containing these files. Then, run the following command (you will be prompted for your MySQL root/admin password):

    ```bash
    mysql -u [your_username] -p < db_dump_version_2.sql
    ```
    *Replace `[your_username]` with your MySQL username (e.g., `root`).*

    This command will execute the script, create the `sales` database, create all the tables, and insert all the data.

### 2. Power BI Setup (Connecting the Dashboard)

After the database is set up, you need to connect your Power BI file to it.

1.  **Open the `.pbix` file:** Double-click `Sales_insights.pbix` to open it in Power BI Desktop.
2.  **Update Data Source:** When you first open the file, it will likely show an error because it can't find the original database server. You need to point it to *your* local server.
    * On the **Home** tab, click **Transform data**, then **Data source settings**.
    * You will see the old data source. Select it and click **Change Source...**.
    * In the dialog box, change the **Server** to `localhost`. The **Database** should remain `sales`.
    * Click **OK**.
3.  **Apply Changes:** Close the Data source settings window. Power BI may ask you to apply changes. Click **Apply changes**.
4.  **Refresh Data:** On the **Home** tab, click the **Refresh** button. Power BI will now connect to your `localhost` MySQL server, load the data, and all the visuals should populate.

You can now interact with the Sales Insights dashboard.