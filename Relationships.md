# Relationships

Learn how to define and work with relationships between models in Dynamite.

---

## Overview

Dynamite supports four types of relationships:

- **HasMany** - One-to-many (e.g., User has many Posts)
- **HasOne** - One-to-one (e.g., User has one Profile)
- **BelongsTo** - Many-to-one (e.g., Post belongs to User)
- **ManyToMany** - Many-to-many with pivot table (e.g., User has many Roles)

---

## HasMany (One-to-Many)

A HasMany relationship means one record can have multiple related records.

### Definition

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
  declare title: string;
}
```

### Usage

```typescript
// Load user with posts
const user = await User.first(
  { id: "user-123" },
  { include: { posts: true } }
);

console.log(user.posts); // Post[]
console.log(user.posts.length); // Number of posts

// Filter related posts
const user_with_published = await User.first(
  { id: "user-123" },
  {
    include: {
      posts: {
        where: { status: "published" },
        limit: 10,
        order: "DESC"
      }
    }
  }
);
```

---

## HasOne (One-to-One)

A HasOne relationship means one record has exactly one related record.

### Definition

```typescript
class User extends Table<User> {
  @PrimaryKey()
  declare id: string;

  @HasOne(() => Profile, "user_id", "id")
  declare profile: NonAttribute<Profile | null>;
}

class Profile extends Table<Profile> {
  @PrimaryKey()
  declare id: string;

  declare user_id: string;
  declare bio: string;
  declare avatar_url: string;
}
```

### Usage

```typescript
// Load user with profile
const user = await User.first(
  { id: "user-123" },
  { include: { profile: true } }
);

if (user.profile) {
  console.log(user.profile.bio);
  console.log(user.profile.avatar_url);
}
```

---

## BelongsTo (Many-to-One)

A BelongsTo relationship is the inverse of HasMany.

### Definition

```typescript
class Post extends Table<Post> {
  @PrimaryKey()
  declare id: string;

  declare user_id: string;
  declare title: string;

  @BelongsTo(() => User, "user_id", "id")
  declare user: NonAttribute<User | null>;
}

class User extends Table<User> {
  @PrimaryKey()
  declare id: string;

  declare name: string;
}
```

### Usage

```typescript
// Load post with author
const post = await Post.first(
  { id: "post-123" },
  { include: { user: true } }
);

if (post.user) {
  console.log(`Author: ${post.user.name}`);
}
```

---

## ManyToMany

A ManyToMany relationship connects two models through a pivot table.

### Definition

```typescript
class User extends Table<User> {
  @PrimaryKey()
  declare id: string;

  declare name: string;

  @ManyToMany(() => Role, "user_roles", "user_id", "role_id")
  declare roles: NonAttribute<Role[]>;
}

class Role extends Table<Role> {
  @PrimaryKey()
  declare id: string;

  declare name: string;

  @ManyToMany(() => User, "user_roles", "role_id", "user_id")
  declare users: NonAttribute<User[]>;
}

// Pivot table
class UserRole extends Table<UserRole> {
  @PrimaryKey()
  declare id: string;

  declare user_id: string;
  declare role_id: string;
}
```

### Usage

```typescript
// Load user with roles
const user = await User.first(
  { id: "user-123" },
  { include: { roles: true } }
);

console.log(user.roles); // Role[]

// Attach a role
await user.attach(Role, "role-admin");

// Attach with pivot data
await user.attach(Role, "role-admin", {
  granted_at: new Date().toISOString()
});

// Detach a role
await user.detach(Role, "role-admin");

// Sync roles (replace all)
await user.sync(Role, ["role-admin", "role-moderator"]);
```

---

## Loading Multiple Relations

You can load multiple relations at once:

```typescript
class User extends Table<User> {
  @PrimaryKey()
  declare id: string;

  @HasMany(() => Post, "user_id")
  declare posts: NonAttribute<Post[]>;

  @HasOne(() => Profile, "user_id")
  declare profile: NonAttribute<Profile | null>;

  @ManyToMany(() => Role, "user_roles", "user_id", "role_id")
  declare roles: NonAttribute<Role[]>;
}

// Load all relations
const user = await User.first(
  { id: "user-123" },
  {
    include: {
      posts: true,
      profile: true,
      roles: true
    }
  }
);

console.log(user.posts);   // Post[]
console.log(user.profile); // Profile | null
console.log(user.roles);   // Role[]
```

---

## Nested Relations

Load relations of relations:

```typescript
class User extends Table<User> {
  @PrimaryKey()
  declare id: string;

  @HasMany(() => Post, "user_id")
  declare posts: NonAttribute<Post[]>;
}

class Post extends Table<Post> {
  @PrimaryKey()
  declare id: string;

  declare user_id: string;

  @HasMany(() => Comment, "post_id")
  declare comments: NonAttribute<Comment[]>;
}

class Comment extends Table<Comment> {
  @PrimaryKey()
  declare id: string;

  declare post_id: string;
  declare content: string;
}

// Load user → posts → comments
const user = await User.first(
  { id: "user-123" },
  {
    include: {
      posts: {
        include: {
          comments: true
        }
      }
    }
  }
);

user.posts.forEach(post => {
  console.log(`Post: ${post.title}`);
  post.comments.forEach(comment => {
    console.log(`  - ${comment.content}`);
  });
});
```

---

## Filtering Relations

Apply filters to loaded relations:

```typescript
// Load only published posts
const user = await User.first(
  { id: "user-123" },
  {
    include: {
      posts: {
        where: { status: "published" }
      }
    }
  }
);

// Load recent posts with pagination
const user_with_recent = await User.first(
  { id: "user-123" },
  {
    include: {
      posts: {
        limit: 10,
        skip: 0,
        order: "DESC",
        where: {
          created_at: { $gte: "2024-01-01" }
        }
      }
    }
  }
);
```

---

## Circular References

Use arrow functions for circular references:

```typescript
class User extends Table<User> {
  @PrimaryKey()
  declare id: string;

  // Use arrow function to avoid circular dependency
  @HasMany(() => Post, "user_id")
  declare posts: NonAttribute<Post[]>;
}

class Post extends Table<Post> {
  @PrimaryKey()
  declare id: string;

  declare user_id: string;

  // Use arrow function to avoid circular dependency
  @BelongsTo(() => User, "user_id")
  declare user: NonAttribute<User | null>;
}
```

---

## Real-World Example

Complete blog system with relationships:

```typescript
// Models
class User extends Table<User> {
  @PrimaryKey()
  @Default(() => crypto.randomUUID())
  declare id: CreationOptional<string>;

  declare name: string;
  declare email: string;

  @HasMany(() => Post, "author_id")
  declare posts: NonAttribute<Post[]>;

  @HasMany(() => Comment, "user_id")
  declare comments: NonAttribute<Comment[]>;

  @CreatedAt()
  declare created_at: CreationOptional<string>;
}

class Post extends Table<Post> {
  @PrimaryKey()
  @Default(() => crypto.randomUUID())
  declare id: CreationOptional<string>;

  declare title: string;
  declare content: string;
  declare author_id: string;

  @BelongsTo(() => User, "author_id")
  declare author: NonAttribute<User | null>;

  @HasMany(() => Comment, "post_id")
  declare comments: NonAttribute<Comment[]>;

  @ManyToMany(() => Tag, "post_tags", "post_id", "tag_id")
  declare tags: NonAttribute<Tag[]>;

  @CreatedAt()
  declare created_at: CreationOptional<string>;
}

class Comment extends Table<Comment> {
  @PrimaryKey()
  @Default(() => crypto.randomUUID())
  declare id: CreationOptional<string>;

  declare content: string;
  declare post_id: string;
  declare user_id: string;

  @BelongsTo(() => Post, "post_id")
  declare post: NonAttribute<Post | null>;

  @BelongsTo(() => User, "user_id")
  declare user: NonAttribute<User | null>;

  @CreatedAt()
  declare created_at: CreationOptional<string>;
}

class Tag extends Table<Tag> {
  @PrimaryKey()
  @Default(() => crypto.randomUUID())
  declare id: CreationOptional<string>;

  declare name: string;

  @ManyToMany(() => Post, "post_tags", "tag_id", "post_id")
  declare posts: NonAttribute<Post[]>;
}

// Usage
async function getBlogPost(post_id: string) {
  const post = await Post.first(
    { id: post_id },
    {
      include: {
        author: true,
        comments: {
          include: { user: true },
          order: "DESC"
        },
        tags: true
      }
    }
  );

  if (!post) return null;

  return {
    title: post.title,
    content: post.content,
    author: post.author?.name,
    tags: post.tags.map(tag => tag.name),
    comments: post.comments.map(comment => ({
      content: comment.content,
      author: comment.user?.name,
      created_at: comment.created_at
    }))
  };
}
```

---

## Best Practices

1. **Use NonAttribute** - Always mark relations with `NonAttribute<T>`
2. **Arrow functions** - Use arrow functions for circular references
3. **Selective loading** - Only load relations you need
4. **Filter relations** - Apply filters to reduce data transfer
5. **Avoid N+1 queries** - Load relations eagerly when possible

---

**See also:**
- [[Decorators]] - Relationship decorator details
- [[TypeScript Types]] - Type-safe relations
- [[Advanced Queries]] - Complex relation queries
