# Team Purple — Ad Posting

## Mission

Make the ad posting experience on Kleinanzeigen as fast, intuitive, and accurate as possible for users.

## Responsibilities

- The end-to-end ad creation flow (title, description, photos, price, location)
- User-facing UI/UX for posting
- Integration of AI suggestions into the posting form
- Publishing and draft management

## Current Challenges

- Users often pick the wrong category manually → high mis-categorization rate
- Writing good ad titles/descriptions is hard for non-expert sellers
- Photo quality is inconsistent, leading to lower engagement

## AI Opportunities

### 1. Smart Category Suggestion
- As the user types a title or description, suggest the most relevant category in real time
- Powered by **Team Black's categorization API**
- Show confidence score to help users trust the suggestion

### 2. Title & Description Assistant
- AI-generated suggestions for ad titles and descriptions based on item type
- Help users write clearer, more complete listings

### 3. Price Recommendation
- Suggest a price range based on category, condition, and location
- Reduce time-to-post and improve price accuracy

### 4. Photo Guidance
- Detect photo quality issues (blur, wrong item, etc.)
- Suggest retaking or reordering photos

## Integration Points with Team Black

| What | Direction | Notes |
|------|-----------|-------|
| Category suggestion during posting | Purple → Black API | Real-time, low latency needed |
| User-selected category feedback | Purple → Black | Used to improve model training |
| Mis-categorization reports | Purple → Black | User corrections as training signal |

## Key Metrics

- Time-to-post (minutes)
- Category acceptance rate (user accepts AI suggestion)
- Ad quality score (completeness, engagement)
- Mis-categorization rate post-publish
