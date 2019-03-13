### Implemented Functionality
- [x] Develop secure log-in portal for mission operators and administrators, utilizing AWS Cognito
- [x] Administrative users can maintain all other system users. This entails viewing users, creating new users, deleting users, changing user permissions (i.e. modifying if user is an admin or not), and requesting that a user update their password on next login
- [x] Develop ground station server that watches for new data-dumps from the CubeSat and sends those data-dumps to the main application server for processing
- [x] Data-dumps are processed on the main application server. This means that the telemetry data is inputted into storage (an AWS RDS MySQL instance) and is filtered for anomalies, i.e. any reported telemetry values above or below the pre-set limit will be labelled accordingly
- [x] All anomalies are displayed to the users in a searchable, paginated, and sortable table
- [x] All users can subscribe to systems in which they are interested in receiving real-time anomaly alerts via SMS (utilizing Twilio SMS service)
- [x] All users have the ability to add new telecommands. Telecommands can be created and archived, but never permanently deleted in the case that a user wishes to view the telecommand details of past queue uplinks. Telecommand creation entails specifying the bandwidth usage of the actual telecommand during uplink, and the power consumption required to execute the telecommand on the CubeSat, as well as a priority option and command details
- [x] Users have the ability to add pre-set telecommands to a "batch". A batch is like a set of telecommands that is frequently used together. This allows ease of use for the mission operators to add related telecommands to the queue.
- [x] Users have the ability to view past and future telecommand queues. Each telecommand queue is associated with a pass of the CubeSat. Each future telecommand queue is mutable in the sense that a user can add/remove telecommands to/from the queue. Past telecommand queues cannot be altered
- [x] Along with viewing telecommands to be uplinked, users can view which telecommands will be executed on the CubeSat between the pass selected and the next pass
- [x] Users have the ability to view telemetry data in a dashboard style layout, organized by system. Graphical representations are shown with their respective upper and lower limits, which utilizes High Charts
- [x] When viewing telemetry data received from the CubeSat, the user also has the option to specify a time period in which they are interested in viewing data
- [x] The user functionality for viewing 360-degree images and videos (payload data) is available
- [x] During the setup of the mission operations portal prior to launch and during testing in the future, administrators have the ability to input all of the initial systems, components, and telemetries that we will be receiving housekeeping data from, along with their telemetry types and the upper and lower bounds of each telemetry, if they exist. These are modifiable in the future incase of any changes

### Future Functionality (TO-DO)
- [ ]


Link to CubeSat Interaction Diagram: https://drive.google.com/file/d/1LWpN9IF0Nl5tfu6YKTqzyEgaTpC9s_A8/view?usp=sharing
