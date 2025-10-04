Project Brief for Cursor (Farm Navigators Game)

Project Name: Farm Navigators – NASA Space Apps 2025 Hackathon
Goal: Build an educational web game that uses NASA open datasets (such as SMAP, GPM, and MODIS NDVI) to simulate sustainable farming decisions like irrigation and fertilization. The application should be engaging, data-driven, and accessible to users without a scientific background.

Game Concept:

Players act as farmers managing a single crop field through one growing season (10 turns, representing 10 weeks).
Each week, players receive real or simulated NASA data:

  1. Soil moisture (SMAP or Crop-CASMA)
  2. Rainfall (GPM IMERG)
  3. Vegetation health (MODIS NDVI)

They make decisions such as:

  1. Irrigate (Light, Moderate, or Heavy)
  2. Fertilize (Light or Standard)
  3. Skip or Monitor

The game updates the field’s health and available resources based on the player’s decisions and the data.
At the end of the season, the player sees:

  1. A yield score based on NDVI improvement
  2. Water efficiency and sustainability metrics
  3. Profit and resource summaries
  4. Tips explaining how data-driven farming improved or hurt their results

Technical Overview, Layer, Purpose, Tools
Frontend	Game UI and logic	React + TypeScript + Vite
Styling	UI framework	Tailwind CSS
Map and Data	NASA imagery and overlays	Leaflet
Charts	Visualization of NDVI, rainfall, and metrics	Recharts
State Management	Game logic and player actions	Zustand
Storage	Save and load progress (guest mode)	localStorage
Authentication (optional)	Cloud saves or leaderboard	Supabase or Firebase
Hosting	Public demo deployment	GitHub Pages or Vercel

Core Game Flow

1. Landing Page: Player selects “Play Now (Guest)” or signs in.
2. Setup Screen: Choose a region (Area of Interest) and a crop type.
3. Season Dashboard (Main Game Loop):
   a. Displays map with NASA data overlays (Soil Moisture, NDVI, Rainfall)
   b. Weekly environmental data and player actions
   c. HUD showing Water, Coins, NDVI trend, and Sustainability
   d. Tooltips that explain the meaning of each dataset
8. End-of-Season Report:
    a. Graphs showing NDVI vs time, rainfall, and irrigation
    b. Final scores and performance feedback
    c. Educational messages about how to interpret NASA data
9. Profile (optional):
    a. Shows progress history, achievements, and replay options

What Cursor Should Focus On
Cursor’s main tasks are to help the team:
1. Implement the front-end architecture using React and TypeScript.
2. Write the weekly simulation logic that controls crop growth and resource updates.
3. Integrate Leaflet maps and overlay real or sample NASA data.
4. Create charts to visualize NDVI, rainfall, and performance trends.
5. Manage global state with Zustand and store data in localStorage.
6. Build a clean, responsive, and intuitive UI using Tailwind CSS.
7. Add educational tooltips that explain each data layer.
8. Ensure that the app is easy to run and visually appealing for demo judges.

Minimum Viable Product (MVP)
Cursor should ensure these features are completed first:
1. Landing page with a “Play Now (Guest)” option
2. Basic game loop (10 turns) with irrigation and fertilization logic
3. Map panel displaying static or real NASA data layers
4. Data dashboard showing soil moisture, rainfall, and NDVI indicators
5. End-of-season score summary
6. Local save and auto-continue
7. Responsive, clean UI design

Stretch goals:
1. Basic authentication
2. Leaderboard or shared results

Dataset References
SMAP: Surface soil moisture (~5 cm depth)
GPM IMERG: Rainfall (daily or weekly)
MODIS NDVI: Vegetation health and canopy greenness
Crop-CASMA: Combined soil moisture and vegetation index portal
Worldview / AppEEARS: Visualization and data extraction tools


Coding Style and Guidelines
1. Use TypeScript consistently.
2. Prefer functional React components and hooks.
3. Keep components small, reusable, and well-documented.
4. Write clear comments for all NASA data processing logic.
5. Focus on simplicity and educational clarity rather than realism.
6. Prioritize performance and readability over feature complexity.

