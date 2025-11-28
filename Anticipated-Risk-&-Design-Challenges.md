## Summary of Issues Resolved

The following issues were resolved as part of our Jira tickets:

- **COM-17** - Implement geolocation services for mapping reports  
- **COM-28** - Add settings and profile management screens  
- **COM-29** - Write unit tests for backend API endpoints  
- **COM-42** - Develop API endpoint for Hazards  
- **COM-43** - Create Lost and Found form  
- **COM-44** - Create Hazard Form  
- **COM-45** - Develop API endpoints for Events  
- **COM-46** - Create Event form  
- **COM-47** - Create buttons to navigate to reporting forms  
- **COM-54** - Create Figma design  
- **COM-59** - Create API Endpoints for Lost and Found  
- **COM-60** - Add optional picture upload for lost and found  
- **COM-61** - Add Event Tab Button on Home Page  
- **COM-64** - Add code comments  
- **COM-65** - Format project with Prettier  
- **COM-66** - Add pins to map  
- **COM-67** - Add Distance Viewer  
- **COM-27** - Implement push notifications
- **COM-30** - Added comprehensive test suite
- **COM-71** - Add report details page
- **COM-73** - Update forums page UI to match new design
- **COM-75** - Implement report filtering functionality
- **COM-76** - Updated Sign Up/Sign In Page and Filter Bar UI
- **COM-78** - Brought down top menu bar
- **COM-79** - Updated Settings UI
- **COM-80** - Unselect pin after clicking off of it
- **COM-81** - Extract marker constants for better code organization
- **COM-92** - Implement Welcome Page
- **COM-103** - Made images expandable

These resolutions contributed to the app’s ability to support structured user reports, dynamic map interaction, and seamless form-based submissions.

---

## Anticipated Challenges & Mitigation Strategies

As we continue scaling and refining CommUnity, we’ve identified the following technical challenges:

### Real-Time Updates at Scale
Handling real-time location-based updates for potentially hundreds or thousands of users simultaneously is a major performance concern.
- **Caching & Indexing**: Database queries are optimized with indexes, and frequent queries are cached where appropriate  
- **Scalability**: Application will be deployed with horizontal scaling using AWS or Google Cloud services and load balancers

### Cross-Platform Compatibility
React Native’s varying behavior across iOS and Android poses challenges in rendering maps, buttons, and forms uniformly.
- **Cross-Platform Testing**: Regular QA sessions with both Android and iOS devices to detect and patch UI inconsistencies early  
- **CI/CD Pipeline**: GitHub Actions run type checks, linting, and automated tests to catch issues before release

### Geolocation Services
Originally, the application was planned with **Google Maps API** for geolocation and visualization. However, due to pricing and API key limits, we are now planning to use **OpenStreetMap** through libraries like:

- `react-native-maps` (with OpenStreetMap tile provider)
- `Leaflet` (optional future integration via webview if needed)

**Benefits of using OpenStreetMap:**
- Fully **open-source** and free for most use cases  
- No API key or billing setup required  
- Highly customizable tiles and styling options

---

## Legal and Social Issues

### Data Privacy

- Complies with international data protection standards (e.g., **GDPR**, **PIPEDA**)  
- Implements **encryption** for sensitive personal information  
- Ensures user authentication is secure and tamper-proof via Supabase Auth

### Liability

- Displays **clear disclaimers** about the accuracy and responsibility for user-reported data  
- Provides guidance on content usage and trustworthiness

### Social Impact

- Enforces **community guidelines** to minimize abuse, harassment, and misinformation  
- Encourages **positive community contributions** through feature design and reporting options  
- Includes **moderation tools** for flagging inappropriate content (planned feature)