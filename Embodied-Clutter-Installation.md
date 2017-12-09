### Props
* four colors of paper (we are using small postit notes)
  * these represent entries on the source chain
* white paper or card
  * to represent the public entries that are sent to the DHT
* a pen
  * for each attendee to write with
* a table at the "front" of the group
* a person who acts as the DHT node
* some kind of board to show everyone each other's handles
  * large white board, or a projector

### Preparation
* stick one each of three colours of postits to represent the App Entry, the Agent ID Entry, and a clutter Handle Entry, one of top of the other.
  * write "App" on the first piece
  * make one of these for each participant. The colors should be always be used for the same things, and the postits always stuck together in the same order.
* make a collection of 4 postits that are to represent "follow" and "message"
  * three for follow
  * one for message

### Process
* Ask people to navigate to https://github.com/metacurrency/holochain/releases
  * download the holochain release for your OS
  * unzip the files
* Whilst people are doing that
  * go around and hand out the decks of postits, and pens
  * ask people to write Clutter on the App piece of paper
  * get people to run hcdev
    * write down the default agent identity on the second piece of paper
  * now run ../hcdev web 8080
    * connect to http://localhost:8080/
  * put your handle into the clutter app
    * write the handle down on the third piece of paper
    * also write the handle down on a piece of white card
    * get up and deliver the card to the "DHT" person at the table at the "front" of the event
    * the DHT person takes the card, adds the name to the public board so that everyone in the room can read it, and places the card into its position into what will eventually become a circle of cards on the table
    * people go and sit down
  * now add some handles from the board (or all of them)
    * for each handle, add a new postit to your chain
  * now type a message, write the message on a postit, and write the message on a white card
    * take the card up to the centre of the room
    * tear three pieces off from your handle card, that was placed there before, and put a piece each on a random other persons's handle card
    * tear three pieces off from your message card, and add place them on three random other handles cards. 
    * there is no relation between where the first pieces are put and the second pieces are put
