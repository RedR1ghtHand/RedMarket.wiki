# Database Scheme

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

