# ZARIYA - Product Requirement Document (PRD)
## AI-Powered Marketplace for Traditional Artisans

---

## 1. PROJECT OVERVIEW

### Project Name
**Zariya** (meaning: Bridge / Medium / Connection)

### Project Description
Zariya is a voice-first AI-powered marketplace that empowers traditional artisans to list and sell handcrafted products through conversational guidance, eliminating digital literacy barriers. The platform bridges the gap between rural artisans and modern buyers by transforming craft into discoverable, story-rich products.

### Business Goals
1. **Primary Goal**: Enable 10,000+ artisans to list products within first year without technical expertise
2. **Secondary Goal**: Achieve 70%+ voice-guided listing completion rate
3. **Revenue Goal**: Facilitate ₹50 lakhs in GMV within 6 months of launch
4. **Social Impact**: Break language and digital barriers for rural artisan communities

### Target Audiences

#### Primary Users: Artisans (Sellers)
- **Demographics**: Age 25-65, rural/semi-urban India
- **Languages**: Hindi, Tamil, Telugu, Bengali, Marathi, Gujarati, Kannada, Malayalam, English (22 Indian languages supported)
- **Digital Literacy**: Low to moderate (many have smartphones but limited app experience)
- **Pain Points**: 
  - Cannot write compelling product descriptions
  - Struggle with photography and pricing
  - Intimidated by complex e-commerce platforms
  - Language barriers on existing platforms
  - Lack marketing knowledge

#### Secondary Users: Buyers (Customers)
- **Demographics**: Age 22-45, urban/metro India, global diaspora
- **Psychographics**: Appreciate authentic craftsmanship, value stories behind products
- **Behavior**: Mobile-first, accustomed to swipe interfaces (Tinder, Instagram)
- **Pain Points**:
  - Generic mass-produced products on major marketplaces
  - Difficulty discovering unique handcrafted items
  - No connection to artisan stories
  - Boring traditional e-commerce browsing

---

## 2. CORE FEATURES WITH PRIORITIES

### 2.1 ARTISAN FEATURES (Seller Side)

#### MUST-HAVE Features

**F1: Google Authentication**
- Priority: CRITICAL
- Description: One-tap Google sign-in to reduce friction
- User Flow: 
  1. Artisan opens app
  2. Clicks "Continue with Google"
  3. Selects Google account
  4. System extracts first name for personalization
- Success Criteria: 95%+ authentication success rate

**F2: Multi-Language Selection**
- Priority: CRITICAL
- Description: Choose preferred language from 22 Indian languages + English
- User Flow:
  1. After authentication, language selection screen appears
  2. Visual banners showing languages with native script
  3. Artisan selects preferred language
  4. Entire app interface switches to selected language
- Success Criteria: All UI text and voice assistant speaks in chosen language

**F3: AI Voice Assistant ("Zariya Assistant")**
- Priority: CRITICAL - This is the CORE differentiator
- Description: Conversational AI guide in artisan's native language
- Capabilities:
  - Real-time speech-to-text in regional languages
  - Natural text-to-speech responses
  - Context-aware conversation (remembers previous responses)
  - Emotional intelligence (detects frustration, provides encouragement)
  - Dialect and accent recognition
  - Code-switching support (mixing Hindi-English, Tamil-English, etc.)
- Personality Traits:
  - Warm and encouraging tone
  - Uses culturally appropriate honorifics (Ji, Aunty, Uncle)
  - Patient and supportive
  - References regional festivals and traditions
- Success Criteria: 
  - 90%+ voice recognition accuracy
  - 85%+ completion rate for voice-guided listings
  - Average session: 15-20 minutes

**F4: Interactive Tutorial Reel**
- Priority: MUST-HAVE
- Description: Full-screen video tutorial showcasing how to list products
- Features:
  - Swipeable reel-style interface (Instagram Reels/TikTok style)
  - 30-second quick overview
  - Voice assistant introduces itself during tutorial
  - Skip option for returning users
  - Visual step-by-step preview
- Success Criteria: 80%+ new users watch at least 50% of tutorial

**F5: AI-Guided Product Photography**
- Priority: CRITICAL
- Description: Real-time coaching for taking professional product photos
- Features:
  - Live camera viewfinder with AI overlay
  - Real-time suggestions: "Move closer to window", "Rotate 45° left"
  - Lighting quality detection
  - Composition guidance (rule of thirds)
  - Angle recommendations
  - Automatic capture when optimal shot detected
  - Minimum 3 photos required (hero shot + detail shots)
  - Auto-enhancement using AI (brightness, contrast, sharpness)
  - Background blur/removal option
- Technical Requirements:
  - Computer Vision API for real-time analysis
  - On-device processing for low latency
  - Works on low-end Android devices (4GB RAM)
- Success Criteria: 90%+ photos pass quality threshold

**F6: Voice-Based Story Collection**
- Priority: CRITICAL
- Description: AI extracts compelling product stories from artisan's spoken words
- Conversation Flow:
  1. "Tell me about this piece. What makes it special?"
  2. "How did you create it? What technique did you use?"
  3. "How long have you been practicing this craft?"
  4. "What do you hope people feel when they see this?"
  5. "Any special cultural or family significance?"
- AI Processing:
  - Transcribes spoken words to text
  - Identifies emotional and cultural elements
  - Generates 2-3 paragraph compelling narrative
  - Maintains artisan's authentic voice
  - Adds context about craft tradition
  - Suggests improvements while keeping authenticity
- Output: 150-300 word story in artisan's language + English translation
- Success Criteria: 85%+ artisans approve AI-generated story without major edits

**F7: AI Dynamic Pricing Engine**
- Priority: CRITICAL
- Description: Intelligent price suggestion based on multiple factors
- Inputs Collected (via voice):
  - Time spent creating (hours/days)
  - Materials used and approximate cost
  - Complexity level
  - Artisan's skill/experience level
- AI Analysis:
  - Compares similar products on platform
  - Analyzes market rates for category
  - Considers seasonal demand
  - Factors in shipping costs
  - Provides price range with explanation
- Output: 
  - Suggested price: ₹X
  - Price range: ₹Y - ₹Z
  - Rationale: "Similar pottery pieces sell for ₹500-800. Your intricate design justifies premium pricing at ₹750"
- Features:
  - Artisan can adjust suggested price
  - Shows profit margin breakdown
  - Warns if price seems too low/high
- Success Criteria: 70%+ artisans accept suggested price within ±20%

**F8: Trend Optimization & Hashtag Suggestions**
- Priority: MUST-HAVE
- Description: AI analyzes current market trends and suggests optimization
- Features:
  - Real-time trend detection (e.g., "Diwali decorations trending")
  - Relevant hashtag suggestions (#HandmadePottery #TraditionalCraft)
  - Seasonal opportunity alerts
  - Category recommendations
  - Keywords for better discoverability
- Success Criteria: Products with AI suggestions get 2x more views

**F9: Product Preview Page**
- Priority: MUST-HAVE
- Description: Fully editable preview of how product will appear to buyers
- Shows:
  - Hero image + gallery
  - AI-generated story
  - Pricing
  - Product details
  - Shipping information
- Editing Capabilities:
  - Tap any section to re-record voice
  - Retake photos
  - Adjust price
  - Edit story text manually
- Success Criteria: 90%+ artisans view preview before publishing

**F10: Geolocation-Based Shipping Address**
- Priority: MUST-HAVE
- Description: Auto-capture shipping address with manual override
- Features:
  - GPS location detection
  - Reverse geocoding to full address
  - Manual address entry/edit option
  - Saved addresses for future listings
  - Pincode validation
- Success Criteria: 95%+ addresses successfully captured

**F11: Billing & GST Details**
- Priority: MUST-HAVE (for legal compliance)
- Description: Collect billing information for transactions
- Fields:
  - Bank account details (for payments)
  - PAN card (optional for small sellers)
  - GST number (optional, for registered businesses)
  - UPI ID (alternative payment method)
- Features:
  - Voice-guided data entry
  - OCR for card scanning
  - Secure encrypted storage
- Success Criteria: 100% secure data handling, zero breaches

**F12: Product Publishing**
- Priority: CRITICAL
- Description: One-tap publish after review
- Features:
  - Final confirmation prompt
  - Instant live status
  - Share listing on social media (WhatsApp, Facebook)
  - Unique product URL
- Success Criteria: <2 seconds from publish to live

**F13: Artisan Dashboard**
- Priority: MUST-HAVE
- Description: Simple analytics and product management
- Metrics Shown:
  - Total products listed
  - Total views (last 7 days, 30 days)
  - Products in carts/wishlists
  - Sales count and revenue
  - Top-performing products
  - Customer locations (city-level)
- Actions Available:
  - Add new product (CTA button)
  - Edit existing listings
  - Mark products as sold out
  - Respond to buyer messages
  - View pending orders
- Design: Visual, icon-heavy, minimal text
- Success Criteria: 80%+ artisans check dashboard weekly

#### SHOULD-HAVE Features

**F14: Social Media Marketing Toolkit**
- Priority: SHOULD-HAVE
- Description: AI-generated marketing content
- Outputs:
  - Instagram captions (with emojis)
  - Trending hashtags
  - Short-form video scripts
  - WhatsApp message templates
- Success Criteria: 40%+ artisans use generated content

**F15: Order Management**
- Priority: SHOULD-HAVE
- Description: Track and fulfill orders
- Features:
  - Order notifications
  - Shipping label generation
  - Order status updates
  - Customer communication
- Success Criteria: 95%+ orders fulfilled within 3 days

**F16: Performance Insights**
- Priority: SHOULD-HAVE
- Description: Deeper analytics on what's working
- Insights:
  - Best time to post products
  - Most popular categories for your style
  - Price optimization suggestions
  - Competitor analysis
- Success Criteria: 50%+ artisans engage with insights

#### NICE-TO-HAVE Features

**F17: Voice Cloning**
- Priority: NICE-TO-HAVE (Future)
- Description: Use artisan's own voice for assistant responses
- Success Criteria: 30%+ adoption if implemented

**F18: Offline Mode**
- Priority: NICE-TO-HAVE
- Description: Basic functionality without internet
- Features: Photo capture, voice recording (sync when online)
- Success Criteria: Works in areas with intermittent connectivity

---

### 2.2 BUYER FEATURES (Customer Side)

#### MUST-HAVE Features

**F19: Premium Home Feed**
- Priority: CRITICAL
- Description: Curated feed of trending and featured products
- Layout:
  - Hero banner (featured artisan or collection)
  - Trending products carousel
  - Category quick links
  - Featured artisans section
  - New arrivals
  - Stories/testimonials section
- Design: High-quality imagery, warm aesthetic, story-driven
- Success Criteria: 60%+ users scroll beyond fold

**F20: Bottom Navigation Bar**
- Priority: MUST-HAVE
- Description: Persistent navigation with 4 main sections
- Tabs:
  1. **Home** (🏠): Main feed
  2. **Categories** (📂): Category browser
  3. **Discover** (✨): Swipe deck
  4. **Profile** (👤): User account
- Design: Fixed bottom bar, clear icons, active state indication
- Success Criteria: Users navigate to all 4 sections in first session

**F21: Curved Category Journey UI**
- Priority: MUST-HAVE (Unique differentiator)
- Description: Duolingo-style visual path for browsing categories
- Categories (15-20):
  - Home Décor
  - Pottery & Ceramics
  - Textiles & Fabrics
  - Jewelry & Accessories
  - Traditional Clothing
  - Art & Paintings
  - Woodwork
  - Metalwork
  - Toys & Games
  - Kitchen & Dining
  - Spiritual & Religious
  - Bags & Pouches
  - Seasonal Décor
  - Gifting Items
  - Custom Requests
- Visual Design:
  - Winding snake-like path
  - Each category as a node/bubble
  - Beautiful product thumbnail inside bubble
  - Category name below
  - Unlock/progress metaphor (all unlocked, but visual journey)
  - Animations on scroll/tap
- Interaction:
  - Tap category → Filter to that category's products
  - Smooth scroll animation along path
  - Haptic feedback on selection
- Success Criteria: 70%+ users explore via category journey vs. search

**F22: Swipe-Based Discover Deck**
- Priority: CRITICAL (Signature feature)
- Description: Tinder-style product discovery with gesture controls
- Gesture Mapping:
  - **Swipe Left**: Hide product (don't show again)
  - **Swipe Right**: Add to cart
  - **Swipe Up**: Add to wishlist
  - **Long Press**: Appreciate artisan (heart animation + counter increment)
  - **Tap**: View product detail page
- Card Design:
  - Full-screen product hero image
  - Gradient overlay at bottom
  - Product name + price
  - Artisan name + location
  - Quick story snippet (50 characters)
  - Gesture hint icons (first 3 cards)
- Smart Features:
  - **Undo** button (5-second window to reverse action)
  - **Preload next 3 cards** for smooth swiping
  - Haptic feedback on gestures
  - Smooth physics-based animations
  - Recommendation algorithm learns from swipes
- Algorithm:
  - Collaborative filtering based on swipe patterns
  - Category preference learning
  - Price range detection
  - Artisan diversity (don't show same artisan repeatedly)
- Success Criteria: 
  - 80%+ engagement with swipe deck
  - Average 50+ swipes per session
  - 15%+ swipe-to-cart conversion rate

**F23: Product Detail Page**
- Priority: CRITICAL
- Description: Immersive, story-rich product page
- Layout (Vertical Scroll):
  1. **Hero Image Section**:
     - Full-width hero image
     - Image gallery dots/swipe indicator
     - Swipeable image carousel
  2. **Product Header**:
     - Product name (large, elegant typography)
     - Price (prominent)
     - Artisan name + avatar (tappable → artisan profile)
     - Location pin icon + city
  3. **Artisan Story Section**:
     - "Story Behind This Craft" heading
     - Expandable story text (AI-generated narrative)
     - "Read More" if story exceeds 150 words
     - Background: Warm, textured
  4. **Product Details**:
     - Materials used
     - Dimensions/size
     - Care instructions
     - Crafting time
     - Stock status
  5. **Shipping & Returns**:
     - Estimated delivery
     - Shipping cost
     - Return policy
  6. **Action Buttons** (Fixed Bottom):
     - Add to Wishlist (heart icon)
     - Add to Cart (primary CTA)
- Success Criteria: 40%+ conversion from view to cart

**F24: Cart System**
- Priority: MUST-HAVE
- Description: Standard e-commerce cart functionality
- Features:
  - Quantity adjustment
  - Remove items
  - Apply coupon codes
  - Shipping cost calculation
  - Total price breakdown
  - Guest checkout option
  - Saved cart (persists across sessions)
- Success Criteria: <5% cart abandonment rate

**F25: Wishlist System**
- Priority: MUST-HAVE
- Description: Save products for later
- Features:
  - Quick add from swipe deck
  - Organized wishlist view
  - Move to cart from wishlist
  - Share wishlist
  - Price drop notifications (Nice-to-have)
- Success Criteria: 50%+ users create wishlist

**F26: Artisan Appreciation System**
- Priority: SHOULD-HAVE
- Description: Show love to artisans without purchasing
- Features:
  - Long-press on product card to send appreciation
  - Heart animation + count increment
  - Artisan receives notification
  - Public appreciation counter visible on profile
  - Optional: Leave appreciation message
- Impact: Builds artisan confidence, community engagement
- Success Criteria: 10,000+ appreciations per month

**F27: Artisan Profile Page**
- Priority: SHOULD-HAVE
- Description: Learn about the artisan behind the craft
- Content:
  - Profile photo
  - Artisan name + location
  - Craft specialty
  - Years of experience
  - Bio/story
  - Workshop photos (if available)
  - All products by artisan
  - Appreciation count
  - Follow button (Nice-to-have)
- Success Criteria: 30%+ users view artisan profiles

**F28: User Profile & Account**
- Priority: MUST-HAVE
- Description: Buyer account management
- Sections:
  - Profile settings (name, email, phone)
  - Order history
  - Saved addresses
  - Payment methods
  - Wishlist access
  - Notifications settings
  - Language preference
  - Logout
- Success Criteria: 90%+ users complete profile

#### SHOULD-HAVE Features

**F29: Search & Filters**
- Priority: SHOULD-HAVE
- Description: Traditional search functionality
- Features:
  - Text search
  - Voice search
  - Filters: Price range, category, location, rating
  - Sort: Trending, newest, price (low/high)
- Success Criteria: 30%+ users use search

**F30: AI Story Visualization**
- Priority: SHOULD-HAVE (Premium feature)
- Description: Generate AI image illustrating product's cultural story
- Features:
  - "Visualize Story" button on product page
  - Generates unique illustration using Generative AI
  - Shows cultural context, tradition, or inspiration
  - Saves to product gallery
- Technical: Uses image generation models
- Success Criteria: 20%+ users engage with feature

**F31: Reviews & Ratings**
- Priority: SHOULD-HAVE
- Description: Post-purchase review system
- Features:
  - 5-star rating
  - Text review
  - Photo upload
  - Verified purchase badge
- Success Criteria: 40%+ orders get reviewed

#### NICE-TO-HAVE Features

**F32: Live Chat with Artisan**
- Priority: NICE-TO-HAVE
- Description: Direct messaging between buyer and artisan
- Success Criteria: 10%+ pre-purchase inquiries

**F33: Custom Order Requests**
- Priority: NICE-TO-HAVE
- Description: Request personalized/custom variations
- Success Criteria: 5%+ orders are customized

---

## 3. PAGES STRUCTURE

### Artisan App (Seller Side)
Total Pages: 12

1. **Authentication Page** (`/auth`)
   - Google sign-in button
   - "Continue as Guest" (limited features)

2. **Language Selection Page** (`/language-select`)
   - Grid of language banners
   - Visual flags/icons for each language

3. **User Type Selection Page** (`/user-type`)
   - "I am an Artisan" (sell button)
   - "I am a Buyer" (buy button)
   - Large visual cards

4. **Tutorial Reel Page** (`/tutorial`)
   - Full-screen video reel
   - Voice assistant introduction
   - Skip button

5. **Voice Assistant Session Page** (`/list-product`)
   - Active voice conversation UI
   - Visual prompts
   - Waveform animation during speech
   - Transcription display

6. **Photo Capture Page** (`/photo-guide`)
   - Live camera view
   - AI overlay with guidance
   - Thumbnail gallery of captured photos

7. **Story Review Page** (`/story-review`)
   - AI-generated story display
   - Edit option
   - Re-record button

8. **Pricing Page** (`/pricing`)
   - AI suggested price display
   - Rationale explanation
   - Manual adjustment slider

9. **Shipping Details Page** (`/shipping`)
   - Auto-filled address from GPS
   - Edit address form
   - Save address toggle

10. **Billing Details Page** (`/billing`)
    - Bank account form
    - GST/PAN fields
    - Secure input indicators

11. **Product Preview Page** (`/preview`)
    - Final product card preview
    - Edit buttons for each section
    - Publish CTA

12. **Artisan Dashboard Page** (`/dashboard`)
    - Analytics widgets
    - Product grid
    - Add product FAB button
    - Quick actions

### Buyer App (Customer Side)
Total Pages: 10

1. **Authentication Page** (`/auth`)
   - Same as artisan

2. **Language Selection Page** (`/language-select`)
   - Same as artisan

3. **Home Feed Page** (`/home`)
   - Hero banner
   - Trending products
   - Category quick links
   - Featured artisans

4. **Category Journey Page** (`/categories`)
   - Curved path UI
   - Category bubbles
   - Animated scroll

5. **Discover Swipe Deck Page** (`/discover`)
   - Full-screen swipe cards
   - Gesture controls
   - Undo button

6. **Product Detail Page** (`/product/:id`)
   - Hero image gallery
   - Story section
   - Product details
   - Add to cart/wishlist buttons

7. **Cart Page** (`/cart`)
   - Cart items list
   - Price breakdown
   - Checkout CTA

8. **Wishlist Page** (`/wishlist`)
   - Saved products grid
   - Move to cart option

9. **Artisan Profile Page** (`/artisan/:id`)
   - Artisan bio
   - Products grid
   - Appreciation button

10. **User Profile Page** (`/profile`)
    - Account settings
    - Order history
    - Saved addresses
    - Notifications

---

## 4. USER JOURNEYS

### 4.1 Artisan User Journey: First-Time Listing

**Context**: Ramesh, a 45-year-old pottery artisan from rural Maharashtra, wants to sell his handcrafted clay pots online. He has a smartphone but limited digital literacy.

**Step-by-Step Flow**:

1. **Discovery & Download** (External)
   - Hears about Zariya from local artisan community
   - Downloads app from Google Play Store

2. **Authentication** (30 seconds)
   - Opens app
   - Sees "Continue with Google" button (in Marathi)
   - Taps button → Google account selection
   - Authenticated instantly
   - System extracts first name: "Ramesh"

3. **Language Selection** (10 seconds)
   - Presented with language banners
   - Selects "मराठी" (Marathi)
   - UI switches to Marathi

4. **User Type Selection** (5 seconds)
   - Sees two large cards:
     - "मी कारागीर आहे" (I am an Artisan)
     - "मी खरेदीदार आहे" (I am a Buyer)
   - Taps "I am an Artisan"

5. **Tutorial Reel** (30-60 seconds)
   - Full-screen tutorial video plays (in Marathi)
   - Voice assistant introduces itself:
     - "नमस्कार रमेश! मी तुमची मित्र, झरिया आहे. मी तुम्हाला तुमचे उत्पादन विकण्यासाठी मदत करेन." 
     - (Hello Ramesh! I'm your friend, Zariya. I'll help you sell your products.)
   - Shows quick overview of photo → story → pricing → publish
   - Ramesh swipes up to continue

6. **Voice Assistant Activation** (1 minute)
   - Voice assistant starts conversation (in Marathi):
     - "चला सुरुवात करूया! तुम्ही आज कोणते उत्पादन विकू इच्छिता?"
     - (Let's begin! What product do you want to sell today?)
   - Ramesh speaks: "माझे मातीचे भांडे" (My clay pots)
   - Assistant: "छान! आता तुमचे भांडे चांगल्या प्रकाशात ठेवा आणि फोटो काढूया."
     - (Great! Now let's place your pot in good light and take photos.)

7. **Product Photography** (3-5 minutes)
   - Camera opens with live AI guidance
   - Visual overlay: "खिडकीजवळ जा" (Move near window)
   - Ramesh moves toward window
   - Overlay: "परफेक्ट! आता भांडे दाखवा" (Perfect! Now show the pot)
   - Ramesh holds pot in frame
   - Auto-capture triggers when optimal
   - "उत्तम! आणखी दोन फोटो काढूया वेगळ्या कोनातून"
     - (Excellent! Let's take two more from different angles)
   - Completes 4 photos total
   - AI auto-enhances photos

8. **Story Collection** (5 minutes)
   - Voice assistant asks questions:
     - Q1: "हे भांडे तुम्ही कसे बनवले?" (How did you make this pot?)
     - A1: Ramesh describes hand-throwing technique, using local red clay
     - Q2: "तुम्ही हे कितवा वेळापासून करत आहात?" (How long have you been doing this?)
     - A2: "माझ्या वडिलांकडून शिकलो, 20 वर्षांपासून" (Learned from father, 20 years)
     - Q3: "या भांड्याचे काय खास आहे?" (What's special about this pot?)
     - A3: "हातपाईने बनवलेले, घरातल्या रांगोळ्यासारखे डिझाईन"
       (Handmade, design like home rangoli patterns)
   - AI processes responses
   - Generates story in Marathi + English translation:
     > "Crafted by Ramesh Patil, who learned this ancient art from his father over 20 years ago. Each pot is hand-thrown using locally sourced red clay from Maharashtra's rich soil. The intricate rangoli-inspired patterns are carefully etched by hand, making each piece one-of-a-kind. Perfect for storing water or as a beautiful decorative piece celebrating traditional Maharashtrian craftsmanship."

9. **Story Review** (1 minute)
   - AI reads story aloud in Marathi
   - Ramesh listens
   - "तुम्हाला ही कथा आवडली का? काही बदलायचं आहे का?"
     (Do you like this story? Want to change anything?)
   - Ramesh approves

10. **Pricing Guidance** (3 minutes)
    - Assistant asks:
      - "हे बनवण्यासाठी किती वेळ लागला?" (How long did it take to make?)
      - Answer: "2 दिवस" (2 days)
      - "मातीचा खर्च किती?" (Cost of clay?)
      - Answer: "₹50"
    - AI calculates:
      - Labor: 2 days × 8 hours × ₹100/hour = ₹1,600
      - Materials: ₹50
      - Overhead: ₹150
      - Total cost: ₹1,800
      - Suggested retail: ₹2,500 (38% margin)
    - Assistant presents:
      - "तुमच्यासारखी भांडी ₹2,000-₹3,000 मध्ये विकली जातात. मी ₹2,500 सुचवितो."
        (Similar pots sell for ₹2,000-₹3,000. I suggest ₹2,500.)
    - Ramesh agrees

11. **Product Details** (2 minutes)
    - Assistant asks additional questions:
      - Size, weight, care instructions
      - Ramesh answers via voice
      - System populates fields

12. **Shipping Address** (1 minute)
    - GPS auto-detects location
    - Shows: "Waluj, Aurangabad, Maharashtra 431136"
    - "हा तुमचा पत्ता बरोबर आहे का?" (Is this your correct address?)
    - Ramesh confirms

13. **Billing Details** (2 minutes)
    - Assistant guides through bank details
    - Ramesh provides account number, IFSC
    - (Skips GST - not registered)

14. **Product Preview** (1 minute)
    - Shows final product card:
      - Hero image, title, price, story
    - "असे दिसेल तुमचे उत्पादन. Publish करायचे का?"
      (This is how your product will look. Publish?)
    - Ramesh taps "Publish"

15. **Success & Dashboard** (30 seconds)
    - Celebration animation
    - "शाब्बास! तुमचे उत्पादन आता live आहे!"
      (Congratulations! Your product is now live!)
    - Redirects to dashboard
    - Shows: 1 product listed, 0 views (so far)
    - Prompts: "Share on WhatsApp" or "Add another product"

**Total Time**: 18-22 minutes for first listing

**Key Success Factors**:
- ✅ Zero typing required (all voice-based)
- ✅ Native language support (Marathi)
- ✅ Simple, guided steps
- ✅ Instant feedback and encouragement
- ✅ Professional-looking output without expertise

---

### 4.2 Buyer User Journey: Product Discovery to Purchase

**Context**: Priya, a 28-year-old marketing professional from Bangalore, loves authentic handcrafted home décor.

**Step-by-Step Flow**:

1. **App Discovery** (External)
   - Sees Instagram ad featuring beautiful handcrafted products
   - Intrigued by "Swipe to discover authentic crafts"
   - Taps "Download App"

2. **Authentication** (20 seconds)
   - Opens app
   - Taps "Continue with Google"
   - Authenticated instantly

3. **Language Selection** (5 seconds)
   - Selects "English"

4. **User Type Selection** (5 seconds)
   - Taps "I am a Buyer"

5. **Home Feed - First Impression** (1-2 minutes)
   - Lands on beautiful home feed
   - Hero banner: Featured collection "Diwali Décor"
   - Scrolls through trending products
   - Sees:
     - Handwoven baskets from Assam
     - Blue pottery from Jaipur
     - Terracotta lamps from Tamil Nadu
   - Taps on blue pottery item → redirects to product detail page

6. **Product Detail Page** (2 minutes)
   - Views hero image: Beautiful cobalt blue ceramic bowl
   - Swipes through gallery (4 images)
   - Price: ₹1,850
   - Artisan: "Meera Kumari, Jaipur, Rajasthan"
   - Reads story:
     > "Meera has been practicing the 600-year-old art of Jaipur Blue Pottery for over 15 years, learned from her grandmother. Unlike regular pottery, blue pottery is fired at low temperature, making it eco-friendly. This bowl features hand-painted floral patterns using natural dyes..."
   - Impressed by story, but wants to explore more
   - Taps "Back" to home feed

7. **Category Journey Exploration** (2 minutes)
   - Taps "Categories" tab in bottom nav
   - Sees beautiful curved path with category bubbles:
     - Home Décor → Pottery → Textiles → Jewelry → Art...
   - Scrolls down the winding path
   - Taps "Home Décor" bubble

8. **Discover Swipe Deck** (10 minutes)
   - Automatically redirected to Discover tab
   - Filters applied: Home Décor category
   - First card: Macramé wall hanging
     - Priya swipes left (not her style)
   - Second card: Brass Ganesha statue
     - Looks beautiful! Swipes up (adds to wishlist)
   - Third card: Handwoven basket set
     - Perfect for her living room! Swipes right (adds to cart)
   - Fourth card: Terracotta planter
     - Taps to view details (opens product page)
     - Reads story about artisan from Pondicherry
     - Long-presses card (sends appreciation ❤️)
     - Closes detail page, returns to swipe deck
   - Continues swiping...
   - Fifth card: Ramesh's clay pot (from Artisan Journey!)
     - Beautiful rangoli design catches her eye
     - Swipes right (adds to cart)
   - Total: 50 swipes in session
     - 30 swipes left (hidden)
     - 2 swipes right (cart)
     - 3 swipes up (wishlist)
     - 1 long-press (appreciation)

9. **Cart Review** (2 minutes)
   - Taps cart icon (shows "2" badge)
   - Sees:
     1. Handwoven basket set - ₹1,200
     2. Clay pot with rangoli design - ₹2,500
   - Subtotal: ₹3,700
   - Shipping: ₹150
   - Total: ₹3,850
   - Applies coupon: "FIRST10" (10% off)
   - New total: ₹3,515

10. **Checkout** (3 minutes)
    - Taps "Proceed to Checkout"
    - Enters shipping address (Bangalore)
    - Selects payment: UPI
    - Reviews order summary
    - Taps "Place Order"
    - Payment successful ✅

11. **Post-Purchase** (1 minute)
    - Order confirmation screen
    - Estimated delivery: 5-7 days
    - Option to track order
    - Prompt: "Want to discover more?"

12. **Return to Explore** (Ongoing)
    - Returns to Discover deck
    - Continues swiping
    - Adds 2 more items to wishlist for later

**Total Time**: 20-25 minutes from download to purchase

**Key Success Factors**:
- ✅ Engaging swipe interface (addictive)
- ✅ Story-driven product pages (emotional connection)
- ✅ Smooth, intuitive UX
- ✅ Fast checkout process
- ✅ Discovered products she wouldn't have found via search

---

## 5. SUCCESS METRICS & KPIs

### Artisan (Seller) Metrics

**Acquisition Metrics**:
- Target: 10,000 artisan signups in Year 1
- Monthly Growth Rate: 15% MoM
- Referral Rate: 30% of signups from existing artisans

**Engagement Metrics**:
- **Listing Completion Rate**: 85%+ complete their first listing
- **Average Time to First Listing**: <20 minutes
- **Voice Session Completion**: 70%+ complete full voice-guided session
- **Photo Quality Pass Rate**: 90%+ photos meet quality threshold
- **Story Approval Rate**: 85%+ approve AI-generated story without major edits
- **Pricing Acceptance**: 70%+ accept suggested price within ±20%
- **Dashboard Return Rate**: 80%+ return to dashboard within 7 days

**Retention Metrics**:
- **7-Day Retention**: 60%+ artisans return within week
- **30-Day Retention**: 40%+ active after month
- **Multiple Listings**: 50%+ list 3+ products in first month

**Quality Metrics**:
- **Voice Recognition Accuracy**: 90%+ (across all languages)
- **Photo Enhancement Success**: 95%+ photos improved by AI
- **Listing Rejection Rate**: <5% fail moderation

### Buyer (Customer) Metrics

**Acquisition Metrics**:
- Target: 100,000 buyers in Year 1
- Organic Growth: 40% from social media, 30% referrals, 30% paid ads
- Install-to-Signup Rate: 70%+

**Engagement Metrics**:
- **Swipe Deck Engagement**: 80%+ users engage with swipe deck in first session
- **Average Swipes per Session**: 50+
- **Swipe-to-Cart Conversion**: 15%+ of right swipes
- **Swipe-to-Wishlist Conversion**: 10%+ of up swipes
- **Session Duration**: 8+ minutes average
- **Product Detail Views**: 5+ per session
- **Category Journey Exploration**: 70%+ users explore categories

**Conversion Metrics**:
- **View-to-Cart Rate**: 40%+ add to cart from product page
- **Cart-to-Purchase Rate**: 60%+ complete checkout
- **Overall Conversion Rate**: 5%+ (from visit to purchase)
- **Average Order Value (AOV)**: ₹2,500+
- **Repeat Purchase Rate**: 30%+ within 90 days

**Retention Metrics**:
- **7-Day Retention**: 50%+ return within week
- **30-Day Retention**: 30%+ active after month
- **Monthly Active Users (MAU)**: 50,000+ by Month 6

**Social Metrics**:
- **Appreciation Actions**: 10,000+ appreciations per month
- **Wishlist Creation**: 50%+ users create wishlist
- **Share Rate**: 20%+ share products on social media

### Platform-Wide Metrics

**GMV (Gross Merchandise Value)**:
- **Month 1**: ₹2 lakhs
- **Month 3**: ₹10 lakhs
- **Month 6**: ₹50 lakhs
- **Year 1**: ₹5 crores

**Revenue Metrics** (10% commission):
- **Monthly Revenue Target**: ₹50,000 (Month 6)
- **Break-even**: Month 9

**Technical Metrics**:
- **App Load Time**: <2 seconds
- **Voice Response Latency**: <500ms
- **Crash Rate**: <0.1%
- **API Success Rate**: 99.5%+
- **Image Upload Success**: 98%+

**Customer Satisfaction**:
- **Artisan NPS Score**: 70+
- **Buyer NPS Score**: 60+
- **App Store Rating**: 4.5+ stars
- **Support Response Time**: <2 hours

---

## 6. OUT OF SCOPE (V1)

### Features NOT Included in First Version:

1. **International Shipping**: V1 is India-only
2. **Multi-Vendor Stores**: Each artisan = single seller (no store concept)
3. **Buyer-Artisan Live Chat**: No real-time messaging in V1
4. **Video Content**: Only images, no video uploads
5. **Subscription/Membership**: All listings free for artisans initially
6. **Advanced Analytics**: Basic dashboard only (no deep dive reports)
7. **Social Features**: No following, commenting, or social feed
8. **Auction/Bidding**: Fixed price only
9. **Gift Cards**: Not available in V1
10. **Loyalty Program**: No reward points system
11. **Offline Stores**: No physical pickup points
12. **B2B Functionality**: Consumer marketplace only
13. **Wholesale Orders**: Individual retail only
14. **API for Third Parties**: No external integrations
15. **White Label**: Single-brand platform (Zariya)

---

## 7. TECHNICAL REQUIREMENTS SUMMARY

### Must Support:
- **Platforms**: Android 8.0+, iOS 13+, Web (responsive)
- **Languages**: 22 Indian languages + English
- **Voice**: Real-time speech recognition with accent adaptation
- **Offline**: Basic functionality (photo capture, voice recording with sync)
- **Low-End Devices**: Smooth performance on 4GB RAM Android phones
- **Image Processing**: Client-side compression, max 1200px preview
- **Network**: Works on 3G connections (graceful degradation)

### Performance Targets:
- **App Load**: <2 seconds on 4G
- **Voice Latency**: <500ms for STT/TTS
- **Image Upload**: <3 seconds per photo
- **Swipe Deck Preload**: Next 3 cards cached
- **Page Transitions**: 60fps animations

### Security & Compliance:
- **Data Encryption**: All user data encrypted at rest and in transit
- **Voice Consent**: Explicit permission before recording
- **Payment Security**: PCI DSS compliant
- **GST Compliance**: Proper tax handling
- **GDPR-like Privacy**: User data export/deletion on request

---

## 8. ASSUMPTIONS & DEPENDENCIES

### Assumptions:
1. Artisans have Android smartphones (6.0+)
2. Basic smartphone literacy (can tap, swipe, use camera)
3. Internet connectivity (even if intermittent)
4. Payment integration partners available (Razorpay, Stripe, etc.)
5. Logistics partners for shipping (Delhivery, Blue Dart, etc.)
6. Artisans willing to learn new platform (incentivized by ease of use)

### Dependencies:
1. **AWS AI Services**: 
   - Amazon Transcribe (Speech-to-Text)
   - Amazon Polly (Text-to-Speech)
   - Amazon Bedrock/Claude (Story generation, pricing AI)
   - Amazon Rekognition (Image analysis, enhancement)
2. **Payment Gateway**: Razorpay or Stripe integration
3. **Shipping API**: Delhivery or Shiprocket for logistics
4. **Maps API**: Google Maps or Mapbox for geolocation
5. **Storage**: AWS S3 for images and audio
6. **Database**: AWS DynamoDB or RDS
7. **Hosting**: AWS Amplify or EC2
8. **CDN**: AWS CloudFront for fast image delivery
9. **Analytics**: AWS Pinpoint or Google Analytics
10. **Push Notifications**: AWS SNS or Firebase Cloud Messaging

---

## 9. RISKS & MITIGATION

### Risk 1: Voice Recognition Accuracy in Regional Languages
- **Impact**: High (core feature failure)
- **Mitigation**: 
  - Use state-of-the-art Amazon Transcribe with custom vocabulary
  - Collect training data from pilot artisan group
  - Fallback to text input if voice fails 3x

### Risk 2: Low Digital Literacy Among Artisans
- **Impact**: High (adoption barrier)
- **Mitigation**:
  - Extremely simple, intuitive UI
  - Comprehensive tutorial reel
  - In-person training in artisan hubs
  - WhatsApp support in regional languages

### Risk 3: Image Quality on Low-End Phones
- **Impact**: Medium (affects product presentation)
- **Mitigation**:
  - Aggressive AI enhancement
  - Real-time guidance improves raw capture
  - Multiple photo attempts allowed

### Risk 4: Pricing Inaccuracy
- **Impact**: Medium (artisan trust)
- **Mitigation**:
  - Learn from actual sales data
  - Always allow manual override
  - Transparent pricing rationale

### Risk 5: Logistics Challenges in Rural Areas
- **Impact**: High (fulfillment failure)
- **Mitigation**:
  - Partner with multiple logistics providers
  - Pincode serviceability check before listing
  - Artisan can choose local pickup option

### Risk 6: Buyer Trust in Handcrafted Quality
- **Impact**: Medium (conversion rate)
- **Mitigation**:
  - Rich product stories build trust
  - Buyer reviews and ratings
  - Money-back guarantee
  - Verification badges for artisans

### Risk 7: Platform Commission Resistance
- **Impact**: Medium (artisan retention)
- **Mitigation**:
  - Free listings for first 6 months
  - Transparent, fair commission (10%)
  - Show value: "We bring you customers you'd never reach"

---

## 10. FUTURE ROADMAP (Post-V1)

### Phase 2 (Months 7-12):
- Buyer-artisan messaging
- Video product tours
- Live workshops/streams
- International shipping
- Bulk/wholesale orders
- Artisan subscription tiers

### Phase 3 (Year 2):
- Mobile app (native iOS/Android)
- Voice cloning for artisan's own voice
- AR try-on for jewelry/textiles
- AI personalized recommendations
- Artisan communities/forums
- Cross-border payments

### Phase 4 (Year 3):
- B2B marketplace
- White-label solutions
- API for third-party integrations
- Physical experience stores
- Craft tourism integration
- Artisan training programs

---

## 11. OPEN QUESTIONS

1. **Commission Structure**: Final decision on platform commission % (10%? 15%?)
2. **Moderation**: How to moderate listings for quality/appropriateness? Manual? AI? Hybrid?
3. **Returns Policy**: Who bears shipping cost for returns? Artisan? Platform?
4. **Quality Standards**: What's minimum quality bar for listings?
5. **Artisan Verification**: How to verify authenticity of artisans? Documents? In-person?
6. **Exclusive Listings**: Should artisans be allowed to sell on other platforms?
7. **Pricing Floor**: Minimum product price to ensure quality perception?
8. **Language Model**: Which LLM for story generation? Claude? GPT-4? Gemini?
9. **Moderation Language**: How to moderate stories in 22 languages?
10. **Payment Terms**: Instant payout? 7-day hold? 30-day hold?

---

## 12. APPROVAL & SIGN-OFF

This PRD requires approval from:
- [ ] Product Manager: [Name]
- [ ] Engineering Lead: [Name]
- [ ] Design Lead: [Name]
- [ ] Founder/CEO: [Name]

**Document Version**: 1.0
**Last Updated**: 2026-02-15
**Status**: DRAFT - Ready for Review

---

**END OF PRD**

*This document serves as the complete blueprint for building Zariya V1. All features, flows, and specifications are defined here. Use this as the single source of truth when building with KIRO or communicating with stakeholders.*
