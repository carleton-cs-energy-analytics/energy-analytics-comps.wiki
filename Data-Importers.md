One of the things that we've been working on this last several weeks is getting data importers ready for live data.  We've only gotten so far as getting in historical data as of rn.  

# Still TODO
* Look at TODO tags in the code, most of them haven't been done, some of them might not need to be any more though
* Talk to Martha, get ALC data, ask about point descriptions JSON not matching csvs
* Get Lucid data into db
* Update point description logic so that we have more information on what each point is, so far on this one we have the branch get_more_points_in which this work has started on
* Finish adding all historical data --> but do this after point description stuff is updated because then we wont have to do it twice and before doing it reset the database jic --> RUN V1 AND V2!!
* Get live data coming at us
* Scripts to add this data into our database
* Documentation on some of the things
* Tests
* Make an unknown room NULL instead of ___Dummy_Room

# What we've done
* UPDATE when we've done point descriptions stuff
* Siemens importers are up and running, for individual file information see the README
* Lucid importers are up and running, ask Jon to add these to README
* Database has a lot of real values
* We made a database!

# Database Structure
We have multiple tables: buildings, rooms, point types, point sources, points, and point values.

* **Building**
  * ID
  * Name
* **Rooms**
  * ID
  * Name
  * BuildingID
* **PointTypes**
  * ID
  * Name
  * Units
  * Return Type
  * Factor
* **PointSources**
  * ID
  * Name
* **Points**
  * ID
  * Name
  * RoomID
  * PointSourceID
  * PointTypeID
  * Description
* **PointValues**
  * PointTimestamp
  * PointID
  * PointValue

Everything that is of form ___ID is a reference to another table.
* A pointvalue has a point.
* A point has a room, pointsource, and pointtype.
* A room has a building.
