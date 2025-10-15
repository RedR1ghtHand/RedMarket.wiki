<a name="page-top"></a>
# Database Schema
This is my SQL relational representation of Minecraft items and blocks.  
Such a structure gives me a lot of flexibility, which was my main goal - not just to create an `Item` model with 10–20 nullable fields, but to design it more like a **constructor for orders** (see later).  

Long story short:  
I don’t want to create 10 entries for every type of armor piece and its material variations.  
For example, there are:  
- helmet  
- chestplate  
- boots  
- leggings  

Each of them can have 5 different materials (gold, iron, chainmail, diamond, netherite).  

That’s **4 × 5 = 20 items** already.  
And if we multiply each armor piece by every related enchantment, that quickly becomes **100+ different variations**.  

Now imagine if the administrator wants to add a new material, a new enchantment, or even a completely new type.  
(I’ve heard that in the new snapshot there will be a spear - so just add a `spear` type and all its related materials and/or enchantments, simple!).  

This structure makes adding or changing enchantments, materials, and relations straightforward. 

```mermaid
erDiagram
  CATEGORY {
    bigint id
    varchar name
    varchar slug
    text description
  }

  ITEMTYPE {
    bigint id
    varchar name
    varchar slug
    text description
    bigint category_id
  }

  MATERIAL {
    bigint id
    varchar name
    varchar slug
    text icon_path
    text description
  }

  ENCHANTMENT {
    bigint id
    varchar name
    text description
    int max_level
  }

  CATEGORY ||--o{ ITEMTYPE : has_many
  ITEMTYPE }o--o{ MATERIAL : applicable_to
  ITEMTYPE }o--o{ ENCHANTMENT : applicable_to

```

### Category
> Represents broad groups of items, such as **armor**, **weapons**, **tools**, etc.  
> Each `Category` can contain multiple `ItemType`s.

### ItemType
> Represents a specific type of item inside a category.  
> Examples: `sword`, `bow`, `pickaxe`, `helmet`.  
> An `ItemType` belongs to one `Category` and can have many `Materials` and `Enchantments` associated.

### Material
> Represents the material composition of items.  
> Examples: `iron`, `diamond`, `oak`, `netherite`.  
> Materials can be applied to multiple `ItemType`s through a many-to-many relationship.

### Enchantment
> Represents magical or special properties that can be applied to items.  
> Examples: `sharpness`, `protection`, `fortune`.  
> Enchantments can be applied to multiple `ItemType`s through a many-to-many relationship.

### Relationships
- **Category → ItemType**: One-to-Many (a category has many item types).
- **ItemType ↔ Material**: Many-to-Many (an item type can use many materials, and a material can apply to many item types).
- **ItemType ↔ Enchantment**: Many-to-Many (an item type can have many enchantments, and an enchantment can apply to many item types).

---

&nbsp;<br/>&nbsp;<br/>&nbsp;<br/>&nbsp;

# How to add "Items"

## 1. Config files  

I created four different configuration files - one for each model representing a Minecraft item.  
Each file contains a JSON-serialized structure of items, which will be inserted into the database to **populate** initial data.  

> [!IMPORTANT]
> The insert scripts depend on each other and must run in a strict order:  
> 1. categories (no dependencies)  
> 2. item types (depend on categories)  
> 3. materials (depend on types)  
> 4. enchantments (depend on types)  

> [!NOTE]
> The **web container** runs these scripts automatically with every reload/run in the correct order.  
> To add new items, simply add entries to the config files and restart the container.  
> config files: `RedMarket\config\*`; 
> bash script: `RedMarket\docker\python\setup.sh`

<a name="add-items"></a>
### Steps
 1. Stop the server  
 2. Make sure you’ve applied migrations:  
     ```bash
     python manage.py migrate
 3. Make changes in config files. Example:  
     In **Minecraft 1.21.9**, Mojang added several new copper-based items:
     - `full set of armor`
     - `full set of tools`
     - `horse armor`, `chest`, `nugget`, etc.

     Let’s add **copper** to `RedMarket/config/item_materials.json`:
     ```Json
     {
       "name": "copper",
       "description": "It seems to be a useful metal, smells terrible tho.",
       "applicable_to": [
         "sword",
         "axe",
         "pickaxe",
         "shovel",
         "hoe",
         "helmet",
         "chestplate",
         "leggings",
         "boots",
         "horse armor"
       ]
     },
     ```

     What else can we do? - A lot!
     > Let’s imagine we have a mod or plugin(like **ItemsAdder**) that allows us to add new custom items and blocks.  
     > For example, we could create a new material - **Tin** - and create an entire set of *Tin tools*! 
     ```Json
     {
       "name": "tin",
       "description": "Gray. Soft. Custom added.",
       "applicable_to": [
         "sword",
         "axe",
         "pickaxe",
         "shovel",
         "hoe",
       ]
     },
     ```

     And finally we can add a set of *bronze armor*!
     ```Json
     {
       "name": "bronze",
       "description": "Copper:Tin - 3:1",
       "applicable_to": [
         "helmet",
         "chestplate",
         "leggings",
         "boots",
         "horse armor"
       ]
     },
     ```

     Adding new **item types**.  
     Let's add a Spear(Mounts of Mayhem unpcoming update)
     > We already have a suitable category for this item `"name": "weapons"`, but we can add a new one simply here `RedMarket\config\item_categories.json`
     ```Python
     "weapons": [
       {"name": "sword", "description": "A melee weapon used for attacking."},
       ...
       {"name": "mace", "description": "Thor?."},
       {"name": "spear", "description": "AI generated descrition to show how cool this weapon is"} #<- here is goes
     ],
     ```

     Linking materials and enchantments  
     In files `item_materials.json`, `item_enchantments.json`:
     ```Python
     "applicable_to": [ # <- add related item types here
       "sword", 
       ...
       ...
       "horse armor",
       "spear" #<- here is goes
     ]
     ```

 4. Run the scripts:
     ```bash
     python manage.py runscript insert_categories_fromconfig
     python manage.py runscript insert_itemtypes_fromconfig
     python manage.py runscript insert_materials_fromconfig
     python manage.py runscript insert_enchantments_fromconfig
     ```
 5. Run/restart the server.

***

## 2. Django Admin

You can manage items via the **Django Admin panel**.  
It provides full model control, a clean interface, and reliability.  

> [!IMPORTANT]
> I also recommend using the admin panel for **editing** existing **categories, item types, materials, or enchantments** - since the insert scripts were      designed only for adding new entries(they don’t include any versioning or change-detection logic). <a href="#edit-items">Editing Items</a>

### Steps
<a name="create-superuser"></a>
1. **Create a superuser (admin)**  
   - **Docker (web container)**:  
     ```bash
     poetry run python manage.py createsuperuser
     ```  
     Then follow the prompts and enter the required data.  
   - **Running locally (directly)**:  
     Activate your virtual environment and run:  
     ```bash
     python manage.py createsuperuser
     ```

2. **Access the admin panel**  
   Open [http://localhost:8000/admin](http://localhost:8000/admin) and login using your superuser credentials.

3. Let's add a few new materials and a Spear:
> We can add or change any item related model
<img width="615" height="231" alt="image" src="https://github.com/user-attachments/assets/48a29055-5961-4baa-a9da-736eb806e5b4" />

***

> `slug` fills automatically; `icon` is optional and can be added later.
<img width="919" height="265" alt="image" src="https://github.com/user-attachments/assets/5986c780-15ba-4f7a-b324-02ffe598436a" />

***

> `applicable_to` shows all type entries  
> You can also add a new item type directly from this view by clicking the green `+` button.
<img width="1294" height="400" alt="image" src="https://github.com/user-attachments/assets/d35d39b4-3933-4106-89f2-43bf6485c4d8" />


No breakdown here - the interface is pretty simple and intuitive. 

***

&nbsp;<br/>&nbsp;<br/>&nbsp;<br/>&nbsp;

<a name="edit-items"></a>
# Editing "Items"

## 1. Django Admin

As mentioned earlier, I recommend editing existing entries such as types, materials, enchantments, and categories via the **Django Admin panel**. The functionality is the same as when adding new items - you can change titles, update or add icons, modify enchantment data like `max_level` (yep, you can make *Fortune V* for those epic pickaxes), and adjust any existing `applicable_to` fields.  

For setup instructions, see how to <a href="#create-superuser">create a superuser</a>.


***

|:arrow_left: Previous Page: [Welcome](https://github.com/RedR1ghtHand/RedMarket/wiki) |⬆️ <a href="#page-top">Back to top</a> |:arrow_right: Next Page: [Orders](https://github.com/RedR1ghtHand/RedMarket/wiki)          
|-----------------------------|-----------------------------|-----------------------------|