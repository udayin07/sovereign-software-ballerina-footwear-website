# sovereign-software-ballerina-footwear-website
Ballerina Footwear Business Management Website

A role-based web application for running a footwear business, covering staff operations and a customer-facing store. Group 13 ("Sovereign Software") major project, University of KwaZulu-Natal, 2026.

🔒 Source code is private (team and university project). Happy to walk through it in an interview.

- Screenshots
Dashboard
<img width="1902" height="908" alt="Dashboard" src="https://github.com/user-attachments/assets/ca1c8ad0-7bd1-4188-a8fc-663747a35197" />



View Orders
<img width="1897" height="907" alt="ViewOrders" src="https://github.com/user-attachments/assets/21cb2783-3f67-4663-8605-7be6e323e2f6" />

View Orders (Edit Orders)
<img width="1895" height="902" alt="ViewOrders_Edit" src="https://github.com/user-attachments/assets/cc73918c-0ac8-4674-901d-c3f42b4abe53" />


Inventory
<img width="1897" height="900" alt="Innventory" src="https://github.com/user-attachments/assets/5b76fdb1-eb60-4e46-a59f-294dbd29ea9e" />


Customer	Store
<img width="1645" height="795" alt="Customer Store" src="https://github.com/user-attachments/assets/42bef0bd-a3e1-43ef-abfe-87bef624e946" />

Waste Report 
<img width="1892" height="902" alt="Waste Report page" src="https://github.com/user-attachments/assets/ba8a6685-9f72-445d-b95e-d5880f044986" />

Waste Report PDF
<img width="1900" height="902" alt="WasteReport" src="https://github.com/user-attachments/assets/5bc663c8-95ea-4c33-9a79-36af45e93a26" />

Reporting Formats
<img width="1662" height="913" alt="Reporting tools" src="https://github.com/user-attachments/assets/951b8eed-101e-4552-aa09-7feecd9a4741" />




What it does
-Staff portal with role-based access: pages are restricted by access level
-Order management: create orders, order queue, record payments, and view orders by status (Processing, Completed, Cancelled, Refunded, Archived)
-Inventory, material bill and waste tracking, with stock and waste reports
-Customer store: registration, product browsing, cart, order history and account management
-Secure sign-in flows: login, emailed one-time codes and password reset
-PDF invoices for staff and customers
-Reporting and dashboards: financial, stock and waste reports with Power BI integration
Tech stack

Tech stack

ASP.NET Web Forms (.NET Framework) · C# · SQL Server · Azure App Service · SendGrid · PDFsharp/MigraDoc · Power BI · Git (one branch per team member)

My contribution

I built the View Orders and Waste Report modules, converting our earlier desktop (WinForms) Orders and Waste Report forms into the web application.

-View Orders: staff can filter, search, view order details and update an order's status.

-Waste Report: staff can filter by date range and see statistics on wasted inventory items and the resulting cost.

-Role-based access: both pages check the user's role, so only higher-access staff (Secretary, Stock Manager and Owner) can open them.

-Challenge solved: an issue with the SqlDataSource query was fixed by connecting to the database in code and writing the SQL queries manually.

-Result: I'm pleased with the clean, easy-to-use interface, and I learned to balance meeting the requirements with writing clear, efficient code.
  
