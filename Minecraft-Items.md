# Database Schema
This is my SQL relational representation of Minecraft items and blocks.  
Such a structure gives me a lot of flexibility, which was my main goal — not just to create an `Item` model with 10–20 nullable fields, but to design it more like a **constructor for orders** (see later).  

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
(I’ve heard that in the new snapshot there will be a spear — so just add a `spear` type and all its related materials and/or enchantments, simple!).  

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
### 1. Config files  

I created four different configuration files — one for each model representing a Minecraft item.  
Each file contains a JSON-serialized structure of items, which will be inserted into the database to **populate** initial data.  

The insert scripts depend on each other and must run in a strict order:  
1. categories (no dependencies)  
2. item types (depend on categories)  
3. materials (depend on types)  
4. enchantments (depend on types)  

> [!IMPORTANT]
> The **web container** runs these scripts automatically with every reload/run in the correct order.  
> To add new items, simply add entries to the config files and restart the container.  
> config files: `RedMarket\config`; 
> script: `RedMarket\docker\python\setup.sh`

If you’re running locally:  
1. Stop the server  
2. Make sure you’ve applied migrations:  
   ```bash
   python manage.py migrate

3. Run the scripts:
   ```bash
   python manage.py runscript insert_categories_fromconfig
   python manage.py runscript insert_itemtypes_fromconfig
   python manage.py runscript insert_materials_fromconfig
   python manage.py runscript insert_enchantments_fromconfig