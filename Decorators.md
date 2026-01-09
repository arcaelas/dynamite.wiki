# Decorator Reference

Complete reference for all decorators available in @arcaelas/dynamite.

---

## Index Decorators

### @PrimaryKey()

Defines the partition key (primary key) for the table.

```typescript
class User extends Table<User> {
  @PrimaryKey()
  declare id: string;
}
```

**Requirements:**
- Every table must have exactly one `@PrimaryKey()`
- Cannot be undefined or null

---

### @Index(name?: string)

Defines a Global Secondary Index (GSI) partition key.

```typescript
class User extends Table<User> {
  @PrimaryKey()
  declare id: string;

  @Index("email-index")
  declare email: string;
}
```

**Parameters:**
- `name` (optional): Index name, defaults to `{attribute}-index`

---

### @IndexSort(indexName?: string)

Defines a sort key for a GSI.

```typescript
class Order extends Table<Order> {
  @PrimaryKey()
  declare id: string;

  @Index("user-orders")
  declare user_id: string;

  @IndexSort("user-orders")
  declare created_at: string;
}
```

---

## Data Decorators

### @Default(value | fn)

Provides a default value when field is not specified during creation.

```typescript
class User extends Table<User> {
  // Static default
  @Default("customer")
  declare role: CreationOptional<string>;

  // Dynamic default (function)
  @Default(() => crypto.randomUUID())
  declare id: CreationOptional<string>;

  // Date default
  @Default(() => new Date().toISOString())
  declare registered_at: CreationOptional<string>;
}
```

**Parameters:**
- `value`: Static value or function returning a value
- Function is called every time a new instance is created

---

### @Mutate(fn)

Transforms the value before saving to database.

```typescript
class User extends Table<User> {
  // Trim whitespace
  @Mutate((value) => (value as string).trim())
  declare name: string;

  // Lowercase email
  @Mutate((value) => (value as string).toLowerCase())
  declare email: string;

  // Round number
  @Mutate((value) => Math.round(value as number))
  declare age: number;
}
```

**Execution order:** `@Mutate` → `@Validate` → Save

---

### @Validate(fn)

Validates the value before saving. Returns `true` or error message string.

```typescript
class User extends Table<User> {
  // Length validation
  @Validate((value) => (value as string).length >= 3 || "Name must be at least 3 characters")
  declare name: string;

  // Email validation
  @Validate((value) => /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value as string) || "Invalid email format")
  declare email: string;

  // Range validation
  @Validate((value) => (value as number) >= 0 && (value as number) <= 120 || "Age must be 0-120")
  declare age: number;

  // Enum validation
  @Validate((value) => ["pending", "active", "suspended"].includes(value as string) || "Invalid status")
  declare status: string;
}
```

**Return values:**
- `true`: Validation passes
- `string`: Validation fails, string is the error message

---

### @Serialize(fromDB, toDB)

Bidirectional transformation for reading from and writing to database.

```typescript
class User extends Table<User> {
  // Store as string, expose as Date
  @Serialize(
    (value) => new Date(value as string),  // From DB
    (value) => (value as Date).toISOString() // To DB
  )
  declare birth_date: Date;

  // Store as JSON string, expose as object
  @Serialize(
    (value) => JSON.parse(value as string),  // From DB
    (value) => JSON.stringify(value)         // To DB
  )
  declare metadata: Record<string, any>;
}

// Usage
const user = await User.create({
  birth_date: new Date("1990-01-01"),
  metadata: { plan: "premium", credits: 100 }
});

console.log(user.birth_date); // Date object
console.log(typeof user.birth_date); // "object"

// In DynamoDB:
// birth_date: "1990-01-01T00:00:00.000Z"
// metadata: "{\"plan\":\"premium\",\"credits\":100}"
```

---

### @NotNull()

Ensures the field cannot be null or undefined.

```typescript
class User extends Table<User> {
  @NotNull()
  declare name: string;

  @NotNull()
  declare email: string;
}

// This will throw an error
await User.create({ name: "John" }); // Error: email is required
```

---

### @Name(customName)

Specifies a custom column name in DynamoDB.

```typescript
class User extends Table<User> {
  @PrimaryKey()
  @Name("user_id")
  declare id: string;

  @Name("full_name")
  declare name: string;
}

// In your code: user.name
// In DynamoDB: full_name
```

---

### @Column(options)

Advanced column configuration.

```typescript
class User extends Table<User> {
  @Column({
    name: "custom_name",
    default: "value",
    validate: (v) => v.length > 0,
    mutate: (v) => v.trim()
  })
  declare field: string;
}
```

---

## Timestamp Decorators

### @CreatedAt()

Automatically sets the current timestamp when record is created.

```typescript
class User extends Table<User> {
  @PrimaryKey()
  declare id: string;

  @CreatedAt()
  declare created_at: CreationOptional<string>;
}

const user = await User.create({ id: "123" });
console.log(user.created_at); // "2024-01-15T10:30:00.000Z"
```

**Notes:**
- Only set once during creation
- Never updated on subsequent saves
- Uses ISO 8601 format

---

### @UpdatedAt()

Automatically updates timestamp on every save.

```typescript
class User extends Table<User> {
  @PrimaryKey()
  declare id: string;

  @UpdatedAt()
  declare updated_at: CreationOptional<string>;
}

const user = await User.create({ id: "123" });
console.log(user.updated_at); // "2024-01-15T10:30:00.000Z"

user.name = "Updated";
await user.save();
console.log(user.updated_at); // "2024-01-15T10:35:00.000Z"
```

---

### @DeleteAt()

Enables soft deletes by setting a timestamp instead of actually deleting.

```typescript
class Post extends Table<Post> {
  @PrimaryKey()
  declare id: string;

  @DeleteAt()
  declare deleted_at: CreationOptional<string | null>;
}

// Soft delete
await post.destroy(); // Sets deleted_at

// Query excluding soft-deleted
const posts = await Post.where({}); // deleted_at IS NULL

// Query including soft-deleted
const all_posts = await Post.withTrashed({});

// Query only soft-deleted
const trashed = await Post.onlyTrashed({});

// Force hard delete
await post.forceDestroy();
```

---

## Relationship Decorators

### @HasMany(model, foreignKey, localKey?)

Defines a one-to-many relationship.

```typescript
class User extends Table<User> {
  @PrimaryKey()
  declare id: string;

  @HasMany(() => Post, "user_id", "id")
  declare posts: NonAttribute<Post[]>;
}

class Post extends Table<Post> {
  @PrimaryKey()
  declare id: string;

  declare user_id: string;
}

// Load with relations
const user = await User.first({ id: "123" }, { include: { posts: true } });
console.log(user.posts); // Post[]
```

**Parameters:**
- `model`: Target model class (use arrow function for circular references)
- `foreignKey`: Foreign key in target model
- `localKey`: Local key (defaults to primary key)

---

### @HasOne(model, foreignKey, localKey?)

Defines a one-to-one relationship.

```typescript
class User extends Table<User> {
  @PrimaryKey()
  declare id: string;

  @HasOne(() => Profile, "user_id", "id")
  declare profile: NonAttribute<Profile | null>;
}

const user = await User.first({ id: "123" }, { include: { profile: true } });
console.log(user.profile); // Profile | null
```

---

### @BelongsTo(model, localKey, foreignKey?)

Defines a many-to-one relationship.

```typescript
class Post extends Table<Post> {
  @PrimaryKey()
  declare id: string;

  declare user_id: string;

  @BelongsTo(() => User, "user_id", "id")
  declare user: NonAttribute<User | null>;
}

const post = await Post.first({ id: "456" }, { include: { user: true } });
console.log(post.user); // User | null
```

---

### @ManyToMany(model, pivotTable, foreignKey, relatedKey, localKey?, relatedPK?)

Defines a many-to-many relationship with pivot table.

```typescript
class User extends Table<User> {
  @PrimaryKey()
  declare id: string;

  @ManyToMany(() => Role, "user_roles", "user_id", "role_id")
  declare roles: NonAttribute<Role[]>;
}

class Role extends Table<Role> {
  @PrimaryKey()
  declare id: string;
}

// Load relations
const user = await User.first({ id: "123" }, { include: { roles: true } });
console.log(user.roles); // Role[]

// Attach role
await user.attach(Role, "role-id");

// Detach role
await user.detach(Role, "role-id");

// Sync roles (replace all)
await user.sync(Role, ["role-1", "role-2"]);
```

---

## Decorator Combinations

Decorators can be stacked for powerful behavior:

```typescript
class User extends Table<User> {
  @PrimaryKey()
  @Default(() => crypto.randomUUID())
  declare id: CreationOptional<string>;

  @NotNull()
  @Mutate((value) => (value as string).trim())
  @Validate((value) => (value as string).length >= 3 || "Name too short")
  declare name: string;

  @Default(() => "customer")
  @Validate((value) => ["customer", "admin"].includes(value as string) || "Invalid role")
  declare role: CreationOptional<string>;

  @CreatedAt()
  declare created_at: CreationOptional<string>;

  @UpdatedAt()
  declare updated_at: CreationOptional<string>;
}
```

**Execution order:**
1. `@Default` (if value not provided)
2. `@Mutate` (transform value)
3. `@Validate` (check value)
4. `@NotNull` (check not null)
5. Save to database

---

## Best Practices

1. **Always define @PrimaryKey()** - Required for every model
2. **Use CreationOptional** - For fields with `@Default`, `@CreatedAt`, `@UpdatedAt`
3. **Mutate before validate** - Transform data before validation
4. **Use NonAttribute** - For computed properties and relationships
5. **Validate user input** - Always validate data from external sources

---

**See also:**
- [[Getting Started]] - Learn the basics
- [[TypeScript Types]] - Type-safe development
- [[Relationships]] - Working with relations
