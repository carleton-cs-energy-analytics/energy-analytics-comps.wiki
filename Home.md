Welcome to the energy-analytics-comps wiki!

## Pages

(If you add a page to it, add a link here!)

- [Data Importers](https://github.com/carleton-cs-energy-analytics/energy-analytics-comps/wiki/Data-Importers)

- [Database Structure](https://github.com/carleton-cs-energy-analytics/energy-analytics-comps/wiki/Database-Structure)

- [Useful Git Stuff](https://github.com/carleton-cs-energy-analytics/energy-analytics-comps/wiki/Useful-Git-Stuff)

- [Working With Remote Server](https://github.com/carleton-cs-energy-analytics/energy-analytics-comps/wiki/Working-with-Remote-Server)

## Project Structure

Our COMPS project, `carleton-cs-energy-analytics`, is currently split into two separate repositories:

```
carleton-cs-energy-analytics
  |
  +-- energy-analytics-comps
  +-- marthas-dashboard
```

- The `energy-analytics-comps` repo acquires energy data, imports it into the database, and serves it via an API at: http://energycomps.its.carleton.edu/api/index.php.

- The `marthas-dashboard` repo queries the API, and serves useful visualizations at: http://energycomps.its.carleton.edu/dashboard/