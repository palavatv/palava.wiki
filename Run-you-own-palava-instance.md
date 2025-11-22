# What you need to run your own palava instance.

* The docker image is currently under development
* Set it up yourself
  * [signaltower](https://github.com/farao/signaltower) for connecting
    several clients
  * [palava-portal](https://github.com/palavatv/palava-portal) as web
    front-end and example on how to use the client API.

## Signal Tower
It is written in [Elixir](http://elixir-lang.org/), please refer to their
[installation page](http://elixir-lang.org/install.html).

Then follow these steps:
> git clone https://github.com/farao/signaltower
> cd signaltower
> mix deps.get
> mix deps.compile
> mix deps.test
> ./start.sh OR ./start_daemon.sh

## Palava Portal & Client

The Palava portal is the web front-end including the 
[palava-client](https://github.com/palavatv/palava-client),
as a client which sets up the connection to the SignalTower.

Check out the sources and use bundle to install its dependencies.
> git clone --recursive https://github.com:palavatv/palava-portal.git
> cd palava-portal
> bundle install

To test it locally execute
> PALAVA_RTC_ADDRESS="ws://localhost:4233/" bundle exec middleman server
and enter the shown URL into your browser. 


To play around with it go to your browser and open the web-console, e.g.
open Firefox and press F12. Then enter
> ws = new WebSocket("ws://localhost:4233")
> ws.onmessage = function(msg) { console.log(msg); }
> ws.send(JSON.stringify({event: "join_room", room_id: "testroom"}))

To mimic a second client just do the same with a second web socket.

