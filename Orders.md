<a name="page-top"></a>
# Database Schema

This is the SQL relational representation of **Minecraft trading orders**.

The goal here was to build a **two-step** order creation system where the user first selects an `Item Type` and all its related (applicable_to) data to make the “constructor” work.
For example, a user chooses a chestplate and then selects from all compatible `materials` and `enchantments`, sets a `price` and `quantity`, and finally places an order.

Each order represents a real in-game trade offer - linking:
- one item type (e.g., sword, chestplate)
- one optional material (e.g., iron, diamond)
- none/one or more enchantments (via the OrderEnchantment through table)
- and the user who created it

This structure keeps the system extremely flexible and future-proof:
- Want to add a new item type (like spear)? Just add it once - it automatically becomes available for all related `materials` and `enchantments`.
- Want to introduce a new material (tin, bronze)? Add it to the **Material** table and connect it to the relevant item types.
- Want to create an overpowered enchantment (*Fortune V, Sharpness X*)? Simply adjust `Enchantment.max_level` in the admin panel.

```mermaid
erDiagram
  USER {
    BIGINT id PK
    VARCHAR username
    VARCHAR mc_username
  }

  CATEGORY {
    BIGINT id PK
    VARCHAR name
  }

  ITEMTYPE {
    BIGINT id PK
    VARCHAR name
    BIGINT category_id FK
  }

  MATERIAL {
    BIGINT id PK
    VARCHAR name
  }

  ENCHANTMENT {
    BIGINT id PK
    VARCHAR name
    INTEGER max_level
  }

  ORDER {
    BIGINT id PK
    BIGINT item_type_id FK
    BIGINT material_id FK
    BIGINT created_by_id FK
    DECIMAL price
    INTEGER quantity
    DATETIME created_at
    DATETIME updated_at
    DATETIME deleted_at
  }

  ORDERENCHANTMENT {
    BIGINT id PK
    BIGINT order_id FK
    BIGINT enchantment_id FK
    INTEGER level
  }

  %% Relationships
  CATEGORY ||--o{ ITEMTYPE : "has many"
  ITEMTYPE }o--o{ MATERIAL : "applicable_to"
  ITEMTYPE }o--o{ ENCHANTMENT : "applicable_to"

  USER ||--o{ ORDER : "creates"
  ITEMTYPE ||--o{ ORDER : "is ordered as"
  MATERIAL ||--o{ ORDER : "optional"
  ORDER ||--o{ ORDERENCHANTMENT : "has enchantments"
  ENCHANTMENT ||--o{ ORDERENCHANTMENT : "applied to order"
```

***

> [!NOTE]  
> I am using `soft_delete` method instead of `Model.objects.filter(id=id).delete()`
> ```Python
> def soft_delete(self):
>     self.deleted_at = timezone.now()
>     self.save()
> ```
> This gives me preserve order history for future audit or rollback purposes. 

&nbsp;<br/>&nbsp;<br/>&nbsp;<br/>&nbsp;

# Views
Here I’ll walk you through all order-related views, methods, and mixins.
Currently, two apps use the order models: `app_order` and `app_account`.

The main purpose of the Order app is to provide detailed information about orders, main filter by item type (think of it as an “Item Type detail page”).
To make navigation easier, I’ve implemented a Search Panel, a JavaScript-powered autocomplete, and the Enriched Item Type Mixin, which work together to deliver a item browsing. 

## Search Panel
Handles the item type search logic and its frontend integration.

Includes:
- a text input with live filtering(`templates/market_sb.html`)
- a suggestion dropdown showing matching item types(`static/js/market_search_bar.js`)
- a dinamic clear (“×”) button to reset the input

I inject `window.itemTypes` from the Django view context. The JavaScript part picks up these elements, filters item types (including material aliases), and builds a clickable list that links directly to order detail pages. The mixin on the backend side(`app_order\mixins\enriched_item_type.py`) takes care of enriching item types with their related materials and passing this data as a JSON dict to the template. It’s reusable, clean, and makes sure the search has all the info it needs without extra db hits.

## Order Detail Page

***

|:arrow_left: Previous Page: [Minecraft Items](https://github.com/RedR1ghtHand/RedMarket/wiki/Minecraft-Items) |⬆️ <a href="#page-top">Back to top</a> |:arrow_right: Next Page: [Social Features](https://github.com/RedR1ghtHand/RedMarket/wiki)          
|-----------------------------|-----------------------------|-----------------------------|