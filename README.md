
# How Hot is the Olympics

![LA28 Exposition Park model](https://www.archpaper.com/wp-content/uploads/2024/11/Exposition-Park-Image-3.jpg)

## About

The 2028 Summer Olympics are taking place in LA, a place famous for its high temperatures. Due to the strenuous nature of Olympics events, the heat is a major concern. Built areas already get hotter than green spaces due to a lack of shade from foliage as well as the reflective nature of building materials. In this project, we zoom in to specific Olympics stadiums and facilities to compare their surface temperature to LA's average.

## Repository Structure

```
urban-heat-olympics
│   README.md
|   urban_heat.ipynb
|   .gitignore
└── data  
    │   tl_2026_us_uac20
    └── la28-facilities.csv
```

## Data

We use three datasets in this analysis.

*Landsat Collection 2 Level-2 surface temperature* is temperature data that was collected by the landsat satellite. The landsat data is hosted at the [Microsoft Planetary Computer STAC catalog](https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2). We access this data through STAC catalog search between June and September 2026 using the collection ID `landsat-c2-l2`.

*Los Angeles urban area* is a shapefile from the [Census Bureau’s 2026 TIGER/Line shapefiles](https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html#form-dropdown-790442341). This way we can restrict our temperature calculations to only include temperatures from urban areas. This data is downloaded from the Census Bureau website.

*LA28 facilities* is a CSV file that includes the LA28 Olympics facilities, their location, and intended purpose. We can turn this into a geodataframe to plot points at the locations of the Olympics facilities. This data is accessed through the [EDS 220 data Google Drive](https://drive.google.com/drive/folders/1USqhiMLyN8GE05B8WJmHabviJGnmAsLP?usp=sharing).

## References

[EDS 220 Final Project](https://meds-eds-220.github.io/MEDS-eds-220-course/assignments/final-project.html#task-2-urban-heat-around-la28-olympic-facilities)

UCLA Luskin Center for Innovation, “UCLA teams up with USC and civic partners to cool the los angeles region.” UCLA Newsroom, Jul. 16, 2025. Available: https://newsroom.ucla.edu/releases/ucla-usc-civic-partners-shade-los-angeles

U.S. Geological Survey, “Landsat Collection 2 Level-2,” Microsoft Planetary Computer. 2026. doi: 10.5066/P9OGBGM6. Available: https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2. [Accessed: Nov. 24, 2026]

U.S. Census Bureau, “TIGER/Line Shapefiles: 2020 Census Urban Areas (2026).” U.S. Census Bureau, 2026. Available: https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html. [Accessed: Nov. 24, 2026]

LA28, “Venues,” LA28. 2026. Available: https://la28.org/en/games-plan/venues.html. [Accessed: Nov. 24, 2026]

Wikipedia contributors, “Venues of the 2028 Summer Olympics and Paralympics,” Wikipedia. 2026. Available: https://en.wikipedia.org/wiki/Venues_of_the_2028_Summer_Olympics_and_Paralympics. [Accessed: Nov. 24, 2026]