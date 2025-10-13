-----
 **TripFriend (Group Project)**

## **Project Overview**

**TripFriend** is a web app that helps users plan trips. The app shows trip suggestions, destination details, photos, and important trip information such as activities and accommodation.

## **Team Members**

* **Suryachan** – Frontend and UI
* **Bishal** – Backend and Data
* **Faisal** – Testing and Documentation

## **What We Built**

We built **TripFriend**, an app that allows users to:

* Explore **trip suggestions** with photos and information.
* Create a personalized trip by selecting a **destination**, **dates**, and **budget**.
* View **cost estimates** for activities and stays.

## **What We Learned**

* **Next.js**: How to create pages and manage routing.
* **Teamwork**: Splitting tasks, working with components, and reviewing each other's code.
* **API Integration**: Fetching data from APIs (Google Maps, OpenAI, Convex) and displaying it in the app.

## **Challenges We Faced**

* Learning **Next.js** and **Convex** quickly.
* Fixing issues related to **data formatting** and **missing fields**.
* Coordinating changes without overwriting each other’s work.

## **What Went Well**

* We built a **working web app** that loads trip suggestions and shows data correctly.
* The team collaborated well, reviewing code and helping with debugging.

## **What We’d Do Next**

* Improve **error handling** for missing or incorrect data.
* Make the app **mobile-friendly**.
* Add more **automated tests** to catch bugs early.

---

## **How to Run the Project**

### **1. Install Dependencies**

First, install all the required dependencies by running:

```bash
npm install
```

### **2. Set Up Convex, Google Maps API, and OpenAI API**

To run the app, you'll need **API keys** for **Convex**, **Google Maps**, and **OpenAI**.

#### **Convex Setup**

1. Install Convex if it’s not already installed:

   ```bash
   npm install convex
   ```

2. Run the **Convex development server**:

   ```bash
   npx convex dev
   ```

3. Set up a **Convex project** by following the guide [here](https://www.convex.dev/docs/getting-started). Add the **Convex URL** to your `.env` file for local development.

#### **Google Maps API Setup**

1. Go to the [Google Cloud Console](https://console.cloud.google.com/).
2. Enable the **Google Maps API** for your project.
3. Get your **API key** from the Google Cloud Console and add it to your `.env` file as:

   ```
   GOOGLE_MAPS_API_KEY=your_google_maps_api_key
   ```

#### **OpenAI API Setup**

1. Visit [OpenAI](https://beta.openai.com/signup/) and create an account if you don't already have one.
2. Once logged in, get your **API key**.
3. Add the **OpenAI API key** to your `.env` file as:

   ```
   OPENAI_API_KEY=your_openai_api_key
   ```

### **3. Start the App**

After setting up all the required API keys, run the development server:

```bash
npm run dev
```

This will start the app, and you can view it at [http://localhost:3000](http://localhost:3000).

---

## **Project Structure**

* **src/**: Contains the main app code.

  * **src/components/**: Reusable components like buttons, forms, etc.
* **app/**: Contains the main pages and routing.
* **convex/**: Files related to the Convex backend.

---

## **Notes for Reviewers**

* The app uses **Convex** for the backend and **Google Maps API** and **OpenAI API** for additional services.
* You can find the **Convex** backend setup and all related code in the `convex/` folder.

---

### **Thank You for Reviewing!**

This project has taught us a lot about using **Next.js**, **Convex**, and various APIs like **Google Maps** and **OpenAI**. We hope to continue improving **TripFriend** with new features and better performance.

---
