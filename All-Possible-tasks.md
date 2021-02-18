# BACKEND 
.NET 5 Backend with EF Core. Uses Services and Controllers  

## Current State
StarWarsService and Controller with GetAllJedi request  

## Tasks  

Task 1: Expand controller to support all CRUD operations  
Task 2: Add Lightsaber controller  
Task 3: Allow creating Jedi without Lightsaber. During GetAll, assign him a randomly generated lightsaber  
Task 4: Implement AutoMapper and expose DTO based on Models to the Frontend  
Task 5: Implement SeriLog Elastic Pool  
Task 6: Implement Jedi Fights - Two Jedi, define parameters for victory  
  
  
# FRONTEND
Angular with Angular Material  

## Current State
Shows all Jedi from the backend  

## Tasks  

Task 1: Fetch Starshipss from https://swapi.dev/api/starships/ and display them on another page  
Task 2: Create Angular Material Base Theme - Navigation between "Welcome" and "Jedi" pages, Header with the site name, Footer with the current date and time  
Task 3: Create a random Jedi every 5s on the frontend  
Task 4: Allow Jedi Fights - Drag & Drop Attacker on Defender, implement some fight logic. The loser is removed from the Jedi list  
Task 5: Implement Create/Update modal and delete  
Task 6: Create PWA with cached Jedi list  
Task 6: Create a component that will color the background based on Jedis Lightsaber  
  
  
# Database  
EfCore InMemory Database  

## Current State  
Contains Jedi, which inherits Person, and Lightsaber. Some data is seeded 
## Tasks  

Task 1: Find what is common with Sith, Jedi, and Person, and what is not, then normalize the database  
Task 2: Replace InMemory database with SQL database  
Task 3: Save "Person" class data to one table, and "Jedi" to another table  
Task 4: Expand Jedi and Lightsaber to have n:n connections  
Task 5: Add Index on Jedi based on his weapon type  
 