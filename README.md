# Flight safety analysis

The Project involves analysing data to determine which aircraft type is the safest and durable which withstands damages after incidents to be able to make a business decision on which aircraft to acquire for our new business.

# Data analysis and Visualization
- VS Code as the code editor.
- Python for data analysis. 
- Tableau for data visualization.

# Project overview
 flight.csv dataset was used to analyse the safest and low risk types of aircraft.

# Data structure of the dataset
| Column | Description |
| :--- | :--- |
| `acc.date` | Date of the accident |
| `type` | Aircraft type  |
| `operator` | The airline or organization using type of the aircraft |
| `fat` | Fatality count (formatted as 'Total' or 'Crew+Passenger') |
| `dmg` | Damage severity (Non, Min, Sub, W/O) |

## Methodology 
The data analysis and graphical representation of the data  was done using python libraries.
The Jupiter notebook is labelled as Phase_1_Project.ipynb.
Data visualization was done using Tableau desktop and is labelled as Phase_1_Tableau_Dashboard.twb.
Calculations were done to get incident counts, unique incident count and Survival rate percentage in the Tableau calculation field.
The link is https://public.tableau.com/app/profile/stephen.mwaura1905/viz/Phase_1_Tableau_Dashboard/Phase1Dashboard

## Results.
The graph on the link show the type of aircraft with the non and min damage ![alt text](image.png) , another as the most safest type of aircraft with the zero fatalities after incidents ![alt text](image-1.png) and the type of aircraft with least number of accidents ![alt text](image-2.png)

## Discussion 
From the data analysis from the flight.csv,
- Boeing 737- 8AS(WL) had 18 incidents with 16 non and 2 minimal damages.This shows they are safe, can withstand incidents and are durable.
- Boeing 737 8AS(WL) and Airbus A320-232 had 24 incidents with zero deaths. This shows they are safe.
- Cessna 208B Grand Caravan had 47 incident records with zero deaths.
Boeing 737 and Airbus A320 had also the highest percentage of survival rates after accidents. Proving to be the safest type of aircraft.

## Business Recommendations.
1. From the analysis of the dataset, I can start the flight business with Boeing 737 8AS(WL).It is the most safest with the lowest number of fatalities, very few incidents.This will be trusted by passengers and increase revenue for the business. This also lowers insurance liability as it has few incidents.
2. From the damage incidents, I will chose the type of aircraft with non or minimal damage after incidents. I will choose Boeing 737-8AS(WL) because it has the least damage. This will reduce repair costs, flight loss, downtime and trust from insurance providers. This will increase business earnings reducing loss.
3. Cessna 208 Grand Caravan has the highest incidents with zero deaths. It is a light aircraft and can travel to remote regions. Hence I can acquire it for remote travels because it safe and has also least damages after incidents.