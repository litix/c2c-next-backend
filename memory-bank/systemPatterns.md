# System Patterns - City to City Market Backend

## Architecture Overview

### High-Level Architecture
```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Frontend      │    │   Mobile App    │    │   Admin Panel   │
│   (Next.js)     │    │   (React Native)│    │   (Next.js)     │
└─────────┬───────┘    └─────────┬───────┘    └─────────┬───────┘
          │                      │                      │
          └──────────────────────┼──────────────────────┘
                                 │
                    ┌─────────────▼─────────────┐
                    │      API Gateway          │
                    │     (Next.js API)        │
                    └─────────────┬─────────────┘
                                  │
                    ┌─────────────▼─────────────┐
                    │    Business Logic Layer   │
                    │    (Services/Handlers)    │
                    └─────────────┬─────────────┘
                                  │
          ┌───────────────────────┼───────────────────────┐
          │                       │                       │
    ┌─────▼─────┐         ┌───────▼──────┐         ┌─────▼─────┐
    │ PostgreSQL │         │    Redis     │         │   AWS S3  │
    │  Database  │         │   (Cache)    │         │ (Storage) │
    └───────────┘         └──────────────┘         └───────────┘
```

## Design Patterns

### 1. Repository Pattern
```typescript
// Abstract repository interface
interface IUserRepository {
  findById(id: string): Promise<User | null>;
  create(user: CreateUserDto): Promise<User>;
  update(id: string, data: UpdateUserDto): Promise<User>;
  delete(id: string): Promise<void>;
}

// Concrete implementation
class PrismaUserRepository implements IUserRepository {
  constructor(private prisma: PrismaClient) {}
  
  async findById(id: string): Promise<User | null> {
    return this.prisma.user.findUnique({ where: { id } });
  }
  
  // ... other methods
}
```

### 2. Service Layer Pattern
```typescript
// Business logic in services
class UserService {
  constructor(
    private userRepository: IUserRepository,
    private emailService: EmailService,
    private authService: AuthService
  ) {}
  
  async registerUser(userData: CreateUserDto): Promise<User> {
    // Validate input
    const validatedData = await this.validateUserData(userData);
    
    // Check if user exists
    const existingUser = await this.userRepository.findByEmail(validatedData.email);
    if (existingUser) {
      throw new ConflictError('User already exists');
    }
    
    // Create user
    const user = await this.userRepository.create(validatedData);
    
    // Send welcome email
    await this.emailService.sendWelcomeEmail(user.email);
    
    return user;
  }
}
```

### 3. Middleware Pattern
```typescript
// Authentication middleware
export function withAuth(handler: NextApiHandler): NextApiHandler {
  return async (req, res) => {
    try {
      const token = req.headers.authorization?.replace('Bearer ', '');
      if (!token) {
        return res.status(401).json({ error: 'Unauthorized' });
      }
      
      const user = await verifyToken(token);
      req.user = user;
      
      return handler(req, res);
    } catch (error) {
      return res.status(401).json({ error: 'Invalid token' });
    }
  };
}
```

### 4. Factory Pattern
```typescript
// Payment processor factory
class PaymentProcessorFactory {
  static create(provider: PaymentProvider): PaymentProcessor {
    switch (provider) {
      case PaymentProvider.STRIPE:
        return new StripePaymentProcessor();
      case PaymentProvider.PAYPAL:
        return new PayPalPaymentProcessor();
      default:
        throw new Error(`Unsupported payment provider: ${provider}`);
    }
  }
}
```

## API Design Patterns

### 1. RESTful API Structure
```
/api/v1/
├── auth/
│   ├── login
│   ├── register
│   └── refresh
├── users/
│   ├── [id]
│   ├── [id]/profile
│   └── [id]/products
├── products/
│   ├── [id]
│   ├── search
│   └── categories
├── orders/
│   ├── [id]
│   └── [id]/status
├── messages/
│   ├── [id]
│   └── conversations
└── admin/
    ├── users
    ├── products
    └── analytics
```

### 2. Response Format Standardization
```typescript
// Success response
interface ApiResponse<T> {
  success: true;
  data: T;
  message?: string;
  meta?: {
    page?: number;
    limit?: number;
    total?: number;
  };
}

// Error response
interface ApiError {
  success: false;
  error: {
    code: string;
    message: string;
    details?: any;
  };
}
```

### 3. Error Handling Pattern
```typescript
// Custom error classes
class AppError extends Error {
  constructor(
    public statusCode: number,
    public message: string,
    public code?: string
  ) {
    super(message);
    this.name = this.constructor.name;
  }
}

// Global error handler
export function withErrorHandler(handler: NextApiHandler): NextApiHandler {
  return async (req, res) => {
    try {
      await handler(req, res);
    } catch (error) {
      if (error instanceof AppError) {
        return res.status(error.statusCode).json({
          success: false,
          error: {
            code: error.code || 'UNKNOWN_ERROR',
            message: error.message
          }
        });
      }
      
      console.error('Unexpected error:', error);
      return res.status(500).json({
        success: false,
        error: {
          code: 'INTERNAL_SERVER_ERROR',
          message: 'An unexpected error occurred'
        }
      });
    }
  };
}
```

## Database Design Patterns

### 1. Entity Relationships
```sql
-- Users table
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  profile JSONB,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Products table
CREATE TABLE products (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  seller_id UUID REFERENCES users(id),
  title VARCHAR(255) NOT NULL,
  description TEXT,
  price DECIMAL(10,2) NOT NULL,
  category_id UUID REFERENCES categories(id),
  status VARCHAR(50) DEFAULT 'active',
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Orders table
CREATE TABLE orders (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  buyer_id UUID REFERENCES users(id),
  seller_id UUID REFERENCES users(id),
  product_id UUID REFERENCES products(id),
  status VARCHAR(50) DEFAULT 'pending',
  total_amount DECIMAL(10,2) NOT NULL,
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);
```

### 2. Soft Delete Pattern
```sql
-- Add deleted_at column for soft deletes
ALTER TABLE products ADD COLUMN deleted_at TIMESTAMP;

-- Query to exclude soft-deleted records
SELECT * FROM products WHERE deleted_at IS NULL;
```

### 3. Audit Trail Pattern
```sql
-- Audit table for tracking changes
CREATE TABLE audit_logs (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  table_name VARCHAR(100) NOT NULL,
  record_id UUID NOT NULL,
  action VARCHAR(50) NOT NULL,
  old_values JSONB,
  new_values JSONB,
  user_id UUID REFERENCES users(id),
  created_at TIMESTAMP DEFAULT NOW()
);
```

## Security Patterns

### 1. Input Validation
```typescript
// Zod schema validation
const createProductSchema = z.object({
  title: z.string().min(1).max(255),
  description: z.string().max(1000),
  price: z.number().positive(),
  categoryId: z.string().uuid(),
  images: z.array(z.string().url()).max(10)
});

// Validation middleware
export function withValidation(schema: ZodSchema) {
  return (handler: NextApiHandler): NextApiHandler => {
    return async (req, res) => {
      try {
        const validatedData = schema.parse(req.body);
        req.validatedData = validatedData;
        return handler(req, res);
      } catch (error) {
        return res.status(400).json({
          success: false,
          error: {
            code: 'VALIDATION_ERROR',
            message: 'Invalid input data',
            details: error.errors
          }
        });
      }
    };
  };
}
```

### 2. Rate Limiting
```typescript
// Rate limiting middleware
export function withRateLimit(limit: number, windowMs: number) {
  return (handler: NextApiHandler): NextApiHandler => {
    return async (req, res) => {
      const ip = req.headers['x-forwarded-for'] || req.socket.remoteAddress;
      const key = `rate_limit:${ip}`;
      
      const current = await redis.incr(key);
      if (current === 1) {
        await redis.expire(key, windowMs / 1000);
      }
      
      if (current > limit) {
        return res.status(429).json({
          success: false,
          error: {
            code: 'RATE_LIMIT_EXCEEDED',
            message: 'Too many requests'
          }
        });
      }
      
      return handler(req, res);
    };
  };
}
```

## Component Relationships

### 1. Dependency Injection
```typescript
// Service container
class Container {
  private services = new Map();
  
  register<T>(key: string, factory: () => T): void {
    this.services.set(key, factory);
  }
  
  resolve<T>(key: string): T {
    const factory = this.services.get(key);
    if (!factory) {
      throw new Error(`Service ${key} not found`);
    }
    return factory();
  }
}

// Usage
const container = new Container();
container.register('userRepository', () => new PrismaUserRepository(prisma));
container.register('userService', () => new UserService(
  container.resolve('userRepository'),
  container.resolve('emailService')
));
```

### 2. Event-Driven Architecture
```typescript
// Event emitter for loose coupling
class EventBus {
  private listeners = new Map<string, Function[]>();
  
  on(event: string, callback: Function): void {
    if (!this.listeners.has(event)) {
      this.listeners.set(event, []);
    }
    this.listeners.get(event)!.push(callback);
  }
  
  emit(event: string, data: any): void {
    const callbacks = this.listeners.get(event) || [];
    callbacks.forEach(callback => callback(data));
  }
}

// Usage in services
eventBus.emit('user.registered', { userId: user.id, email: user.email });
eventBus.on('user.registered', ({ userId, email }) => {
  // Send welcome email
  emailService.sendWelcomeEmail(email);
});
``` 