# MoodyApp

MoodyApp is a mobile marketplace application developed for the SoftUni React Native Regular Exam.

## Download Android APK

[Download MoodyApp v1.0.0 for Android](https://github.com/Dobriyan-Atanasov/moodyApp/releases/download/v1.0.0/Moody.apk)

The APK can be installed directly on an Android device without Expo Go or a development server.

## Technologies

- React Native, React and JavaScript
- Expo SDK 58
- React Navigation
- Gluestack UI and NativeWind
- Supabase Authentication, PostgreSQL and Storage
- Expo SecureStore and Expo ImagePicker
- Expo Application Services (EAS Build)

## Installation and Local Development

Prerequisites: Node.js, npm, a compatible Android device with Expo Go or an Android emulator, and a configured Supabase backend.

```bash
git clone https://github.com/Dobriyan-Atanasov/moodyApp.git
cd moodyApp
npm ci
```

Create a `.env.local` file in the project root:

```env
EXPO_PUBLIC_SUPABASE_URL=your_supabase_url
EXPO_PUBLIC_SUPABASE_PUBLISHABLE_KEY=your_supabase_publishable_key
```

The Supabase backend must contain the required database tables, authentication configuration, storage bucket and access policies.

Start the development server:

```bash
npm start
```

Scan the QR code using Expo Go or run the application on an Android emulator.

### Building the Android APK

```bash
npm install --global eas-cli
eas login
```

Configure the Supabase environment variables in the Expo Preview environment, then run:

```bash
eas build --platform android --profile preview
```

The preview profile generates a standalone Android APK.

---

# Functional Guide

## 1. Project Overview

**Application Name:** MoodyApp

**Application Category / Topic:** Marketplace / E-commerce

**Main Purpose:** MoodyApp allows users to discover, publish and manage product listings across different categories. Users can browse, search and filter products, save favorites and publish their own items with photographs captured using their device camera or selected from their gallery.

## 2. User Access & Permissions

### Guest (Not Authenticated)

- Browse products, search by title, filter by category and sort by date or price.
- View product details and photographs.
- Access Login and Register screens.
- View authentication prompts in Favorites, My Listings and Profile.

Creating, editing, deleting and saving favorite products require authentication.

### Authenticated User

- Access all main navigation tabs and profile information.
- Create, edit and delete their own listings.
- Upload, remove and reorder product photographs.
- Add and remove favorites.
- View and manage their published listings.
- Log out.

Users cannot edit or delete listings belonging to other users.

## 3. Authentication & Session Handling

### Authentication Flow

1. On startup, AuthContext checks for a previously stored session.
2. Supabase Authentication restores the session when valid authentication information is available.
3. Successful login updates the global authentication state.
4. New users register with personal information, nickname, email and password.
5. Logout clears the authentication session and returns the application to the guest state.

### Session Persistence

Expo SecureStore provides secure local storage for authentication information. Session restoration allows users to remain logged in after restarting the application.

## 4. Navigation Structure

### Root Navigation Logic

React Navigation combines a Native Stack Navigator and a Bottom Tab Navigator. AuthContext manages authentication state globally. Product Create and Product Edit routes are conditionally registered for authenticated users and removed upon logout. Public product browsing remains available to guests.

### Main Navigation

| Tab | Purpose |
|---|---|
| Home | Browse, search, filter and sort products. |
| Favorites | View and manage saved products. |
| My Listings | View and manage the current user's listings. |

### Nested Navigation

The Bottom Tab Navigator is nested within the root Native Stack Navigator. Additional stack screens include Product Details, Product Create, Product Edit, Login, Register and Profile. Secondary screens provide native back navigation and a consistent header design.

## 5. List → Details Flow

### List / Overview Screen

Home displays product listings retrieved from Supabase using FlatList. Users can search by title, filter by category, sort by newest or price, manage favorites and pull down to refresh. Favorites and My Listings provide additional product lists.

### Details Screen

Selecting a product navigates to Product Details with the product ID passed as a route parameter. The screen retrieves the corresponding product from Supabase and displays its title, price, category, description and swipeable photographs. Edit and Delete actions are available to the product owner.

## 6. Data Source & Backend

MoodyApp uses Supabase as its external backend, communicating through asynchronous API requests. Supabase provides authentication, PostgreSQL, photograph storage and Row Level Security.

| Table | Purpose |
|---|---|
| profiles | User profile information. |
| products | Product listings. |
| product_images | Photograph references and display order. |
| favorites | Relationships between users and saved products. |

Photographs are stored in Supabase Storage. Application data is retrieved dynamically rather than from hardcoded JSON files.

## 7. Data Operations (CRUD)

### Read (GET)

Retrieve product listings, individual product details, user-owned listings, favorites, photographs and user information. Relevant screens refresh when they regain focus. Pull-to-refresh is implemented on Home, Favorites, My Listings and Product Details.

### Create (POST)

Authenticated users create listings with a title, description, price, category and photographs. After validation, product information is saved in the database, photographs are uploaded to storage and image references and display order are recorded.

### Update (PATCH)

Product Edit loads existing information and allows owners to modify the title, description, price, category, photographs and photograph order. Relevant screens retrieve updated data after saving.

### Delete (DELETE)

Owners can delete their listings after confirming the action. The application removes the product from the database and attempts to remove associated storage photographs. Relevant lists refresh after navigation.

### Additional Data Operations

Authenticated users can add and remove favorites. Favorite relationships are stored persistently in the database.

## 8. Forms & Validation

### Forms Used

Controlled inputs and React state manage form values. Validation checks submitted values before backend requests, and errors are communicated through UI messages and alerts.

Non-text input controls include a custom category selector, native image picker, camera controls and drag-and-drop photograph ordering.

## 9. List of Forms and Validation Rules

| Form | Fields |
|---|---|
| Login | Email, password |
| Register | First name, last name, nickname, email, password, password confirmation |
| Product Create | Title, description, price, category, photographs |
| Product Edit | Title, description, price, category, photographs |
| Product Search | Search query |

### Validation Rules

| Field | Validation |
|---|---|
| First name | Required; cannot contain only whitespace. |
| Last name | Required; cannot contain only whitespace. |
| Email | Required; additionally validated by Supabase Authentication. |
| Nickname | Required; normalized to lowercase; 3–20 characters; letters, numbers and underscores only. |
| Password | Required; minimum 6 characters during registration. |
| Password confirmation | Must match the password. |
| Product title | Required; cannot contain only whitespace. |
| Product price | Required; valid finite number greater than or equal to zero. |
| Product category | Required; selected from available categories. |
| Product photographs | Maximum five photographs per listing. |

### UX & Keyboard Handling

KeyboardAvoidingView and configured ScrollView components improve form accessibility. Registration includes automatic scrolling to focused fields. Safe area handling and a configured status bar support mobile layouts.

## 10. Native Device Features

Product Create and Product Edit use Expo ImagePicker to access the device camera and photo gallery. Users can capture or select photographs, add up to five per listing, remove unwanted images and reorder them using drag-and-drop. The first photograph serves as the cover image.

Camera permissions are requested before camera access. Photographs are uploaded to Supabase Storage. Expo SecureStore provides secure device storage for authentication information.

## 11. Typical User Flow

1. Open MoodyApp and browse available products.
2. Search, filter or sort products.
3. Select a product to view its details and photographs.
4. Register or log in.
5. Save interesting products to Favorites.
6. Create a listing with product information and photographs.
7. View the published listing on Home and My Listings.
8. Edit or delete an owned listing.
9. Refresh product lists by pulling down.
10. Log out or close the application and return later with the session restored.

## 12. Error & Edge Case Handling

### Authentication Errors

Incorrect credentials, registration failures and invalid inputs produce appropriate error messages. Protected product management routes are unavailable to guests.

### Network or Data Errors

Asynchronous operations use error handling, loading indicators and error messages. Pull-to-refresh allows users to retrieve updated data.

### Empty or Missing Data States

The application handles empty search results, no favorites, no published listings, unavailable products, products without photographs and unauthenticated access to account-specific sections.

### Additional Edge Cases

- Confirmation before product deletion.
- Ownership checks for editing and deleting products.
- Prevention of repeated submissions during operations.
- Camera permission denial and cancelled image selection.
- Enforcement of the maximum photograph count.

---

## Testing

The standalone Android APK was built using Expo Application Services and manually tested on a Samsung Galaxy S25. Tested functionality includes authentication, browsing, creation, editing, deletion, favorites, photograph management, navigation and pull-to-refresh.

## Author

Dobriyan Atanasov

Developed for the SoftUni React Native Regular Exam.
