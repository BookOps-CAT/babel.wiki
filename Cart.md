# Edit Cart
![Edit Cart](https://github.com/BookOps-CAT/babel/blob/main/docs/img/CartSearch.png)

### Within the cart there are options to view, add, edit, or remove individual records from the cart. 
* View the bibliographic information from the spreadsheet for that item, `more` tab contains vendor supplied summaries if available. 
* Once funds are applied to the cart the widget will keep a tally of funds
* Change language, vendor, audience, material, PO, order#, bib#, wlo#, and add order notes and comments for the entire cart
* Globally set the distribution for the cart and apply a grid to the entire cart
* Edit language, vendor, audience, material, PO, order#, bib#, wlo#, and add order notes and comments, and modify grid distribution for an individual title in the cart
* Add additional individual title to cart

![Add Title](https://github.com/BookOps-CAT/babel/blob/main/docs/img/AddTitle.png)
* Edit resource, brings up an interface to change bibliographic information and price for an individual title in the cart 

![Edit title](https://github.com/BookOps-CAT/babel/blob/main/docs/img/editResource.png)
* Add Distribution 

Apply additional distribution grids to selected titles in cart
![](https://github.com/BookOps-CAT/babel/blob/main/docs/img/ApplyDist.png)

## Search Sierra
The `search sierra` functionality allows to quickly query BPL and NYPL catalogs to find any matching records (duplicates) for orders in the current cart.
The feature uses ISBNs and UPCs numbers if present on a resource to query BPL and NYPL middleware. The results of the search are displayed as small color coded icons next to resource title:

![](https://github.com/BookOps-CAT/babel/blob/main/docs/img/searchResults.png)

Additionally, the application provides means to lookup item records attached to exisitng in Sierra record by double clicking on the duplicate in Sierra icon:

![](https://github.com/BookOps-CAT/babel/blob/main/docs/img/dup-results.png)

## Search Cart
The cart search functionality allows to search within the current cart for ISBN, UPC, WLO#, Order#, Bib#, Other#, Title or Author.
Additionally it provides means to filter cart resources to see only orders that were identified as duplicates (must run prior `search sierra` function) or have a location that is temporarily closed. A user can navigate to given order by simply double clicking on the results lists. For tools to globally remove duplicates or temp locations, see `cart validation` section. 

![](https://github.com/BookOps-CAT/babel/blob/main/docs/img/dup-search.png)

## Tabulate Cart
* View a Cart Summary of the number of titles, copies, and dollar amount allocated to each location in the cart
![](https://github.com/BookOps-CAT/babel/blob/main/docs/img/tabCart.png)
* Delete removes an individual title from the cart

## Validate Cart
The validation function allows to quickly identify any critical issues with order data: such as incomplete location codes, missing fund codes, a presence of temporarily closed location, any duplicates, etc. While some of the issues may require fixing of individual orders, other may be solved using its automatic removal tools. Please note three buttons on the bottom of the validation report:
+ `rm closed` allows to automatically remove from orders locations that are temporarily closed
+ `rm cat dup` allows to remove from the cart titles identified to have duplicate in the catalog
+ `rm cart dup` allows to remove from the cart titles identified as previously ordered

Under certain circumstances validation errors can be ignored and the application will still produce MARC21 records with provided data. The validation function serves as a warning to users that some data may be missing.

![](https://github.com/BookOps-CAT/babel/blob/main/docs/img/validation-results.png)

## Edit cart buttons
* Add an additional title to the cart

![](https://github.com/BookOps-CAT/babel/blob/main/docs/img/addtocart.png)
* Edit the name of the cart

![](https://github.com/BookOps-CAT/babel/blob/main/docs/img/edit.png)
* Save progress working on the cart

![](https://github.com/BookOps-CAT/babel/blob/main/docs/img/save.png)
* Add an additional distribution or combine distributions to selected titles in cart

![](https://github.com/BookOps-CAT/babel/blob/main/docs/img/addDist.png)
* Apply funds to the entire cart

![](https://github.com/BookOps-CAT/babel/blob/main/docs/img/applyfunds.png)
* Validate cart

![](https://github.com/BookOps-CAT/babel/blob/main/docs/img/validateCart.png)
* Copy the data from the entire cart

![](https://github.com/BookOps-CAT/babel/blob/main/docs/img/copycart.png)
* Delete the cart 

![](https://github.com/BookOps-CAT/babel/blob/main/docs/img/delete.png)
* Search Sierra 

![](https://github.com/BookOps-CAT/babel/blob/main/docs/img/searchsierra.png)
* Tabulate Cart

![](https://github.com/BookOps-CAT/babel/blob/main/docs/img/tabulate.png)
* Go to Help pages

![](https://github.com/BookOps-CAT/babel/blob/main/docs/img/information.png)

***
[Main](https://github.com/BookOps-CAT/babel/wiki/BABEL-2-MAIN) |
[Options](https://github.com/BookOps-CAT/babel/wiki/Button-Options) |
[Carts](https://github.com/BookOps-CAT/babel/wiki/Carts) |
[Funds](https://github.com/BookOps-CAT/babel/wiki/Funds) |
[Grids](https://github.com/BookOps-CAT/babel/wiki/Grids) |
[Import](https://github.com/BookOps-CAT/babel/wiki/Import) |
[Search](https://github.com/BookOps-CAT/babel/wiki/Search) |
[Reports](https://github.com/BookOps-CAT/babel/wiki/Reports) |
[Settings](https://github.com/BookOps-CAT/babel/wiki/Settings) |
[Tables](https://github.com/BookOps-CAT/babel/wiki/Tables)  
