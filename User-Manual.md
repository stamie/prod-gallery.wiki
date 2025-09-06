# Free version

You can use a short code called [prod-gallery].

## Possible attributes

* id: unique identifier for the grid list
    * Example:
        * [prod-gallery id=’gallery1’]
* cat: slugs of product categories you want to filter by
    * Example:
        * [prod-gallery cat=’kategoria1 kategoria2 kategoria3’]
* order: whatever value you want to list by
    * Example:
        * [prod-gallery order=’name’]
* by: Whether you want to list in descending or ascending order, there can be two values:
    * asc: ascending
    * desc: descending
    * Example:
        * [prod-gallery order=’name’ by=’asc’]
* limit: Maximum number of products to list at once
    * Example:
        * [prod-gallery limit=’10’]
* page: If you specify a limit value, you can specify which "page" to display.
    * Example:
        * [prod-gallery limit=’10’ page=’3’]
            * Meaning: List of elements from element 21 to element 30.
        * [prod-gallery order=’name’ by=’desc’ limit=’10’ page=’3’]
            * Meaning: List of items from item 21 to item 30, sorted in descending order by product name.
