Welcome to the mohan-_chess.com wiki!
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1.0">
<title>Mohan Chess</title>

<style>
*{
    box-sizing:border-box;
    margin:0;
    padding:0;
}

body{
    background:#111;
    color:white;
    font-family:Arial,Helvetica,sans-serif;
    min-height:100vh;
}

/* ================= LOGIN ================= */

#loginScreen{
    position:fixed;
    inset:0;
    background:
        radial-gradient(circle at top,#263238,#111 60%);
    display:flex;
    justify-content:center;
    align-items:center;
    z-index:9999;
    overflow:hidden;
}

.loginGlow{
    position:absolute;
    width:350px;
    height:350px;
    border-radius:50%;
    background:#81b64c;
    filter:blur(120px);
    opacity:.18;
    animation:glow 4s infinite alternate;
}

@keyframes glow{
    from{
        transform:scale(.8);
    }
    to{
        transform:scale(1.4);
    }
}

.loginBox{
    width:min(390px,90%);
    padding:35px;
    background:rgba(25,25,25,.94);
    border:1px solid #444;
    border-radius:20px;
    box-shadow:0 25px 80px #000;
    text-align:center;
    animation:loginIn .8s ease;
    position:relative;
    z-index:2;
}

@keyframes loginIn{
    from{
        opacity:0;
        transform:translateY(50px) scale(.9);
    }
    to{
        opacity:1;
        transform:translateY(0) scale(1);
    }
}

.loginLogo{
    font-size:48px;
    margin-bottom:8px;
    animation:float 2s infinite ease-in-out;
}

@keyframes float{
    0%,100%{transform:translateY(0)}
    50%{transform:translateY(-8px)}
}

.loginTitle{
    font-size:30px;
    font-weight:bold;
}

.loginTitle span{
    color:#81b64c;
}

.loginSub{
    color:#aaa;
    margin:8px 0 25px;
}

.loginBox input{
    width:100%;
    padding:14px;
    margin:7px 0;
    border-radius:9px;
    border:1px solid #444;
    background:#111;
    color:white;
    outline:none;
    font-size:15px;
}

.loginBox input:focus{
    border-color:#81b64c;
    box-shadow:0 0 12px rgba(129,182,76,.25);
}

.loginBtn{
    width:100%;
    margin-top:12px;
    padding:14px;
    border:0;
    border-radius:9px;
    background:#81b64c;
    color:#111;
    font-size:16px;
    font-weight:bold;
    cursor:pointer;
    transition:.2s;
}

.loginBtn:hover{
    transform:translateY(-2px);
    box-shadow:0 8px 25px rgba(129,182,76,.25);
}

.loginError{
    color:#ff6666;
    min-height:22px;
    margin-top:10px;
    font-size:13px;
}

/* ================= MAIN ================= */

#app{
    display:none;
}

.top{
    height:62px;
    background:#181818;
    display:flex;
    align-items:center;
    justify-content:space-between;
    padding:0 18px;
    border-bottom:1px solid #292929;
}

.logo{
    font-size:23px;
    font-weight:bold;
}

.logo span{
    color:#81b64c;
}

.topRight{
    display:flex;
    gap:10px;
    align-items:center;
}

.top button{
    border:0;
    background:#252525;
    color:white;
    border-radius:8px;
    padding:9px 13px;
    cursor:pointer;
}

.container{
    width:min(1250px,100%);
    margin:auto;
    padding:15px;
    display:grid;
    grid-template-columns:minmax(320px,760px) 350px;
    gap:18px;
}

/* ================= PLAYERS ================= */

.player{
    height:58px;
    background:#1d1d1d;
    padding:8px 12px;
    border-radius:9px;
    margin:5px 0;
    display:flex;
    align-items:center;
    justify-content:space-between;
}

.clock{
    background:#303030;
    padding:7px 13px;
    min-width:100px;
    text-align:center;
    border-radius:7px;
    font-size:25px;
    font-weight:bold;
}

.clock.active{
    box-shadow:0 0 0 2px #81b64c;
}

/* ================= CHESS BOARD ================= */

.boardWrap{
    width:100%;
    display:flex;
    justify-content:center;
}

.board{
    /*
       IMPORTANT:
       width and height are exactly the same.
       This keeps every square perfectly square.
    */
    width:min(760px,92vw);
    height:min(760px,92vw);

    display:grid;
    grid-template-columns:repeat(8,1fr);
    grid-template-rows:repeat(8,1fr);

    border:4px solid #090909;
    position:relative;
    overflow:hidden;
}

/* EVERY SQUARE HAS EXACTLY 1/8 OF BOARD */

.square{
    width:100%;
    height:100%;
    min-width:0;
    min-height:0;

    display:flex;
    align-items:center;
    justify-content:center;

    position:relative;
    cursor:pointer;

    overflow:hidden;
}

.light{
    background:#eeeeee;
}

.dark{
    background:#85827e;
}

/*
   Piece size is based on the square,
   not on the whole board.
   So moving a piece NEVER changes square size.
*/

.piece{
    width:76%;
    height:76%;

    display:flex;
    align-items:center;
    justify-content:center;

    font-family:"Segoe UI Symbol",
                 "DejaVu Sans",
                 serif;

    font-size:clamp(28px,6.5vw,68px);
    line-height:1;

    pointer-events:none;
    user-select:none;

    position:relative;
    z-index:2;
}

.white{
    color:#fff;
    text-shadow:
        1px 1px 0 #777,
        2px 3px 3px #333;
}

.black{
    color:#111;
    text-shadow:
        1px 1px 0 #000,
        2px 3px 3px #555;
}

.square:hover .piece{
    transform:scale(1.04);
}

.selected{
    box-shadow:
        inset 0 0 0 5px #f5d04c;
}

.last{
    box-shadow:
        inset 0 0 0 5px rgba(240,210,60,.45);
}

.legal::after{
    content:"";
    width:18%;
    height:18%;
    background:rgba(20,20,20,.45);
    border-radius:50%;
    position:absolute;
    z-index:3;
}

.capture::after{
    content:"";
    position:absolute;
    inset:6%;
    border:4px solid rgba(180,50,50,.65);
    border-radius:50%;
    z-index:3;
}

/* ================= CHECKMATE OVERLAY ================= */

#gameOverlay{
    position:absolute;
    inset:0;
    display:none;
    align-items:center;
    justify-content:center;
    z-index:20;
    background:rgba(0,0,0,.42);
    pointer-events:none;
}

#gameOverlay.show{
    display:flex;
    animation:overlayIn .35s ease;
}

@keyframes overlayIn{
    from{
        opacity:0;
    }
    to{
        opacity:1;
    }
}

.resultBox{
    background:rgba(15,15,15,.94);
    border:2px solid #81b64c;
    border-radius:14px;
    padding:25px 40px;
    text-align:center;
    box-shadow:0 15px 50px #000;
    animation:resultPop .45s ease;
}

@keyframes resultPop{
    from{
        transform:scale(.5);
    }
    to{
        transform:scale(1);
    }
}

.resultIcon{
    font-size:45px;
}

.resultTitle{
    font-size:30px;
    font-weight:bold;
    color:#81b64c;
}

.resultSub{
    color:#ddd;
    margin-top:6px;
}

/* ================= MESSAGE ================= */

.message{
    text-align:center;
    min-height:40px;
    padding:10px;
    font-weight:bold;
}

/* ================= CONTROLS ================= */

.controls{
    display:grid;
    grid-template-columns:repeat(3,1fr);
    gap:7px;
}

.controls button,
.mode button,
.online button{
    border:0;
    border-radius:8px;
    padding:12px;
    background:#292929;
    color:white;
    font-weight:bold;
    cursor:pointer;
}

.controls button:hover,
.mode button:hover,
.online button:hover{
    background:#3b3b3b;
}

.green{
    background:#81b64c!important;
    color:#111!important;
}

/* ================= SIDE PANEL ================= */

.side{
    background:#1c1c1c;
    border-radius:12px;
    overflow:hidden;
}

.tabs{
    display:flex;
    background:#171717;
}

.tabs button{
    flex:1;
    border:0;
    background:none;
    color:#999;
    padding:14px 5px;
    cursor:pointer;
    font-weight:bold;
}

.tabs button.active{
    color:white;
    border-bottom:3px solid #81b64c;
}

.tab{
    display:none;
    padding:14px;
}

.tab.active{
    display:block;
}

.mode{
    display:grid;
    grid-template-columns:1fr 1fr;
    gap:8px;
    margin:12px 0;
}

.mode button.active{
    background:#81b64c;
    color:#111;
}

.online{
    background:#222;
    padding:12px;
    border-radius:8px;
}

.online input{
    width:100%;
    background:#111;
    border:1px solid #444;
    color:white;
    padding:10px;
    border-radius:6px;
    margin:7px 0;
}

.room{
    font-size:22px;
    font-weight:bold;
    text-align:center;
    padding:8px;
    background:#111;
    border-radius:7px;
    margin:8px 0;
    letter-spacing:2px;
}

.status{
    text-align:center;
    padding:9px;
    color:#aaa;
    font-size:13px;
}

.eval{
    display:flex;
    align-items:center;
    gap:8px;
    margin:12px 0;
}

.evalbar{
    height:12px;
    flex:1;
    background:#333;
    border-radius:10px;
    overflow:hidden;
}

.evalbar i{
    display:block;
    width:50%;
    height:100%;
    background:#81b64c;
}

.moves{
    height:270px;
    overflow:auto;
    background:#151515;
    border-radius:8px;
}

.move{
    display:grid;
    grid-template-columns:40px 1fr 1fr;
    padding:8px;
}

.move:nth-child(odd){
    background:#202020;
}

.analysisItem{
    padding:10px;
    border-bottom:1px solid #333;
}

.badge{
    display:inline-block;
    padding:4px 7px;
    border-radius:5px;
    background:#333;
    font-size:11px;
    font-weight:bold;
}

.brilliant{
    background:#19a974;
}

.great{
    background:#4385e5;
}

.good{
    background:#81b64c;
    color:#111;
}

.mistake{
    background:#e5a11a;
    color:#111;
}

.blunder{
    background:#d94b4b;
}

/* ================= ACCOUNT ================= */

.account{
    display:grid;
    grid-template-columns:60px 1fr;
    gap:12px;
    align-items:center;
}

.avatar{
    width:60px;
    height:60px;
    border-radius:50%;
    background:linear-gradient(135deg,#81b64c,#222);
    display:flex;
    justify-content:center;
    align-items:center;
    font-size:30px;
}

.stats{
    display:grid;
    grid-template-columns:repeat(2,1fr);
    gap:7px;
    margin-top:14px;
}

.stat{
    background:#222;
    padding:11px;
    text-align:center;
    border-radius:7px;
}

.stat b{
    display:block;
    font-size:20px;
}

.small{
    color:#aaa;
    font-size:12px;
}

.account input{
    width:70%;
    background:#111;
    border:1px solid #444;
    color:white;
    padding:10px;
    border-radius:7px;
}

.save{
    background:#81b64c;
    border:0;
    padding:10px;
    border-radius:7px;
    font-weight:bold;
}

/* ================= MOBILE ================= */

@media(max-width:900px){

    .container{
        grid-template-columns:1fr;
    }

    .side{
        width:100%;
    }
}

@media(max-width:500px){

    .container{
        padding:5px;
    }

    .board{
        width:96vw;
        height:96vw;
    }

    .piece{
        font-size:11vw;
    }

    .clock{
        font-size:20px;
        min-width:85px;
    }

    .controls{
        grid-template-columns:repeat(2,1fr);
    }

    .resultBox{
        padding:18px 25px;
    }

    .resultTitle{
        font-size:24px;
    }
}
</style>
</head>

<body>

<!-- ================= LOGIN ================= -->

<div id="loginScreen">

    <div class="loginGlow"></div>

    <div class="loginBox">

        <div class="loginLogo">♟</div>

        <div class="loginTitle">
            <span>MOHAN</span> CHESS
        </div>

        <div class="loginSub">
            Welcome back, Mohan
        </div>

        <input
            id="loginUsername"
            type="text"
            placeholder="Username"
            autocomplete="off">

        <input
            id="loginPassword"
            type="password"
            placeholder="Password">

        <button
            class="loginBtn"
            onclick="login()">
            LOGIN
        </button>

        <div id="loginError" class="loginError"></div>

    </div>
</div>

<!-- ================= APP ================= -->

<div id="app">

<header class="top">

    <div class="logo">
        ♟ <span>MOHAN</span> CHESS
    </div>

    <div class="topRight">

        <span id="topUser">
            Mohan
        </span>

        <button onclick="showTab('account')">
            👤
        </button>

        <button onclick="logout()">
            ↪
        </button>

    </div>

</header>

<div class="container">

<main>

<div class="player">

    <b id="blackName">
        ♟ Black
    </b>

    <div id="blackClock"
         class="clock">
        10:00
    </div>

</div>

<div class="boardWrap">

<div id="board"
     class="board">

    <div id="gameOverlay">

        <div class="resultBox">

            <div class="resultIcon">
                ♛
            </div>

            <div id="resultTitle"
                 class="resultTitle">
                CHECKMATE
            </div>

            <div id="resultSub"
                 class="resultSub">
                Game Over
            </div>

        </div>

    </div>

</div>

</div>

<div class="player">

    <b id="whiteName">
        ♙ Mohan
    </b>

    <div id="whiteClock"
         class="clock active">
        10:00
    </div>

</div>

<div id="message"
     class="message">
    White to move
</div>

<div class="controls">

    <button
        class="green"
        onclick="newGame()">
        ＋ New Game
    </button>

    <button onclick="flipBoard()">
        ↔ Flip
    </button>

    <button onclick="undoMove()">
        ↩ Undo
    </button>

    <button onclick="showTab('game')">
        ♟ Game
    </button>

    <button onclick="showTab('analysis')">
        📊 Analysis
    </button>

    <button onclick="showTab('account')">
        👤 Account
    </button>

</div>

</main>

<!-- ================= SIDE ================= -->

<aside class="side">

<div class="tabs">

    <button
        id="gameBtn"
        class="active"
        onclick="showTab('game')">
        Game
    </button>

    <button
        id="analysisBtn"
        onclick="showTab('analysis')">
        Analysis
    </button>

    <button
        id="accountBtn"
        onclick="showTab('account')">
        Account
    </button>

</div>

<!-- GAME -->

<section id="game"
         class="tab active">

<div class="small">
    GAME MODE
</div>

<div class="mode">

    <button
        id="offlineBtn"
        class="active"
        onclick="setMode('offline')">
        OFFLINE
    </button>

    <button
        id="onlineBtn"
        onclick="setMode('online')">
        ONLINE
    </button>

</div>

<div class="online">

    <b>👥 PLAY WITH FRIEND</b>

    <div class="small">
        Create a room and send the code
        to your friend.
    </div>

    <button
        class="green"
        style="width:100%;margin-top:8px"
        onclick="createRoom()">
        CREATE ROOM
    </button>

    <div id="roomCode"
         class="room">
        ------
    </div>

    <input
        id="joinCode"
        maxlength="6"
        placeholder="Friend room code">

    <button
        style="width:100%;margin-top:5px"
        onclick="joinRoom()">
        JOIN FRIEND
    </button>

    <div id="onlineStatus"
         class="status">
        Offline mode
    </div>

</div>

<div class="eval">

    <b id="evaluation">
        +0.0
    </b>

    <div class="evalbar">
        <i id="evaluationBar"></i>
    </div>

</div>

<div id="moves"
     class="moves">
</div>

</section>

<!-- ANALYSIS -->

<section id="analysis"
         class="tab">

<b>📊 GAME ANALYSIS</b>

<div class="status">
    Best Move · Great Move · Brilliant · Good ·
    Mistake · Blunder
</div>

<div id="review">
</div>

</section>

<!-- ACCOUNT -->

<section id="account"
         class="tab">

<div class="account">

    <div class="avatar">
        ♟
    </div>

    <div>

        <b id="accountName">
            Mohan
        </b>

        <div class="small">
            My Account
        </div>

    </div>

</div>

<div class="stats">

    <div class="stat">
        <b id="rating">1200</b>
        <span class="small">
            Rating
        </span>
    </div>

    <div class="stat">
        <b id="played">0</b>
        <span class="small">
            Played
        </span>
    </div>

    <div class="stat">
        <b id="wins">0</b>
        <span class="small">
            Wins
        </span>
    </div>

    <div class="stat">
        <b id="draws">0</b>
        <span class="small">
            Draws
        </span>
    </div>

    <div class="stat">
        <b id="losses">0</b>
        <span class="small">
            Losses
        </span>
    </div>

</div>

<br>

<input
    id="nameInput"
    placeholder="Username">

<button
    class="save"
    onclick="saveName()">
    Save
</button>

</section>

</aside>

</div>

</div>

<script type="module">

import {
    Chess
}
from "https://cdn.jsdelivr.net/npm/chess.js@1.4.0/+esm";


/* ================= LOGIN ================= */

const CORRECT_USERNAME="mohan";
const CORRECT_PASSWORD="12";

function login(){

    const username=
        document.getElementById(
            "loginUsername"
        ).value.trim();

    const password=
        document.getElementById(
            "loginPassword"
        ).value;

    const error=
        document.getElementById(
            "loginError"
        );

    if(
        username===CORRECT_USERNAME &&
        password===CORRECT_PASSWORD
    ){

        error.textContent="";

        document.getElementById(
            "loginScreen"
        ).style.display="none";

        document.getElementById(
            "app"
        ).style.display="block";

        account.name=username;

        saveAccount();

        renderBoard();

    }else{

        error.textContent=
            "Wrong username or password.";

    }
}

window.login=login;

function logout(){

    document.getElementById(
        "app"
    ).style.display="none";

    document.getElementById(
        "loginScreen"
    ).style.display="flex";

    document.getElementById(
        "loginPassword"
    ).value="";
}

window.logout=logout;


/* ================= CHESS ================= */

const chess=new Chess();

const board=
    document.getElementById("board");

const movesBox=
    document.getElementById("moves");

const message=
    document.getElementById("message");

const pieces={
    p:["♙","♟"],
    n:["♘","♞"],
    b:["♗","♝"],
    r:["♖","♜"],
    q:["♕","♛"],
    k:["♔","♚"]
};

let selected=null;
let flipped=false;
let lastMove=null;
let history=[];

let gameMode="offline";
let gameStarted=false;
let gameFinished=false;

let time={
    w:600,
    b:600
};

let timerEnabled=true;

let peer=null;
let connection=null;
let myColor=null;

let account=
JSON.parse(
localStorage.getItem(
"mohanChessAccount"
)
||
'{"name":"Mohan","rating":1200,"played":0,"wins":0,"draws":0,"losses":0}'
);


/* ================= ACCOUNT ================= */

function updateAccount(){

    document.getElementById(
        "accountName"
    ).textContent=account.name;

    document.getElementById(
        "topUser"
    ).textContent=account.name;

    document.getElementById(
        "whiteName"
    ).textContent=
        "♙ "+account.name;

    document.getElementById(
        "rating"
    ).textContent=account.rating;

    document.getElementById(
        "played"
    ).textContent=account.played;

    document.getElementById(
        "wins"
    ).textContent=account.wins;

    document.getElementById(
        "draws"
    ).textContent=account.draws;

    document.getElementById(
        "losses"
    ).textContent=account.losses;

    document.getElementById(
        "nameInput"
    ).value=account.name;
}

function saveAccount(){

    localStorage.setItem(
        "mohanChessAccount",
        JSON.stringify(account)
    );

    updateAccount();
}

updateAccount();


/* ================= BOARD ================= */

function squareName(row,col){

    return(
        "abcdefgh"[col]
        +(8-row)
    );
}

function renderBoard(){

    /*
       Remove only squares.
       Keep overlay separately.
    */

    board
        .querySelectorAll(".square")
        .forEach(
            s=>s.remove()
        );

    const rows=
        flipped
        ?[7,6,5,4,3,2,1,0]
        :[0,1,2,3,4,5,6,7];

    const cols=
        flipped
        ?[7,6,5,4,3,2,1,0]
        :[0,1,2,3,4,5,6,7];

    let legal=[];

    if(selected){

        const from=
            squareName(
                selected.row,
                selected.col
            );

        legal=chess.moves({
            square:from,
            verbose:true
        });
    }

    for(const row of rows){

        for(const col of cols){

            const square=
                squareName(row,col);

            const cell=
                document.createElement("div");

            cell.className=
                "square "+
                (
                    (row+col)%2===0
                    ?"light"
                    :"dark"
                );

            if(
                selected &&
                selected.row===row &&
                selected.col===col
            ){

                cell.classList.add(
                    "selected"
                );
            }

            if(
                lastMove &&
                (
                    lastMove.from===square ||
                    lastMove.to===square
                )
            ){

                cell.classList.add(
                    "last"
                );
            }

            const legalMove=
                legal.find(
                    m=>m.to===square
                );

            if(legalMove){

                if(chess.get(square))
                    cell.classList.add(
                        "capture"
                    );
                else
                    cell.classList.add(
                        "legal"
                    );
            }

            const piece=
                chess.get(square);

            if(piece){

                const p=
                    document.createElement(
                        "div"
                    );

                p.className=
                    "piece "+
                    (
                        piece.color==="w"
                        ?"white"
                        :"black"
                    );

                p.textContent=
                    pieces[piece.type]
                    [
                        piece.color==="w"
                        ?0
                        :1
                    ];

                cell.appendChild(p);
            }

            cell.onclick=()=>{
                clickSquare(
                    row,
                    col
                );
            };

            /*
               Insert before overlay.
               Overlay remains in the center.
            */

            board.insertBefore(
                cell,
                document.getElementById(
                    "gameOverlay"
                )
            );
        }
    }

    renderMoves();
    updateClock();
    updateMessage();
}


/* ================= MOVE ================= */

function clickSquare(row,col){

    if(gameFinished)
        return;

    if(
        gameMode==="online" &&
        myColor &&
        chess.turn()!==myColor
    )
        return;

    const square=
        squareName(row,col);

    if(selected){

        const from=
            squareName(
                selected.row,
                selected.col
            );

        const legal=
            chess.moves({
                square:from,
                verbose:true
            });

        const move=
            legal.find(
                m=>m.to===square
            );

        if(move){

            makeMove({
                from:from,
                to:square,
                promotion:"q"
            });

            return;
        }

        const piece=
            chess.get(square);

        if(
            piece &&
            piece.color===chess.turn()
        ){

            selected={
                row,
                col
            };

            renderBoard();
            return;
        }

        selected=null;

        renderBoard();
        return;
    }

    const piece=
        chess.get(square);

    if(
        piece &&
        piece.color===chess.turn()
    ){

        selected={
            row,
            col
        };

        renderBoard();
    }
}


function makeMove(
    move,
    remote=false
){

    if(gameFinished)
        return;

    const before=
        chess.fen();

    try{

        const result=
            chess.move(move);

        if(!result)
            return;

        history.push({

            before:before,

            move:result.san,

            fen:chess.fen()
        });

        lastMove={
            from:result.from,
            to:result.to
        };

        selected=null;

        gameStarted=true;

        if(
            gameMode==="online" &&
            !remote &&
            connection &&
            connection.open
        ){

            connection.send({

                type:"move",

                move:move
            });
        }

        renderBoard();

        analyseMove(
            before,
            result
        );

        if(
            chess.isCheckmate()
        ){

            showCheckmate(
                result
            );

        }else if(
            chess.isDraw()
        ){

            showDraw();
        }

    }catch(error){

        console.log(error);
    }
}


/* ================= CHECKMATE ================= */

function showCheckmate(result){

    gameFinished=true;

    const winner=
        chess.turn()==="w"
        ?"Black"
        :"White";

    document.getElementById(
        "resultTitle"
    ).textContent=
        "CHECKMATE";

    document.getElementById(
        "resultSub"
    ).textContent=
        winner+" wins the game!";

    document.getElementById(
        "gameOverlay"
    ).classList.add("show");

    message.textContent=
        "CHECKMATE — "+winner+" wins!";

    updateResult(winner);
}

function showDraw(){

    gameFinished=true;

    document.getElementById(
        "resultTitle"
    ).textContent=
        "DRAW";

    document.getElementById(
        "resultSub"
    ).textContent=
        "Game over";

    document.getElementById(
        "gameOverlay"
    ).classList.add("show");

    message.textContent=
        "Game drawn!";

    updateResult("Draw");
}


/* ================= MOVES ================= */

function renderMoves(){

    movesBox.innerHTML="";

    for(
        let i=0;
        i<history.length;
        i+=2
    ){

        const row=
            document.createElement(
                "div"
            );

        row.className="move";

        row.innerHTML=`
            <span>${i/2+1}.</span>
            <span>${history[i]?.move||""}</span>
            <span>${history[i+1]?.move||""}</span>
        `;

        movesBox.appendChild(row);
    }

    movesBox.scrollTop=
        movesBox.scrollHeight;
}


/* ================= CLOCK ================= */

function formatTime(seconds){

    seconds=
        Math.max(0,seconds);

    return(
        String(
            Math.floor(
                seconds/60
            )
        ).padStart(2,"0")
        +":"
        +
        String(
            seconds%60
        ).padStart(2,"0")
    );
}

function updateClock(){

    document.getElementById(
        "blackClock"
    ).textContent=
        formatTime(time.b);

    document.getElementById(
        "whiteClock"
    ).textContent=
        formatTime(time.w);

    document.getElementById(
        "whiteClock"
    ).classList.toggle(
        "active",
        chess.turn()==="w" &&
        timerEnabled
    );

    document.getElementById(
        "blackClock"
    ).classList.toggle(
        "active",
        chess.turn()==="b" &&
        timerEnabled
    );
}

setInterval(()=>{

    if(
        timerEnabled &&
        gameStarted &&
        !gameFinished
    ){

        const side=
            chess.turn();

        time[side]--;

        updateClock();

        if(time[side]<=0){

            gameFinished=true;

            const winner=
                side==="w"
                ?"Black"
                :"White";

            message.textContent=
                winner+
                " wins on time!";

            document.getElementById(
                "resultTitle"
            ).textContent=
                "TIME OUT";

            document.getElementById(
                "resultSub"
            ).textContent=
                winner+" wins!";

            document.getElementById(
                "gameOverlay"
            ).classList.add(
                "show"
            );

            updateResult(
                winner
            );
        }
    }

},1000);


/* ================= ACCOUNT RESULT ================= */

function updateResult(result){

    account.played++;

    if(result==="White"){

        account.wins++;
        account.rating+=8;

    }else if(result==="Black"){

        account.losses++;

        account.rating=
            Math.max(
                100,
                account.rating-8
            );

    }else{

        account.draws++;
    }

    saveAccount();
}


/* ================= NEW GAME ================= */

function newGame(){

    chess.reset();

    selected=null;

    lastMove=null;

    history=[];

    time={
        w:600,
        b:600
    };

    gameStarted=false;

    gameFinished=false;

    document.getElementById(
        "gameOverlay"
    ).classList.remove(
        "show"
    );

    document.getElementById(
        "review"
    ).innerHTML="";

    document.getElementById(
        "evaluation"
    ).textContent="+0.0";

    document.getElementById(
        "evaluationBar"
    ).style.width="50%";

    renderBoard();
}

window.newGame=newGame;


function undoMove(){

    if(gameMode==="online")
        return;

    if(history.length===0)
        return;

    chess.undo();

    history.pop();

    selected=null;

    lastMove=null;

    gameFinished=false;

    document.getElementById(
        "gameOverlay"
    ).classList.remove(
        "show"
    );

    renderBoard();
}

window.undoMove=undoMove;


function flipBoard(){

    flipped=!flipped;

    renderBoard();
}

window.flipBoard=flipBoard;


/* ================= TABS ================= */

function showTab(name){

    document
        .querySelectorAll(".tab")
        .forEach(
            t=>t.classList.remove(
                "active"
            )
        );

    document
        .querySelectorAll(".tabs button")
        .forEach(
            b=>b.classList.remove(
                "active"
            )
        );

    document
        .getElementById(name)
        .classList.add(
            "active"
        );

    if(name==="game")
        gameBtn.classList.add(
            "active"
        );

    if(name==="analysis")
        analysisBtn.classList.add(
            "active"
        );

    if(name==="account")
        accountBtn.classList.add(
            "active"
        );
}

window.showTab=showTab;


/* ================= SAVE NAME ================= */

function saveName(){

    const name=
        document.getElementById(
            "nameInput"
        ).value.trim();

    if(name){

        account.name=name;

        saveAccount();
    }
}

window.saveName=saveName;


/* ================= MODE ================= */

function setMode(mode){

    gameMode=mode;

    document
        .getElementById("offlineBtn")
        .classList.toggle(
            "active",
            mode==="offline"
        );

    document
        .getElementById("onlineBtn")
        .classList.toggle(
            "active",
            mode==="online"
        );

    if(mode==="offline"){

        myColor=null;

        document.getElementById(
            "onlineStatus"
        ).textContent=
            "Offline mode";

        message.textContent=
            "Offline — White to move";

    }else{

        message.textContent=
            "Online — create or join a room";

        document.getElementById(
            "onlineStatus"
        ).textContent=
            "Waiting for online friend";
    }
}

window.setMode=setMode;


/* ================= ANALYSIS ================= */

function analyseMove(
    before,
    result
){

    const item=
        document.createElement(
            "div"
        );

    item.className=
        "analysisItem";

    let label="GOOD";
    let cls="good";

    if(
        result.san.includes("#")
    ){

        label="BRILLIANT";
        cls="brilliant";

    }else if(
        result.san.includes("+")
    ){

        label="GREAT MOVE";
        cls="great";
    }

    item.innerHTML=`
        <span class="badge ${cls}">
            ${label}
        </span>
        <b> ${result.san}</b>
    `;

    document
        .getElementById("review")
        .prepend(item);

    document.getElementById(
        "evaluation"
    ).textContent="+0.0";

    document.getElementById(
        "evaluationBar"
    ).style.width="50%";
}


/* ================= KEYBOARD ================= */

document.addEventListener(
    "keydown",
    e=>{

        if(
            document.activeElement.tagName===
            "INPUT"
        )
            return;

        if(
            e.key.toLowerCase()==="r"
        )
            newGame();

        if(
            e.key.toLowerCase()==="f"
        )
            flipBoard();

        if(
            e.key.toLowerCase()==="u"
        )
            undoMove();
    }
);


/* ================= ONLINE ================= */

function randomRoom(){

    return Math.random()
        .toString(36)
        .substring(2,8)
        .toUpperCase();
}

function loadPeerScript(){

    return new Promise(
        (resolve,reject)=>{

            if(window.Peer){

                resolve();
                return;
            }

            const script=
                document.createElement(
                    "script"
                );

            script.src=
                "https://unpkg.com/peerjs@1.5.4/dist/peerjs.min.js";

            script.onload=resolve;

            script.onerror=reject;

            document.head.appendChild(
                script
            );
        }
    );
}

async function createRoom(){

    setMode("online");

    try{

        await loadPeerScript();

        const room=randomRoom();

        window.currentRoom=room;

        peer=
            new Peer(
                "mohan-chess-"+room
            );

        myColor="w";

        document.getElementById(
            "roomCode"
        ).textContent=room;

        document.getElementById(
            "onlineStatus"
        ).textContent=
            "Room created. Send code to friend.";

        peer.on(
            "connection",
            conn=>{

                connection=conn;

                setupConnection();
            }
        );

        peer.on(
            "error",
            error=>{

                console.log(error);

            }
        );

    }catch(error){

        document.getElementById(
            "onlineStatus"
        ).textContent=
            "Internet connection required.";
    }
}

window.createRoom=createRoom;


async function joinRoom(){

    setMode("online");

    const code=
        document.getElementById(
            "joinCode"
        ).value
        .trim()
        .toUpperCase();

    if(code.length<4){

        document.getElementById(
            "onlineStatus"
        ).textContent=
            "Enter room code.";

        return;
    }

    try{

        await loadPeerScript();

        myColor="b";

        peer=new Peer();

        peer.on(
            "open",
            ()=>{

                connection=
                    peer.connect(
                        "mohan-chess-"+code
                    );

                setupConnection();
            }
        );

    }catch(error){

        document.getElementById(
            "onlineStatus"
        ).textContent=
            "Internet connection required.";
    }
}

window.joinRoom=joinRoom;


function setupConnection(){

    connection.on(
        "open",
        ()=>{

            document.getElementById(
                "onlineStatus"
            ).textContent=
                "🟢 Connected with friend";

            message.textContent=
                myColor==="w"
                ?"Your turn"
                :"Friend's turn";

            connection.send({

                type:"sync",

                fen:chess.fen(),

                history:history
            });
        }
    );

    connection.on(
        "data",
        data=>{

            if(
                data.type==="move"
            ){

                makeMove(
                    data.move,
                    true
                );
            }

            if(
                data.type==="sync"
            ){

                try{

                    chess.load(
                        data.fen
                    );

                    history=
                        data.history||[];

                    renderBoard();

                }catch(error){

                    console.log(error);
                }
            }
        }
    );

    connection.on(
        "close",
        ()=>{

            document.getElementById(
                "onlineStatus"
            ).textContent=
                "🔴 Friend disconnected";
        }
    );
}


/* ================= START ================= */

renderBoard();

</script>

</body>
</html>