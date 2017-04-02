# Running the dashboard

Running the dashboard we will offer a dashboard to the Council staff, councilmen and other authorities of the city in order that they view the evolution of the participation system in real time. 

The dashboard updates the information dynamically and in real time without user interaction. It reflects the changes that are produced through a small testing simulator that generate random events such as Proposals, Votes and Comments to the Kafka Stream.

## Time to run the application!

1. First, you will have to follow the tutorial where we explain [how to lunch Kafka](https://github.com/Arquisoft/dashboard_i3a/wiki/How-to-launch-kafka).
2. If you have the project imported in Eclipse, go to step 3. Otherwise, you will have to import as '_Existing maven project_' and then select '_pom.xml_' to add our project to the workspace.
3. Then, you can run the project in Eclipse as _Spring Boot App_ or _Java Application_.
4. Now, as once an user registered in the database is logged in the system, it will observe that several Proposals are being created. 
Some of them receive votes and comments from other citizens and all the stats are recorded automatically in the dashboard to show the council real time information.