**Date:** October 23rd 2023

**Time:** 4:15 PM - 5:30 PM

**Location:** FG building, Concordia SWG campus

**Attendees:**
- Keshan Kathiripilay
- Roberto Rodriguez (remotely)
- Carlo Aldabi
- Mohamed Sanoko
- Tahsin Islam

**Agenda:**
- Review of the current plan
- Discussion on Sprint 2 requirements
- Task implementation and improvisations 

**Meeting Summary:**
* Sidebar and login page are done
* Backend: 
   * Sessions are linked to ID
   * Implement search for properties
* Frontend:
   * Create home page with with search bar and small message  
   * Create signup/login page
       * Will have its own react component
       * Uses useState React library
* Databases:
   * Create one entire table for all users (brokers, renters, buyers and admin)
   * If necessary, create separate tables for from main table to differ users, using PRIMARY KEY ID
   * Aim to iterate through table with time complexity O(n)
   * Links ids from buyer, broker or renter to each property using FOREIGN KEY
   * Associate listings to users
   * Listings table:
       * has a unique ID
       * create relation using save/unsave columns for properties to buyers/renters
* Request to visit 
  * Broker wants to buy or sell property
       * Mortgage calculator
       * Time availabilities 
           * Use the concept of when2meet (Sun-Sat)
       * MUST be seen by the buyer
       * Request to visit **(1)**
           * Dropdown menus: one for day and one for time
           * If no availabilities are compatible, create textbox -> ask broker (sends message to broker) 
       * Or create chat between people **(2)**
       * Contact info **(3)**
           * Idea must be flushed out on its own (no guarantee if broker will respond)
    * Simpler alternative: use phone number 

* CRUD operations:
   * Broker
      * **Create:** user signup
      * **Read:** link database to backend
      * **Update:** 
          * Property 
              * Availabilities (depends on Carlo's or Keshan's method)
              * Price
              * Amenities/attributes
                  * Bedrooms
                  * Bathrooms
              * Type
                  * Condo
                  * Duplex
          * User info 
              * Name
              * Email
              * Password
          * ID NEVER CHANGES
      * **Delete:**
          * Delete account
          * Account settings
   * Properties
      * **Create:**
          * Sidebar has options to post listings
          * Plotting info
          * Front -> Back -> SQL
      * **Read:**
          * SQL -> Backend
      * **Update:**
          * Links back to the property section in **Broker**
      * **Delete:**
          * Pencil symbol
   * Have another meeting on Thursday 
   * Might use Figma for database design




            