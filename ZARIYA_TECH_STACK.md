# ZARIYA - Tech Stack Document
## Technology Architecture for AWS/Amazon Implementation

---

## 1. TECH STACK OVERVIEW

### Platform Type
**Progressive Web App (PWA) + Native Mobile (Future)**
- Primary: Responsive web application (mobile-first)
- Deployment: AWS infrastructure
- Future: React Native mobile apps (iOS/Android)

### Key Technology Decisions

**Why These Choices:**

1. **React 18+ with Next.js 14**
   - Server-side rendering (SSR) for SEO
   - Built-in image optimization
   - API routes for backend logic
   - Fast page loads (critical for low-bandwidth users)
   
2. **AWS Cloud Services** (Amazon Hackathon Requirement)
   - Comprehensive AI/ML suite (Bedrock, Transcribe, Polly, Rekognition)
   - Scalable infrastructure (handles growth from 100 to 100,000 users)
   - Cost-effective (pay-as-you-go, free tier for development)
   
3. **DynamoDB + S3**
   - NoSQL flexibility for product data (varying schemas)
   - Fast queries for real-time features (swipe deck)
   - S3 for images/audio (CDN integration)
   
4. **Tailwind CSS**
   - Rapid development (utility-first)
   - Consistent design system
   - Small bundle size (purges unused CSS)
   
5. **TypeScript**
   - Type safety (reduces bugs)
   - Better developer experience
   - Self-documenting code

---

## 2. FRONTEND ARCHITECTURE

### Framework & Meta-Framework

**Next.js 14 (React 18+)**
- **Version**: Next.js 14.0+ (latest stable)
- **Rendering Strategy**: 
  - SSR for SEO-critical pages (home, product detail)
  - CSR for interactive features (swipe deck, dashboard)
  - ISR for category pages (revalidate every hour)
- **App Router**: Use new App Router (not Pages Router)
- **React Server Components**: For performance optimization

**Why Next.js over Create React App:**
✅ SEO optimization (critical for marketplace)
✅ Image optimization out-of-the-box
✅ API routes (no separate backend needed initially)
✅ Fast refresh (great DX)
✅ Production-ready (Vercel deployment, AWS Amplify)

### State Management

**Primary: React Context API + Hooks**
- **Global State**: 
  - User authentication context
  - Cart context
  - Language/locale context
  - Theme context (future dark mode)
- **Local State**: useState, useReducer for component-level state
- **Server State**: TanStack Query (React Query) for API data

**Why NOT Redux:**
- Overkill for our use case
- Context API sufficient for global user state
- React Query handles server state better than Redux

**TanStack Query (React Query) v5**
- **Usage**: 
  - Fetching products
  - Artisan data
  - Cart/wishlist sync
  - Dashboard analytics
- **Features**:
  - Automatic caching
  - Background refetching
  - Optimistic updates
  - Pagination support

### Styling Solution

**Tailwind CSS v3+**
- **Configuration**: Custom theme extending Zariya design tokens
- **Plugins**:
  - @tailwindcss/forms (styled form elements)
  - @tailwindcss/typography (rich text content)
  - @tailwindcss/aspect-ratio (product images)
- **Customization**: 
  - Custom color palette (Zariya colors)
  - Custom spacing scale (8px base)
  - Custom font families (Playfair, Inter)

**CSS Modules (for complex components)**
- Use for animations that need keyframes
- Scoped styles when Tailwind insufficient

**PostCSS**
- Autoprefixer for browser compatibility
- PurgeCSS integrated in Tailwind (tree-shaking)

### UI Component Library

**shadcn/ui (Headless Components)**
- **Why**: Customizable, unstyled components
- **Components Used**:
  - Dialog (modals)
  - DropdownMenu (filters)
  - Toast (notifications)
  - Sheet (bottom sheets)
  - Tabs (navigation)
- **Customization**: Styled with Tailwind to match Zariya design

**Radix UI Primitives** (underlying shadcn)
- Accessible by default
- Keyboard navigation
- Screen reader support

**React Icons (lucide-react)**
- Icon library
- Tree-shakeable (only imports used icons)
- Consistent stroke-based style

### Animation Library

**Framer Motion v10+**
- **Usage**:
  - Page transitions
  - Swipe card physics
  - Micro-interactions (button press, heart animation)
  - Gesture handling (drag, swipe)
  - Layout animations (when cart updates)
- **Performance**: 60fps animations, GPU-accelerated

**CSS Animations (for simple cases)**
- Loading spinners
- Skeleton screens
- Fade-ins

### Form Handling

**React Hook Form v7+**
- **Why**: Performance (uncontrolled inputs)
- **Usage**:
  - All forms (signup, product listing, checkout)
  - Validation with Zod
  - Error handling
- **Integration**: Works with shadcn/ui form components

**Zod (Schema Validation)**
- Type-safe validation schemas
- Reusable across client and server
- Better error messages than Yup

### Routing

**Next.js App Router**
- File-based routing
- Dynamic routes: `/product/[id]`, `/artisan/[id]`
- Route groups for organization
- Middleware for auth protection

### Image Handling

**Next.js Image Component**
- Automatic optimization
- Lazy loading
- Responsive images (srcset)
- WebP conversion
- Blur placeholder

**Image Processing (Client-Side)**
- **Browser Image Compression** library
- Compress before upload (reduce bandwidth)
- Max width: 1200px
- Quality: 80%

---

## 3. BACKEND ARCHITECTURE

### Backend Strategy: Hybrid (Next.js + AWS Services)

**Next.js API Routes (Middleware)**
- **Usage**: 
  - Authentication logic
  - Request validation
  - API orchestration (call multiple AWS services)
  - Rate limiting
  - Webhook handlers (payment, notifications)
- **Location**: `/app/api/[route]/route.ts`
- **Security**: Server-side only, never exposed to client

**AWS Lambda Functions (Serverless)**
- **Usage**:
  - Heavy processing (image enhancement)
  - Background jobs (send notifications)
  - Scheduled tasks (analytics aggregation)
  - AI model invocations (story generation, pricing)
- **Triggers**:
  - API Gateway (HTTP requests)
  - S3 events (image uploaded)
  - DynamoDB Streams (data changes)
  - EventBridge (scheduled cron jobs)

### AWS Services Integration

#### Authentication & User Management

**AWS Amplify Auth (AWS Cognito)**
- **Features**:
  - Google OAuth (federated identity)
  - User sign-up/sign-in
  - Multi-factor authentication (future)
  - Password recovery
  - JWT tokens for session management
- **User Attributes**:
  - email, name, phone
  - custom: user_type (artisan/buyer), preferred_language
- **Setup**: Amplify libraries for React integration

**Why Cognito over custom auth:**
✅ Built-in security (OAuth 2.0, OIDC)
✅ Scalable (handles millions of users)
✅ No server maintenance
✅ Integration with other AWS services

#### Database

**Amazon DynamoDB (Primary Database)**

**Tables:**

1. **Users Table**
   - Partition Key: `userId` (Cognito sub)
   - Attributes: email, name, phoneNumber, userType (artisan/buyer), preferredLanguage, createdAt
   - GSI: email-index (for lookups)

2. **Products Table**
   - Partition Key: `productId` (UUID)
   - Sort Key: `createdAt` (for sorting)
   - Attributes: 
     - title, description (English + native language)
     - price, currency
     - category, tags[]
     - images[] (S3 URLs)
     - artisanId (ref to Users)
     - status (draft, published, sold)
     - viewCount, cartCount, wishlistCount, appreciationCount
   - GSI 1: artisanId-createdAt-index (artisan's products)
   - GSI 2: category-createdAt-index (category browse)
   - GSI 3: status-viewCount-index (trending)

3. **VoiceSessions Table**
   - Partition Key: `sessionId`
   - Attributes:
     - userId, productId
     - transcripts[] (array of Q&A)
     - audioFiles[] (S3 URLs)
     - status (in-progress, completed, abandoned)
     - metadata (language, duration, slots filled)

4. **Cart Table**
   - Partition Key: `userId`
   - Sort Key: `productId`
   - Attributes: quantity, addedAt
   - TTL: expiresAt (30 days, auto-cleanup abandoned carts)

5. **Wishlist Table**
   - Partition Key: `userId`
   - Sort Key: `productId`
   - Attributes: addedAt

6. **Orders Table**
   - Partition Key: `orderId`
   - Sort Key: `userId`
   - Attributes: 
     - items[] (product details snapshot)
     - totalAmount, currency
     - shippingAddress, billingAddress
     - paymentStatus, fulfillmentStatus
     - createdAt, updatedAt
   - GSI: userId-createdAt-index (user's orders)

7. **HiddenProducts Table**
   - Partition Key: `userId`
   - Sort Key: `productId`
   - Attributes: hiddenAt
   - Usage: Swipe-left tracking

**Why DynamoDB:**
✅ Serverless (no provisioning)
✅ Auto-scaling (handles traffic spikes)
✅ Low latency (<10ms reads)
✅ Cost-effective at scale
✅ DynamoDB Streams for real-time updates

**Alternative (if complex queries needed):**
- **Amazon Aurora Serverless (PostgreSQL)** for relational needs
- Use for: Complex joins, analytics, reporting
- Keep DynamoDB for high-traffic operational data

#### File Storage

**Amazon S3 (Object Storage)**

**Buckets:**

1. **zariya-product-images** (Public Read)
   - Original images uploaded by artisans
   - AI-enhanced versions
   - Thumbnails (400px, 800px, 1200px)
   - Lifecycle: Archive to Glacier after 1 year

2. **zariya-voice-recordings** (Private)
   - Voice session audio files
   - Encrypted at rest (S3 encryption)
   - Lifecycle: Delete after 90 days (after transcription)

3. **zariya-user-data** (Private)
   - User documents (PAN, GST, bank statements)
   - Encrypted, access via signed URLs only

**S3 Configuration:**
- **CDN**: Amazon CloudFront for fast global delivery
- **Security**: Bucket policies, IAM roles (no public write)
- **Versioning**: Enabled for critical buckets
- **CORS**: Configured for direct uploads from browser

#### AI/ML Services

**Amazon Transcribe (Speech-to-Text)**
- **Usage**: Voice assistant conversations
- **Languages**: Hindi, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam, English
- **Features**:
  - Custom vocabulary (craft-specific terms)
  - Speaker identification (multi-person conversations, future)
  - Punctuation and formatting
  - Real-time streaming (for instant feedback)
- **Pricing**: $0.024 per minute (pay-as-you-go)
- **Alternative**: Amazon Transcribe Medical (if health-related crafts)

**Amazon Polly (Text-to-Speech)**
- **Usage**: Voice assistant responses
- **Voices**: 
  - Hindi: Aditi (female, Indian accent)
  - Tamil: Identify best regional voice
  - English: Joanna or Salli (neutral)
- **Features**:
  - Neural voices (more natural)
  - SSML support (control prosody, emphasis)
  - Custom lexicons (pronunciation rules)
- **Pricing**: $4 per 1 million characters (neural voices)
- **Caching**: Cache common phrases (e.g., "Great! Let's continue...")

**Amazon Bedrock (Generative AI)**
- **Models**:
  - **Claude 3 Sonnet** (primary) - Reasoning, story generation
  - **Stability AI** (optional) - Image generation for "Story Visualization"
- **Usage**:
  1. **Story Generation**:
     - Input: Transcribed Q&A from voice session
     - Output: Compelling 200-word product story
     - Prompt: "Write an authentic, warm story about this handcrafted [product]..."
  2. **Price Suggestion**:
     - Input: Time, materials, category, market data
     - Output: Suggested price range with rationale
     - Prompt: "Suggest fair pricing for..."
  3. **Trend Analysis**:
     - Input: Product metadata
     - Output: Relevant hashtags, keywords, seasonal suggestions
  4. **Image Captioning** (optional):
     - Generate alt text for accessibility
- **Pricing**: Claude 3 Sonnet - $3 per million input tokens, $15 per million output tokens
- **Guardrails**: Amazon Bedrock Guardrails to prevent inappropriate content

**Amazon Rekognition (Computer Vision)**
- **Usage**:
  1. **Image Quality Analysis**:
     - Detect brightness, contrast, sharpness
     - Identify blurry or dark images
     - Real-time feedback during photo capture
  2. **Object Detection**:
     - Identify product in image
     - Ensure product is primary subject (not background)
  3. **Image Enhancement Guidance**:
     - Suggest cropping
     - Detect background distractions
  4. **Moderation** (future):
     - Detect inappropriate content
     - Ensure family-safe marketplace
- **Pricing**: $0.001 per image (first 1M images/month)

**Amazon Translate (Language Translation)**
- **Usage**:
  - Translate product stories to English (for global buyers)
  - Translate buyer messages to artisan's language
  - Auto-detect source language
- **Languages**: All 22 Indian languages supported
- **Pricing**: $15 per million characters

**Amazon Comprehend (NLP)** (optional)
- **Usage**:
  - Sentiment analysis on reviews
  - Entity extraction (materials, techniques from stories)
  - Keyword extraction for SEO
- **Pricing**: $0.0001 per unit (100 characters)

#### API Gateway

**Amazon API Gateway**
- **Usage**: REST API endpoints for mobile app (future)
- **Features**:
  - Rate limiting (prevent abuse)
  - API keys (for third-party integrations, future)
  - CORS configuration
  - Request/response transformation
  - Throttling (1000 requests/second)
- **Integration**: Triggers Lambda functions

#### Serverless Functions

**AWS Lambda**
- **Runtime**: Node.js 20.x (latest LTS)
- **Functions**:
  1. **imageEnhancement** (triggered by S3 upload)
     - Input: Raw image URL
     - Process: Call Rekognition, apply enhancements
     - Output: Enhanced image saved to S3
  2. **storyGeneration** (triggered by API call)
     - Input: Transcribed voice session
     - Process: Call Bedrock (Claude)
     - Output: Generated story
  3. **priceSuggestion** (triggered by API call)
     - Input: Product metadata
     - Process: Query DynamoDB for similar products, call Bedrock
     - Output: Price range + rationale
  4. **sendNotifications** (triggered by DynamoDB Stream)
     - Input: New order, new message, etc.
     - Process: Send email (SES), push notification (SNS)
  5. **analyticsAggregation** (scheduled, EventBridge)
     - Input: Raw events from DynamoDB
     - Process: Aggregate daily/weekly stats
     - Output: Update dashboard metrics

**Why Lambda:**
✅ No server management
✅ Auto-scaling
✅ Pay-per-execution (cost-effective)
✅ Event-driven (perfect for our async tasks)

#### Messaging & Notifications

**Amazon SNS (Simple Notification Service)**
- **Usage**:
  - Push notifications (mobile app, future)
  - Email alerts (order confirmations)
  - SMS (OTP, order updates)
- **Topics**:
  - artisan-orders (new order notifications)
  - buyer-updates (order status, shipping)

**Amazon SES (Simple Email Service)**
- **Usage**:
  - Transactional emails (welcome, order confirmation, password reset)
  - Marketing emails (newsletters, future)
- **Templates**: HTML email templates with Zariya branding
- **Pricing**: $0.10 per 1,000 emails

#### Analytics & Monitoring

**Amazon CloudWatch**
- **Usage**:
  - Application logs (Lambda, API Gateway)
  - Performance metrics (response time, error rates)
  - Alarms (trigger if error rate > 5%)
  - Dashboards (real-time system health)

**AWS X-Ray**
- **Usage**:
  - Distributed tracing (track request flow)
  - Performance bottleneck identification
  - Debug issues in production

**Amazon Pinpoint** (optional)
- **Usage**:
  - User behavior analytics
  - Segmentation (artisan vs buyer)
  - Campaign tracking (if marketing via app)
- **Alternative**: Google Analytics 4 (cheaper, more familiar)

#### Search

**Amazon OpenSearch (optional, for advanced search)**
- **Usage**:
  - Full-text search across products
  - Fuzzy search (typo tolerance)
  - Faceted search (filters)
  - Synonym support ("pot" = "vase" = "container")
- **Alternative**: Simple DynamoDB queries initially (good enough for MVP)
- **When to add**: When product catalog > 10,000 items

#### Payments

**Razorpay or Stripe (Third-Party)**
- **Why not AWS?**: AWS doesn't have a payment service
- **Razorpay** (recommended for India):
  - Indian payment methods (UPI, cards, net banking, wallets)
  - GST compliant
  - Instant settlements
- **Webhook**: Lambda function to handle payment confirmation

#### Shipping

**Shiprocket API (Third-Party)**
- **Why**: Multi-courier aggregator (Delhivery, Blue Dart, etc.)
- **Features**:
  - Rate calculator (compare shipping costs)
  - Label generation
  - Tracking API
- **Alternative**: Delhivery direct API

---

## 4. DEVELOPMENT TOOLS & WORKFLOW

### Version Control

**GitHub**
- **Repository Structure**:
  - Main branch: production
  - Develop branch: staging
  - Feature branches: feature/[name]
- **CI/CD**: GitHub Actions
- **Code Reviews**: Pull requests required

### Package Manager

**pnpm (Recommended) or npm**
- **Why pnpm**: Faster installs, disk space efficient
- **Alternative**: npm (if team preference)

### Code Quality

**ESLint**
- **Config**: Next.js recommended + custom Zariya rules
- **Rules**: Enforce TypeScript, React best practices
- **Plugins**: eslint-plugin-react, eslint-plugin-tailwindcss

**Prettier**
- **Usage**: Code formatting
- **Config**: 2-space indent, single quotes, semicolons
- **Integration**: Format on save (VS Code)

**Husky + lint-staged**
- **Pre-commit**: Run ESLint, Prettier
- **Pre-push**: Run tests (if any)

### Testing (Optional for MVP, Required for V2)

**Vitest (Unit Tests)**
- Test utility functions
- Test custom hooks

**React Testing Library (Component Tests)**
- Test user interactions
- Test accessibility

**Playwright (E2E Tests)**
- Critical user flows (signup, checkout)

### Development Environment

**VS Code (Recommended IDE)**
- **Extensions**:
  - ES7+ React Snippets
  - Tailwind CSS IntelliSense
  - Prettier
  - ESLint
  - GitHub Copilot (AI assistance)

**Node.js 20+ (LTS)**
- Required for Next.js 14

### Environment Variables

**`.env.local` (Development)**
```
NEXT_PUBLIC_AWS_REGION=us-east-1
NEXT_PUBLIC_COGNITO_USER_POOL_ID=us-east-1_xxx
NEXT_PUBLIC_COGNITO_CLIENT_ID=xxx

AWS_ACCESS_KEY_ID=xxx (server-side only)
AWS_SECRET_ACCESS_KEY=xxx (server-side only)

NEXT_PUBLIC_CLOUDFRONT_URL=https://d111111abcdef8.cloudfront.net

RAZORPAY_KEY_ID=xxx
RAZORPAY_KEY_SECRET=xxx (server-side only)

DATABASE_URL=dynamodb://table-name (if using ORM)
```

**Security**: Never commit secrets to Git (use `.env.local`, add to `.gitignore`)

---

## 5. DEPLOYMENT & HOSTING

### Hosting Platform

**AWS Amplify (Recommended)**
- **Why**: 
  - Built for Next.js
  - Automatic CI/CD from GitHub
  - Preview deployments (for PR reviews)
  - Custom domains + SSL
  - Serverless (no server management)
- **Pricing**: Free tier covers MVP, then $0.023 per build minute

**Alternative: Vercel**
- **Pros**: Best Next.js support (same company), excellent DX
- **Cons**: Not AWS (Amazon hackathon preference), costlier at scale
- **Use case**: Quick prototype, then migrate to Amplify

**Alternative: AWS EC2 + Docker (not recommended)**
- **Pros**: Full control
- **Cons**: More complex, requires DevOps, costlier, overkill for MVP

### CDN

**Amazon CloudFront**
- **Usage**: Cache static assets (images, CSS, JS)
- **Benefits**: Fast global delivery, reduced server load
- **Configuration**: 
  - Origin: Amplify or S3
  - Caching: 1 year for images, 1 hour for HTML
  - Gzip/Brotli compression enabled

### Domain & SSL

**Amazon Route 53**
- **Usage**: DNS management
- **Domain**: zariya.in or zariya.com
- **SSL**: Free via AWS Certificate Manager (ACM)

### CI/CD Pipeline (AWS Amplify)

**Workflow:**
1. Push code to GitHub (feature branch)
2. Amplify auto-builds preview deployment
3. Run tests (optional)
4. Merge to `main` → Amplify auto-deploys to production
5. CloudFront cache invalidation (for fresh content)

**Build Command**: `pnpm build`
**Output Directory**: `.next`

---

## 6. SECURITY & COMPLIANCE

### Authentication & Authorization

**AWS Cognito + IAM**
- **JWT Tokens**: Secure, short-lived (1 hour)
- **Refresh Tokens**: 30-day expiry
- **Role-Based Access**:
  - Artisan: Can create products, view dashboard
  - Buyer: Can browse, purchase
  - Admin (future): Can moderate, view analytics

### Data Encryption

**At Rest**:
- DynamoDB: Encrypted by default (AWS KMS)
- S3: Server-side encryption (SSE-S3)
- RDS (if used): Encrypted storage

**In Transit**:
- HTTPS only (TLS 1.2+)
- API Gateway enforces HTTPS
- CloudFront HTTPS redirect

### Secrets Management

**AWS Secrets Manager**
- **Usage**: Store Razorpay keys, API keys
- **Rotation**: Auto-rotate secrets (30 days)
- **Access**: Lambda functions via IAM roles (no hardcoded keys)

### Compliance (India-specific)

**GST Compliance**:
- Collect GST from buyers
- Remit to artisans (minus commission)
- Monthly GST reports

**Data Protection**:
- User consent for data collection (voice recordings)
- Right to deletion (GDPR-like)
- Data residency: Store in Mumbai region (ap-south-1)

**PCI DSS (Payments)**:
- Use Razorpay/Stripe (they handle PCI compliance)
- Never store card details directly

---

## 7. SCALABILITY & PERFORMANCE

### Performance Targets

- **Page Load Time**: <2 seconds (4G connection)
- **Time to Interactive (TTI)**: <3 seconds
- **First Contentful Paint (FCP)**: <1 second
- **Lighthouse Score**: 90+ (Performance, Accessibility, Best Practices)

### Optimization Strategies

**Frontend:**
1. **Code Splitting**: Next.js automatic
2. **Image Optimization**: Next.js Image component + CloudFront
3. **Lazy Loading**: React.lazy() for heavy components
4. **Prefetching**: Preload next swipe cards (3 ahead)
5. **Caching**: Service Worker (PWA) for offline capability
6. **Bundle Size**: Keep JavaScript < 200KB gzipped

**Backend:**
1. **DynamoDB On-Demand**: Auto-scales with traffic
2. **Lambda Concurrency**: 1,000 concurrent executions (can increase)
3. **API Caching**: API Gateway caching (1 hour TTL)
4. **Database Queries**: Use GSIs (avoid scans)
5. **CloudFront Caching**: Cache static assets globally

### Scalability Plan

**Phase 1 (MVP - 1,000 users)**:
- DynamoDB on-demand mode
- Lambda default concurrency
- CloudFront standard (no premium)

**Phase 2 (10,000 users)**:
- DynamoDB provisioned mode (cost optimization)
- Increase Lambda reserved concurrency (100+)
- Enable CloudFront Premium (lower latency)

**Phase 3 (100,000+ users)**:
- Multi-region deployment (Mumbai + Singapore)
- Read replicas (Aurora if switched from DynamoDB)
- Elasticsearch for advanced search
- Dedicated support team (AWS Enterprise Support)

---

## 8. MONITORING & OBSERVABILITY

### Application Monitoring

**AWS CloudWatch**
- **Metrics**:
  - API response time (average, p95, p99)
  - Error rate (4xx, 5xx)
  - Lambda invocations and duration
  - DynamoDB read/write capacity
- **Alarms**:
  - Alert if error rate > 5%
  - Alert if API latency > 2 seconds
  - Alert if Lambda throttles

**AWS X-Ray**
- **Usage**: Trace requests across services
- **Insights**:
  - Which Lambda is slowest?
  - Where are errors occurring?
  - Dependency map visualization

**Logging**

**CloudWatch Logs**
- **Log Groups**:
  - /aws/lambda/[function-name]
  - /aws/apigateway/[api-name]
  - /aws/amplify/[app-name]
- **Retention**: 7 days (dev), 30 days (production)
- **Insights**: CloudWatch Insights for querying logs

**Error Tracking**

**Sentry (Third-Party, Recommended)**
- **Usage**: Frontend error tracking
- **Features**:
  - Error grouping
  - Source map support (for minified code)
  - User context (who experienced the error)
  - Slack/email alerts
- **Alternative**: AWS CloudWatch Logs Insights (but less intuitive)

### User Analytics

**Google Analytics 4**
- **Events**:
  - Product viewed
  - Product added to cart
  - Checkout initiated
  - Purchase completed
  - Swipe left/right (discovery)
- **Metrics**: User flow, conversion funnel, bounce rate

**Alternative: Amazon Pinpoint**
- AWS-native, but less familiar to marketers

---

## 9. COST ESTIMATION (Monthly, MVP Phase)

### AWS Services Cost Breakdown

**Assumptions:**
- 1,000 artisans, 10,000 buyers
- 50,000 page views/month
- 500 product listings created/month
- 2,000 orders/month

**Compute & Hosting:**
- **Amplify Hosting**: ~$15 (build minutes, hosting)
- **Lambda**: ~$5 (1M requests free tier, 100K beyond)
- **API Gateway**: ~$10 (1M requests = $3.50, plus data transfer)

**Storage:**
- **S3**: ~$10 (10GB product images, 1GB voice recordings)
- **DynamoDB**: ~$25 (on-demand, 1M reads, 500K writes)

**AI/ML:**
- **Transcribe**: ~$50 (500 voice sessions × 5 min × $0.024/min)
- **Polly**: ~$5 (100K characters × $0.004/1K)
- **Bedrock (Claude 3 Sonnet)**: ~$30 (story generation, 500 products)
- **Rekognition**: ~$1 (1,000 images × $0.001)
- **Translate**: ~$5 (minimal usage)

**Networking:**
- **CloudFront**: ~$20 (data transfer, 50GB)
- **Data Transfer**: ~$10 (out to internet)

**Other:**
- **Cognito**: Free (first 50K MAU)
- **SES**: ~$5 (5,000 emails)
- **SNS**: ~$1 (minimal SMS/push)
- **Secrets Manager**: ~$1 (few secrets)

**Total AWS Cost**: ~$197/month (~₹16,000)

**Third-Party Services:**
- **Razorpay**: 2% transaction fee (₹2,000 orders × ₹1,000 avg = ₹40,000 commission)
- **Shiprocket**: Negligible (passed to customer)

**Total Monthly Cost (MVP)**: ~$200 (~₹16,500)

**At Scale (10K artisans, 100K buyers):**
- AWS: ~$1,000-$1,500/month
- Still very affordable compared to traditional server hosting

---

## 10. ALTERNATIVE TECH STACKS (For Reference)

### If NOT Using AWS (Hypothetical)

**Google Cloud Platform (GCP):**
- **Compute**: Cloud Run (containerized apps)
- **Database**: Firestore (NoSQL) or Cloud SQL (PostgreSQL)
- **Storage**: Cloud Storage
- **AI**: Vertex AI (Gemini models), Speech-to-Text, Text-to-Speech, Vision API
- **Auth**: Firebase Auth
- **Hosting**: Firebase Hosting or Cloud Run

**Why AWS is Better for This Hackathon:**
✅ Amazon requirement
✅ More mature AI/ML services (Bedrock > Vertex AI for Claude access)
✅ Better serverless ecosystem (Lambda + API Gateway)

### If Using Different Frontend Framework

**Vue.js + Nuxt.js:**
- Similar to React + Next.js
- Vue is simpler to learn
- Smaller ecosystem

**Svelte + SvelteKit:**
- Fastest performance (no virtual DOM)
- Smaller bundle sizes
- Less mature ecosystem (fewer libraries)

**React Native (Mobile-First):**
- Native mobile apps (iOS + Android)
- Shared codebase with web (using React Native Web)
- Better performance for gestures (swipe deck)
- **Consideration for V2 or if KIRO supports it**

---

## 11. DEVELOPMENT ROADMAP

### Phase 1: MVP (Weeks 1-6)

**Week 1-2: Setup & Infrastructure**
- [ ] Set up AWS account, Cognito, DynamoDB
- [ ] Create Next.js project with Tailwind
- [ ] Configure Amplify hosting
- [ ] Set up GitHub repo + CI/CD

**Week 3-4: Core Features**
- [ ] Authentication flow
- [ ] Artisan product listing (voice assistant)
- [ ] Integrate AWS Transcribe, Polly, Bedrock
- [ ] Image upload + Rekognition analysis
- [ ] Product preview + publish

**Week 5-6: Buyer Experience**
- [ ] Home feed
- [ ] Swipe discover deck (Framer Motion)
- [ ] Product detail page
- [ ] Cart + checkout (Razorpay integration)

### Phase 2: Beta Testing (Weeks 7-8)
- [ ] Invite 50 artisans for pilot
- [ ] Collect feedback
- [ ] Fix bugs, optimize performance
- [ ] Launch publicly

### Phase 3: Post-Launch (Weeks 9-12)
- [ ] Analytics dashboard
- [ ] Order management
- [ ] Reviews & ratings
- [ ] Scale infrastructure

---

## 12. DEVELOPMENT GUIDELINES

### Code Standards

**File Naming:**
- Components: PascalCase (ProductCard.tsx)
- Utilities: camelCase (formatPrice.ts)
- Pages: kebab-case (product-detail.tsx)

**Component Structure:**
```typescript
// ProductCard.tsx
import React from 'react'
import Image from 'next/image'
import { Product } from '@/types'

interface ProductCardProps {
  product: Product
  onClick: () => void
}

export const ProductCard: React.FC<ProductCardProps> = ({ product, onClick }) => {
  return (
    <div className="rounded-2xl bg-white shadow-md" onClick={onClick}>
      {/* Component JSX */}
    </div>
  )
}
```

**TypeScript Conventions:**
- Use interfaces for props
- Use types for complex unions
- Avoid `any` (use `unknown` if necessary)

### Folder Structure

```
/zariya
├── /app                 # Next.js App Router
│   ├── /api             # API routes
│   ├── /auth            # Auth pages
│   ├── /dashboard       # Artisan dashboard
│   ├── /product         # Product pages
│   ├── layout.tsx       # Root layout
│   └── page.tsx         # Home page
├── /components
│   ├── /ui              # shadcn/ui components
│   ├── /artisan         # Artisan-specific
│   ├── /buyer           # Buyer-specific
│   └── /shared          # Shared components
├── /lib
│   ├── /aws             # AWS SDK wrappers
│   ├── /utils           # Utility functions
│   └── /hooks           # Custom React hooks
├── /public              # Static assets
├── /types               # TypeScript types
├── .env.local           # Environment variables
├── next.config.js       # Next.js config
├── tailwind.config.js   # Tailwind config
└── package.json
```

### AWS Integration Helpers

**Example: Transcribe Helper**
```typescript
// lib/aws/transcribe.ts
import { TranscribeStreamingClient, StartStreamTranscriptionCommand } from '@aws-sdk/client-transcribe-streaming'

export async function transcribeAudio(audioStream: ReadableStream, language: string) {
  const client = new TranscribeStreamingClient({ region: 'us-east-1' })
  
  const command = new StartStreamTranscriptionCommand({
    LanguageCode: language, // 'hi-IN', 'ta-IN', etc.
    MediaEncoding: 'pcm',
    MediaSampleRateHertz: 16000,
    AudioStream: audioStream,
  })
  
  const response = await client.send(command)
  return response.TranscriptResultStream
}
```

---

## 13. KIRO-SPECIFIC INSTRUCTIONS

### Using This Document with KIRO

**Step 1: Feed Complete Context**
Upload these 3 documents to KIRO:
1. ZARIYA_PRD.md (Product requirements)
2. ZARIYA_DESIGN_DOC.md (Visual specifications)
3. ZARIYA_TECH_STACK.md (This document)

**Step 2: Initial Build Prompt**
```
I want to build the Zariya marketplace platform using the following documentation:

[Attach all 3 documents]

Please analyze these documents and create:
1. Complete Next.js 14 project structure
2. AWS Amplify configuration
3. Core authentication flow (AWS Cognito)
4. Database schema (DynamoDB tables)
5. Basic UI components (following the Design Doc)

Start with the homepage and artisan onboarding flow.
Use TypeScript, Tailwind CSS, and follow all specifications in the documents.
```

**Step 3: Iterative Feature Development**
After initial setup, build features incrementally:

```
Feature: Artisan Voice Assistant

Referring to the PRD (Section 2.1, Feature F3) and Tech Stack (Section 3, AI/ML Services), 
please implement:

1. Voice recording component (React)
2. AWS Transcribe integration (real-time)
3. AWS Polly integration (response playback)
4. Conversation state management (React Context)
5. UI: Waveform animation during recording (Framer Motion)

Follow the Design Doc for colors, typography, and animations.
```

**Step 4: Testing & Refinement**
```
Test the voice assistant with this scenario:
[Paste Artisan User Journey from PRD Section 4.1]

Ensure:
- Voice recognition works in Hindi
- TTS responses are natural and warm
- UI follows design specifications (terracotta buttons, warm cream background)
- Errors are handled gracefully (retry mechanism)
```

### KIRO AWS Configuration

**Provide KIRO with AWS Credentials (Securely)**:
```
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=[your-access-key]
AWS_SECRET_ACCESS_KEY=[your-secret-key]

# Cognito
COGNITO_USER_POOL_ID=[your-pool-id]
COGNITO_CLIENT_ID=[your-client-id]

# S3 Buckets
S3_PRODUCT_IMAGES_BUCKET=zariya-product-images
S3_VOICE_RECORDINGS_BUCKET=zariya-voice-recordings

# DynamoDB Tables
DYNAMODB_USERS_TABLE=zariya-users
DYNAMODB_PRODUCTS_TABLE=zariya-products
```

**KIRO Should**:
- Use AWS SDK for JavaScript v3
- Follow least-privilege IAM roles
- Implement error handling for all AWS calls
- Use environment variables (never hardcode credentials)

---

## 14. TROUBLESHOOTING GUIDE

### Common Issues & Solutions

**Issue: "AWS credentials not found"**
- **Solution**: Ensure `.env.local` has AWS keys, or use IAM roles (Amplify auto-provides)

**Issue: "CORS error when calling API"**
- **Solution**: Configure CORS in API Gateway or Next.js API routes
  ```typescript
  // app/api/[route]/route.ts
  export async function GET(request: Request) {
    return new Response(JSON.stringify(data), {
      headers: {
        'Access-Control-Allow-Origin': '*',
        'Content-Type': 'application/json',
      },
    })
  }
  ```

**Issue: "DynamoDB query too slow"**
- **Solution**: Use GSI (Global Secondary Index) instead of full table scan

**Issue: "Lambda cold start latency"**
- **Solution**: Use Provisioned Concurrency (keep 1-2 Lambdas warm)

**Issue: "Image upload fails on mobile"**
- **Solution**: Check file size limit (5MB max), compress before upload

**Issue: "Voice recognition inaccurate for regional accents"**
- **Solution**: Use Custom Vocabulary in AWS Transcribe, train with sample audio

---

## 15. FUTURE TECH CONSIDERATIONS

### V2 Features (Post-MVP)

**Native Mobile Apps**:
- React Native (share logic with web)
- Better performance for swipe gestures
- Push notifications (AWS SNS)
- Offline mode (local database sync)

**Advanced AI**:
- Voice cloning (artisan's own voice for assistant)
- Image generation (AI story visualization)
- Recommendation engine (personalized product suggestions)

**International Expansion**:
- Multi-currency support (Stripe)
- Multi-language (add Arabic, French, etc.)
- Regional AWS deployments (US, Europe, Asia)

**Scalability**:
- Microservices architecture (separate services for auth, products, orders)
- Kubernetes (if containerization needed)
- Read replicas (Aurora PostgreSQL)

---

## 16. APPROVAL & SIGN-OFF

**Tech Stack Document Version**: 1.0
**Last Updated**: 2026-02-15
**Status**: DRAFT - Ready for Amazon Hackathon

**Technical Review Required From:**
- [ ] Backend Lead: [Name]
- [ ] Frontend Lead: [Name]
- [ ] DevOps Lead: [Name]
- [ ] Security Architect: [Name]
- [ ] CTO/Technical Founder: [Name]

**Hackathon Submission Checklist:**
- [ ] All AWS services documented
- [ ] Cost estimation provided
- [ ] Scalability plan outlined
- [ ] Security measures defined
- [ ] Architecture diagram (create separately)

---

**END OF TECH STACK DOCUMENT**

*This document defines the complete technical architecture for Zariya on AWS. All development should follow these specifications. Update this document as technology choices evolve or new AWS services are adopted.*

**For KIRO**: Use this as the authoritative technical reference when building the application. Follow AWS best practices, use SDKs appropriately, and ensure all services integrate seamlessly. Prioritize security, performance, and scalability from day one.
