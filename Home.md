## Requirements

- [x] Vehicle registration
- [x] Vehicle location update
- [x] Vehicle de-registration
- [x] Ignore location updates outside city boundaries
- [x] Archive valid vehicle locations
- [x] Implemented the API in Ruby on Rails 5.1 API
- [x] Solution is able to handle the simulation tool's load

## Optionals
- [x] Project is containerized
- [ ] Solution is able to handle 1000+ vehicles
- [ ] Cloud hosting

## Design decisions

- Use MongoDB with Mongoid: considering it is a real-time application and the lack of complexity between associations, I've decided to use MongoDB for speed.

- Lack of cloud hosting: I could not figure out a clean solution to trigger the simulation remotely on top of the front-end, and I did not believe that it would be acceptable to have the application read the data provided by the simulator sequentially (as a simulation of the simulator itself), hence, I've decided not to upload it to Heroku.

- I've initially designed the API to be fully RESTful and versioned, but I did not find a clean solution to adapt the data coming from the simulator to the JSON API standards, nor did I manage to correctly integrate Mongoid with Active Model Serializers.

- I've used DatabaseCleaner gem to truncate the database after tests instead of RSpec's transaction fixtures, for its lack of support for non-ActiveRecord databases.

- The front-end framework of choice was ReactJS, because of its react-google-maps library which provided me an easier implementation of the map view with markers and clusters.

- The front-end part of the application was built entirely without tests for my lack of experience with JS testing.

- Use HTTP polling instead of Sockets (ActionCable) for fetching records to the view: with Sockets, my machine was not able to handle the load on the front-end and crashed. Perhaps with a better resource management of Docker on Hyper-V I could have made it work, the early location update speed results proved quite satisfactory, but I could not risk to publish the application in that state.

- In order to validate whether the vehicles' location were within the assumed city boundaries range (3.5km), I've used the following [resource](https://www.movable-type.co.uk/scripts/latlong.html), and I've measured that range should be roughly within latitude 52.535N and longitude 13.453W: according to this resource, this should be within 3.427km of the office, which I've considered to be enough.

- I've added a script on the simulator project folder to have it wait for the API server to be up, since the data is sent in sequence and it loads much faster than the application itself.

## Extras

- If I had more time, I would have liked to customize the maps default markers to a different icon, and have them hold the timestamp of when that location was transmitted.

- I would also have liked to profile the application and give a more detailed report over the resource consumption and response time.

- About the 1000+ vehicle load optional, I cannot say for sure wether or not the application would be able to handle it considering that my attempts with Sockets led my machine to crash, but I did notice slow downs when the number of vehicles on the map rose beyond 900, so I assume that the result would be less than optimal.