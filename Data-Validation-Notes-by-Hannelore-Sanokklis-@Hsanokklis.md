[Original Page](https://github.com/Hsanokklis/2023-2024-Tech-journal/wiki/Client-and-Server-Side-Input-Validation#pre-lab-information) by @Hsanokklis 
* Notes are copied from this page for studying purposes only

***
# Client Input Validation:
Client input validation helps to ensure that the data submitted by the client matches the requirements set forth in the various form controls. It is an initial check before the data is sent to the server.

**Types of Data Validation:** 

`Data Type Check`
Confirms that the data entered has the correct data type. For example, a field might only accept numeric data.

`Code Check`
Ensures that a field is selected from a valid list of values or follows certain formatting rules. For example, it is easier to verify that a postal code is valid by checking it against a list of valid codes.

`Range Check`
Will verify whether input fata falls within a predefined range. For example, latitude and longitude are commonly used in geographic data. A latitude value should be between -90 and 90, while a longitude value must be between -180 and 180. Any values outside of this range are invalid.

`Format Check`
Checks for predefined format. For example, date columns are stored in a fixed format like "YYYY-MM-DD". Data validation procedure that ensures dates are in the proper format.

`Consistency Check`
A type of logical check that confirms the data's been entered in a logically consistent way. An example is checking if the delivery data is after the shipping date for a parcel.

`Uniqueness Check`
Some data IDs or e-mail addresses are unique by nature. A database should likely have unique entries on these fields. A uniqueness check ensures that an item is not entered multiple times into a database.

Links:
* https://developer.mozilla.org/en-US/docs/Learn/Forms/Form_validation
* https://developer.mozilla.org/en-US/docs/Learn/Forms/Form_validation

***
# Server Input Validation:
Data validated by the client still has the potential to be compromised before it gets to the server. Implementing server-side validation adds another layer of security as it checks the data that is being sent from the client.

Link: https://docs.unqork.io/Content/O-Security/O01-Application_Security/O01104-Server-Side_Validation.htm