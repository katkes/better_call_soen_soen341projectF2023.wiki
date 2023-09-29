# Broker

* Broker shall request property visit through a from on the website and receive confirmation when property visit request is processed and delivered to posting's user (seller/landlord).

* Broker shall create property listing with information about the property.

* Broker shall edit and/or remove property listing upon need.

* Broker shall receive offers made on posting by other user.

* Broker shall submit offers to properties and receive confirmation when request is processed by server and received by posting's user.

* Broker submits offer on posting and shall receive confirmation when offer is processed by server and delivered to posting's user (seller/landlord).

* Broker shall receive offers made on postings they created.

* Broker shall search through all the postings available on the site's database and filter through them based on size, price (a range from max to min), location, number of bedrooms (X rooms or more), number of toilettes, amenities available(air conditioning, fireplace, pool, patio, Wi-Fi and more details to be determined later ), type of property, the filter must update dynamically within 2 seconds, the search may update dynamically but shall have a process time of no more than a second.

* Broker shall have access to a reschedule visit option allowing them to request an updated visit time, this shall be received by posting's user.

# Homebuyer

**Backend:**

1. **Search for the property**
   - a. Implement the logic to process user-entered specifications (location, size, etc.) and return a list of relevant properties.
   - b. Handle filter changes and apply them to the existing list of properties, returning an updated list.

2. **Request a visit to a property**
   - a. Implement the functionality to handle visitation requests, including storing the request details and notifying the relevant parties.
   - b. Send confirmation notifications for visitation requests.

3. **Search for brokers**
   - a. Implement the logic to retrieve and display a list of registered brokers.
   - b. Retrieve and display properties associated with a selected broker.

**Frontend:**

1. **Search for the property**
   - Create the user interface for entering property specifications and applying filters.
   - Display the list of relevant properties based on the user's specifications.

2. **Save favorites**
   - Create a user interface for favouriting and saving properties.
   - Create a section for viewing favourited properties.

3. **Request a visit to a property**
   - Design the UI for viewing a property and requesting a visit.
   - Display confirmation messages for successful visitation requests.

4. **Search for brokers**
   - Design the UI for searching and viewing registered brokers.
   - Display the list of properties associated with a selected broker.

5. **Mortgage Calculator**
   - Design the UI for entering income and accessing the mortgage calculator.
   - Display the estimated monthly payments based on the user-entered loan amount and interest rate.

**Database:**

1. **Property Data**
   - Store information about properties, including location, size, amenities, etc.

2. **User Data**
   - Store user information, including favourited properties and visitation requests.

3. **Broker Data**
   - Store information about registered brokers, including their associated properties.

4. **Visitation Requests**
   - Store details of visitation requests, including property details, user information, and confirmation status.

5. **Mortgage Calculator Data**
   - Store user-entered income, loan amount, and interest rate for calculating monthly payments.

# Renter

**Backend:**

1. **Search for the property**
   - a. Implement the logic to process user-entered specifications (location, size, etc.) and return a list of relevant properties.
   - b. Handle filter changes and apply them to the existing list of properties, returning an updated list.

2. **Request a visit to a property**
   - a. Implement the functionality to handle visitation requests, including storing the request details and notifying the relevant parties.
   - b. Send confirmation notifications for visitation requests.

3. **Search for brokers**
   - a. Implement the logic to retrieve and display a list of registered brokers.
   - b. Retrieve and display properties associated with a selected broker.

**Frontend:**

1. **Search for the property**
   - Create the user interface for entering property specifications and applying filters.
   - Display the list of relevant properties based on the user's specifications.

2. **Save favorites**
   - Create a user interface for favouriting and saving properties.
   - Create a section for viewing favourited properties.

3. **Request a visit to a property**
   - Design the UI for viewing a property and requesting a visit.
   - Display confirmation messages for successful visitation requests.

4. **Search for brokers**
   - Design the UI for searching and viewing registered brokers.
   - Display the list of properties associated with a selected broker.


**Database:**

1. **Property Data**
   - Store information about properties, including location, size, amenities, etc.

2. **User Data**
   - Store user information, including favourited properties and visitation requests.

3. **Broker Data**
   - Store information about registered brokers, including their associated properties.

4. **Visitation Requests**
   - Store details of visitation requests, including property details, user information, and confirmation status.


