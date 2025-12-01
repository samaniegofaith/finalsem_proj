Property Leasing System
This system is designed for managing rental properties, not only residential houses but also commercial spaces, land, venues, and resorts. The project allows users to view their properties by category, add new properties along with their details, process rental transactions, and monitor clients with upcoming dues within the next 30 days.
This system includes three main classes: Payment, Person, and Property. Each of these classes is organized into its own separate module or file. In those three modules, I specified the attributes of the three classes along with their inheritance, as well as the process of saving them into the database.

I have six UI files, and within those files, the user interfaces are implemented and connected to their corresponding functionalities.

1.	rentUI.py 
rentUI.py is a rental agreement creation page designed to generate new contracts between clients and properties through a form that selects a property from available listings and a client from the database, facilitates date range selection for the lease, chooses a payment method and frequency, automatically calculates the total amount based on rent and duration, and integrates with the database to save records after validating property availability.

2.	rentalsPageUI.py
rentalsPageUI.py is a rental management page used to view, search, filter, and manage all rental agreements via a table that displays each contract with its status, allows searching by client or property name, filtering by rental status, provides action buttons for viewing details or terminating a rental, automatically calculates statuses based on end dates, and enables termination by setting the end date to the current day.

3.	propertiesPageUI.py
The Properties Page (propertiesPageUI.py) is where you manage your entire property catalog, allowing you to filter listings by category like Commercial or Residential, view key details for each property on individual cards, search for specific ones, add new properties through a form, and delete properties—but only if they aren't currently rented—so you always see an accurate list of what is available for lease.

4.	clientPageUI.py
The Client Management Page (clientPageUI.py) is where you manage all client information, displaying a searchable table of client contacts, allowing you to add or edit clients through a dialog form, showing each client's current rental count, and using an underlying Client class to handle all data operations in an organized, object-oriented way.

5.	DuePayment.py
The Due Payments Tracker Page (DuePayment.py) is a dashboard that shows all rental payments scheduled within the next 30 days, automatically calculates each client's next payment date based on their lease start date, color-codes each row for urgency (red for less than a week, orange for less than two weeks, and yellow for the rest), and gets its data from the rental agreements created on the main rental page.

6.	SystemUI.py 
SystemUI.py acts as the main application window that creates and manages all the other UI pages like a container holding multiple drawers. When the program starts, SystemUI.py imports each page file and creates instances of them—ClientsPage, PropertiesPage, RentPage, RentalsPage, and DuePaymentsPage—then adds each one to a special container called QStackedWidget that can only show one page at a time. Each page is assigned a fixed position in this container: page 1 for clients, page 2 for properties, page 3 for rent, page 4 for rentals, and page 5 for due payments. When you click a button in the sidebar—like "Clients"—SystemUI.py tells the container to switch to that page's position and then calls that page's specific refresh function (like load_clients() for the Clients page) to update its data from the database. SystemUI.py essentially serves as the central hub that controls navigation between pages, ensures data is fresh when you visit them, and provides the common dark-themed interface that wraps around all the individual pages.




The remaining files and modules are located outside the UI directory.

1.	addProperty.py
The Add Property Page (addProperty.py) allows users to create new property listings through a comprehensive form that captures all key details—including the property's name, location, category, type, floor area, rent, and description. Users can upload property images, which are automatically saved to a dedicated property_images folder and previewed as a thumbnail before submission. The form features real-time validation to ensure all required fields are completed and numeric entries like rent and floor area are valid, and it also auto-calculates the yearly rent based on the entered monthly amount. Once validated, the property information is seamlessly saved into the SQLite database for use throughout the system.
This dialog is NOT directly connected to SystemUI.py—it's a helper component that's only called from within the Properties page when adding new properties. It's essentially a "popup form" that extends the functionality of the Properties management interface.

2.	LoginWindow.py
The LoginWindow.py creates a standalone login window that validates username and password combinations from a hardcoded dictionary, and when correct credentials are entered, it imports and launches the main SystemUI.py application window while closing the login screen itself, serving as the security gatekeeper for the entire property leasing system.

3.	main.py
main.py is the entry point and starter file that launches the entire Property Leasing System by first creating the Qt application instance, then displaying the LoginWindow, which—upon successful authentication—loads SystemUI.py that in turn creates and manages all the other UI pages (clientPageUI.py, propertiesPageUI.py, rentUI.py, rentalsPageUI.py, DuePayment.py) within its stacked widget container, connecting everything through a chain of window launches where LoginWindow gates access to SystemUI which orchestrates all the functional pages.

The files are in different directories to keep the project organized and maintainable, separating the user interface code (UI pages) from the business logic (classes like Client and Property) so they don't get mixed up, cause naming conflicts, or become difficult to manage as the application grows.
