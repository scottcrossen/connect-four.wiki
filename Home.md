All http requests will receive a response-body of the following form:

<code>

{

    board: [

             [0,1,0],

             [0],

             [1,0],

             [1],

             [1,1,1,0,0,0],

             [0,0,0,1,1,1],

             []

           ],

    turn: 0,

    player0: "Player name",

    player1: "Player name",

    session: "abcdefg"

}

</code>

Http post requests can specify individual fields such as turn, player, session, board. They MUST specify session in the request body. They can also add to a specific column via short-hand notation:

<code>

{

    session: "abcdefg",

    move: {

            player: 0, /* This will be auto-incremented by the api */

            column: 7

          }

}

</code>