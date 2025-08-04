# Interactive Data Dashboard

This is a data visualization dashboard built with Next.js, TypeScript, and React Leaflet. The application allows users to draw polygons on a map, select a time range, and a data source to see a color-coded visualization of the data.

### Features

- **Interactive Map:** Displays a global map where users can draw polygons.
- **Polygon Drawing:** Tools to draw polygons with a minimum of 3 and a maximum of 12 points.
- **Dynamic Data Visualization:** Polygons are color-coded based on user-defined rules and fetched data.
- **Timeline Slider:** A dual-ended slider to select a custom date and time range.
- **Multiple Data Sources:** Supports different data fields from the Open-Meteo API (e.g., temperature, precipitation).
- **User-Defined Rules:** The sidebar allows users to set their own threshold-based coloring rules.
- **Data Persistence:** Polygons and rules are saved locally and persist across page reloads.
- **API Caching:** Fetched data is cached in the browser to optimize performance and reduce API calls.

### Tech Stack

- **Framework:** Next.js
- **Language:** TypeScript
- **State Management:** Zustand
- **Mapping:** React Leaflet
- **Styling:** Tailwind CSS
- **API:** Open-Meteo Archive API

### Setup and Run Instructions

To run this project locally, follow these steps:

1.  Clone the repository:
    ```bash
    git clone <your-repo-url>
    ```
2.  Navigate to the project directory:
    ```bash
    cd my-dashboard-app
    ```
3.  Install dependencies:
    ```bash
    npm install
    ```
4.  Run the development server:
    ```bash
    npm run dev
    ```

### Live Demo

[Link to Deployed Application](<your-deployed-url>)