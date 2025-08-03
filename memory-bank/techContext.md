# Technical Context - City to City Market Backend

## Technology Stack

### Core Framework
- **Next.js 14+**: Full-stack React framework with App Router
- **TypeScript**: Type-safe JavaScript for better development experience
- **Node.js**: Runtime environment for server-side code

### Database & ORM
- **PostgreSQL**: Primary relational database
- **Prisma**: Type-safe database ORM
- **Redis**: Caching and session storage
- **MongoDB**: Optional document storage for flexible data

### Authentication & Security
- **NextAuth.js**: Authentication framework
- **JWT**: JSON Web Tokens for stateless authentication
- **bcrypt**: Password hashing
- **helmet**: Security middleware
- **rate-limiter**: API rate limiting

### API & Communication
- **RESTful APIs**: Primary API design pattern
- **GraphQL**: Optional for complex queries
- **WebSocket**: Real-time communication
- **Socket.io**: WebSocket implementation
- **tRPC**: Type-safe API calls (optional)

### File Storage & Media
- **AWS S3**: Cloud file storage
- **Cloudinary**: Image optimization and CDN
- **Multer**: File upload handling
- **Sharp**: Image processing

### Payment Processing
- **Stripe**: Primary payment processor
- **PayPal**: Alternative payment method
- **Webhook handling**: Payment confirmation

### Email & Notifications
- **Nodemailer**: Email sending
- **SendGrid**: Transactional email service
- **Push notifications**: Mobile and web notifications
- **In-app notifications**: Real-time user notifications

### Search & Analytics
- **Elasticsearch**: Full-text search
- **Algolia**: Alternative search service
- **Google Analytics**: User analytics
- **Mixpanel**: Event tracking

### Development Tools
- **ESLint**: Code linting
- **Prettier**: Code formatting
- **Husky**: Git hooks
- **Jest**: Unit testing
- **Cypress**: E2E testing
- **Storybook**: Component documentation

### Deployment & Infrastructure
- **Docker**: Containerization
- **Docker Compose**: Local development
- **Vercel**: Production deployment
- **AWS**: Cloud infrastructure
- **Nginx**: Reverse proxy
- **PM2**: Process management

## Development Setup

### Prerequisites
- Node.js 18+ 
- npm or yarn
- PostgreSQL 14+
- Redis 6+
- Docker (optional)

### Environment Variables
```env
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/c2c_market"
REDIS_URL="redis://localhost:6379"

# Authentication
NEXTAUTH_SECRET="your-secret-key"
NEXTAUTH_URL="http://localhost:3000"

# File Storage
AWS_ACCESS_KEY_ID="your-access-key"
AWS_SECRET_ACCESS_KEY="your-secret-key"
AWS_REGION="us-east-1"
AWS_S3_BUCKET="c2c-market-uploads"

# Payment
STRIPE_SECRET_KEY="sk_test_..."
STRIPE_WEBHOOK_SECRET="whsec_..."

# Email
SENDGRID_API_KEY="SG..."
SMTP_HOST="smtp.sendgrid.net"
SMTP_PORT=587
SMTP_USER="apikey"
SMTP_PASS="your-sendgrid-key"

# Search
ELASTICSEARCH_URL="http://localhost:9200"
ALGOLIA_APP_ID="your-app-id"
ALGOLIA_API_KEY="your-api-key"
```

### Project Structure
```
src/
├── app/                    # Next.js App Router
│   ├── api/               # API routes
│   ├── auth/              # Authentication pages
│   └── admin/             # Admin dashboard
├── components/             # Reusable components
├── lib/                   # Utility libraries
├── prisma/                # Database schema
├── types/                 # TypeScript types
├── hooks/                 # Custom React hooks
├── services/              # Business logic
└── utils/                 # Helper functions
```

## Technical Constraints

### Performance Requirements
- API response time < 200ms for most endpoints
- Image optimization and lazy loading
- Efficient database queries with proper indexing
- Caching strategies for frequently accessed data

### Security Requirements
- HTTPS enforcement in production
- Input validation and sanitization
- SQL injection prevention
- XSS protection
- CSRF protection
- Rate limiting on API endpoints

### Scalability Considerations
- Horizontal scaling capability
- Database connection pooling
- CDN for static assets
- Microservices architecture (future)
- Load balancing support

### Monitoring & Logging
- Application performance monitoring
- Error tracking and alerting
- User analytics and metrics
- Database performance monitoring
- API usage analytics

## Development Workflow

### Code Quality
- TypeScript strict mode enabled
- ESLint with custom rules
- Pre-commit hooks for code quality
- Automated testing pipeline
- Code review process

### Testing Strategy
- Unit tests for business logic
- Integration tests for API endpoints
- E2E tests for critical user flows
- Performance testing
- Security testing

### Deployment Pipeline
- Development environment
- Staging environment
- Production environment
- Automated deployment with CI/CD
- Blue-green deployment strategy 