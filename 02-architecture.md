gigShape-of-System Decision
For LaundryLink, we have decided to develop a web-based application using a three-tier architecture with a modular monolithic backend.

The system will consist of three main layers:

1. Presentation Layer: This is the user interface where students and laundry operators interact with the application.

2. Application Layer: This handles the main operations of the system, such as user registration, laundry service listings, booking management and order processing.  

3. Data Layer: This stores and manages information such as student details, operator information, laundry services, bookings and reviews.
 

 REASON
We chose this structure because LaundryLink is initially designed for students and laundry operators within Babcock University. A modular monolithic architecture will make development easier for our small team, simplify maintenance and allow us to add more features as the application grows.

 2. Database Decision and Hosting

We have decided to use PostgreSQL as the database management system and Supabase as our database hosting platform.

PostgreSQL is a relational database that allows information to be organized into related tables. This is suitable for LaundryLink because the system will manage different but connected information, including:

-Students
-Laundry operators
-Laundry services
-Bookings
-Payments
-Reviews and ratings

We chose PostgreSQL because it supports relationships between data, maintains data consistency and can handle the different information required by the application.

For hosting, we plan to use Supabase because it provides managed PostgreSQL database hosting. This will allow team members to access the database online without having to maintain a physical database server.

3. What to buy and what to build

To reduce development time and avoid unnecessary work, we will use existing services for some functions while developing the main features of LaundryLink ourselves.

What to buy or use existing services

-Supabase for database hosting and authentication services.
-A payment gateway such as Paystack if online payments are required.
-An existing email notification service for sending booking updates.
-Cloud storage for storing laundry service images.

What to build

-Student registration and login interface.
-Laundry service marketplace.
-Laundry operator dashboard.
-Laundry booking and order management system.
-Booking status and progress tracking.
-Student reviews and ratings.