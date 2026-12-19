# SmartCart — Indoor Supermarket Navigation App

SmartCart is an Android application that helps shoppers navigate large supermarkets efficiently by computing the shortest walking path across built-in store layouts and checking product availability before they enter the aisle.

## Key Features
* **Shortest-Path Routing:** Uses **Dijkstra’s algorithm** to calculate the most efficient route between your selected shopping list items.
* **Multiple Built-in Store Layouts:** Supports three distinct store formats out of the box:
  * Compact City Market
  * Superstore
  * Hypermarket
* **Cross-Store Product Availability:** Checks whether items on your shopping list are in stock across different stores.
* **Visual Route Stops:** Displays clear, step-by-step map stops mapped directly to store sections (such as fruits, vegetables, and pantry aisles).

## Tech Stack
* **Languages:** Java, Kotlin, XML
* **IDE:** Android Studio
* **Algorithms & Data Structures:** Graph representation and Dijkstra’s shortest-path algorithm

## How It Works
1. **Build a shopping list:** Add the items you need to buy.
2. **Select a store layout:** Choose between the Compact City Market, Superstore, or Hypermarket.
3. **Pathfinding engine:** SmartCart maps each item to its store location, models the aisles as a weighted graph, and runs Dijkstra’s algorithm to find the shortest route.
4. **Navigate:** Follow the visual route stops to collect everything with minimal backtracking.

## Try It Out (APK Download)
You can test SmartCart directly on an Android device without installing Android Studio:
1. Go to the **Releases** section on the right side of this repository.
2. Download the latest `v1.0` `.apk` file.
3. Open the file on your Android phone (you may need to allow installs from your browser/files app) and launch **SmartCart**.

## Running from Source
1. Clone this repository:
   ```bash
   git clone [https://github.com/lawrennavin/SmartCart.git](https://github.com/lawrennavin/SmartCart.git)

