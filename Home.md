Welcome to the coupondunia_api wiki!

# Coupondunia API
This API gives to recent offers from all popular e-commerce websites.

### How to use the source code
Import the coupondunia file and pass the website name as params to the search_page function.<br>
`from coupondunia import search_page`<br>
`print search_page('olacabs')`

### How to directly use the API 
This API is available on heroku at https://tranquil-brook-4951.herokuapp.com.<br>
This can be used directly by just passing search parameters.<br>
Example - https://tranquil-brook-4951.herokuapp.com/search?search=olacabs <br>

{<br>
  "data": [<br>
    {<br>
      "coupon_code": "EKNJ56", <br>
      "offer_description": "Get Rs. 100 off on your first Ola Cab ride booked using the Ola Cab mobile <br>application. Offer valid for new users only. Apply coupon code (referral code) during sign up.", <br>
      "offer_title": "Rs. 100 Off on Your First Ride (New Users, Mobile App)"<br>
    }, <br>
    {<br>
      "coupon_code": "", <br>
      "offer_description": "Book an auto with your Ola App and earn 100 Ola Money on your first auto ride.<br> Offer is available on app only. Offer is available in Bangalore, Chennai, Pune, Delhi, Hyderabad, <br>Ahmedabad. Additional details on the landing page. Offer is currently available on Android and iPhone platforms only.", <br>
      "offer_title": "Earn 100 Ola Money on Your First Auto Ride (App Only)"<br>
    }, <br>
    {<br>
      "coupon_code": "CSK2020", <br>
      "offer_description": "Get 20% off on your first two cab rides booked via the Ola mobile app. Offer<br> is valid for new users only booked through Ola App. Customers should not have any referral Ola <br>money in their account. Apply coupon on the first ride. On the second ride, the Coupon will be auto-<br>applied. Offer is not applicable on kaali peeli or auto rides. Offer is valid only on the match day.",<br> 
      "offer_title": "20% Off on App Rides (New Users, Chennai)"<br>
    }, <br>
    {<br>
      "coupon_code": "MI2020", <br>
      "offer_description": "Get 20% off on your first two cab rides booked via the Ola mobile app. Offer <br>is valid for new users only booked through Ola App. Customers should not have any referral Ola money <br>in their account. Apply coupon on the first ride. On the second ride, the Coupon will be auto-applied.<br> Offer is not applicable on kaali peeli or auto rides. Offer is valid only on the match day.", <br>
      "offer_title": "20% Off on App Rides (New Users, Mumbai)"<br>
    }, <br>
  ], <br>
  "status": true<br>
}<br>

The following are the possible outputs.<br>
- It returns status as false if some error occurs.<br>
- It returns status as true but data is blank in case of no offers present or website name not found. <br>
- It returns status as true and data as a list of dictionaries if offers are found for the website.

In case of offers found, data is a list of dictionaries with the following keys.<br>
- coupon_code - name of the coupon.(Note it can be blank if no coupon code name or applicable to all users.)
- offer_title - name or short description of the title of the offer.
- offer_description - details about the offer.

### Happy Coding :)
For any help on this mail me at [ajitkumarjsr15@gmail.com]