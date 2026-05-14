<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Chess Battle</title>

<style>
body{
    background:#111;
    color:white;
    font-family:Arial;
    display:flex;
    flex-direction:column;
    align-items:center;
    margin:0;
    padding:20px;
}

h1{
    margin-bottom:10px;
}

.info{
    display:flex;
    gap:20px;
    margin-bottom:15px;
    font-size:20px;
}

.board{
    display:grid;
    grid-template-columns:repeat(8,80px);
    grid-template-rows:repeat(8,80px);
    border:4px solid white;
}

.cell{
    width:80px;
    height:80px;
    display:flex;
    justify-content:center;
    align-items:center;
    font-size:50px;
    cursor:pointer;
    user-select:none;
}

.white{
    background:#f0d9b5;
}

.black{
    background:#b58863;
}

.selected{
    outline:4px solid yellow;
}

button{
    margin-top:20px;
    padding:10px 20px;
    font-size:18px;
    cursor:pointer;
    border:none;
    border-radius:10px;
}

.status{
    margin-top:15px;
    font-size:22px;
}
</style>
</head>
<body>

<h1>♟️ Chess Battle</h1>

<div class="info">
    <div>⏱️ Putih: <span id="whiteTimer">300</span>s</div>
    <div>⏱️ Hitam: <span id="blackTimer">300</span>s</div>
</div>

<div class="board" id="board"></div>

<div class="status" id="status">Giliran: Putih</div>

<button onclick="resetGame()">Restart</button>

<script>
const board = document.getElementById("board");
const statusText = document.getElementById("status");

let turn = "white";

const initialBoard = [
["♜","♞","♝","♛","♚","♝","♞","♜"],
["♟","♟","♟","♟","♟","♟","♟","♟"],
["","","","","","","",""],
["","","","","","","",""],
["","","","","","","",""],
["","","","","","","",""],
["♙","♙","♙","♙","♙","♙","♙","♙"],
["♖","♘","♗","♕","♔","♗","♘","♖"]
];

let pieces = JSON.parse(JSON.stringify(initialBoard));

let selected = null;

const whitePieces = ["♙","♖","♘","♗","♕","♔"];
const blackPieces = ["♟","♜","♞","♝","♛","♚"];

function drawBoard(){
    board.innerHTML = "";

    for(let row=0; row<8; row++){
        for(let col=0; col<8; col++){

            const cell = document.createElement("div");

            cell.classList.add("cell");

            if((row+col)%2===0){
                cell.classList.add("white");
            }else{
                cell.classList.add("black");
            }

            cell.textContent = pieces[row][col];

            cell.addEventListener("click",()=>handleClick(row,col,cell));

            board.appendChild(cell);
        }
    }
}

function handleClick(row,col,cell){

    const piece = pieces[row][col];

    if(selected){

        pieces[row][col] = pieces[selected.row][selected.col];
        pieces[selected.row][selected.col] = "";

        selected = null;

        switchTurn();

        drawBoard();

        setTimeout(aiMove,500);

    }else{

        if(turn==="white" && whitePieces.includes(piece)){
            selected = {row,col};
            cell.classList.add("selected");
        }
    }
}

function switchTurn(){

    if(turn==="white"){
        turn="black";
        statusText.textContent="Giliran: Hitam (AI)";
    }else{
        turn="white";
        statusText.textContent="Giliran: Putih";
    }
}

function aiMove(){

    if(turn!=="black") return;

    let black = [];

    for(let r=0;r<8;r++){
        for(let c=0;c<8;c++){
            if(blackPieces.includes(pieces[r][c])){
                black.push({r,c});
            }
        }
    }

    if(black.length===0) return;

    let randomPiece = black[Math.floor(Math.random()*black.length)];

    let moves = [
        [1,0],
        [0,1],
        [0,-1],
        [1,1],
        [1,-1]
    ];

    let randomMove = moves[Math.floor(Math.random()*moves.length)];

    let nr = randomPiece.r + randomMove[0];
    let nc = randomPiece.c + randomMove[1];

    if(nr>=0 && nr<8 && nc>=0 && nc<8){

        if(!blackPieces.includes(pieces[nr][nc])){

            pieces[nr][nc] = pieces[randomPiece.r][randomPiece.c];
            pieces[randomPiece.r][randomPiece.c] = "";
        }
    }

    switchTurn();

    drawBoard();
}

let whiteTime = 300;
let blackTime = 300;

setInterval(()=>{

    if(turn==="white"){
        whiteTime--;
        document.getElementById("whiteTimer").textContent=whiteTime;

        if(whiteTime<=0){
            alert("Hitam menang!");
            resetGame();
        }

    }else{

        blackTime--;
        document.getElementById("blackTimer").textContent=blackTime;

        if(blackTime<=0){
            alert("Putih menang!");
            resetGame();
        }
    }

},1000);

function resetGame(){

    pieces = JSON.parse(JSON.stringify(initialBoard));

    whiteTime = 300;
    blackTime = 300;

    turn="white";

    statusText.textContent="Giliran: Putih";

    drawBoard();
}

drawBoard();
</script>

</body>
</html>
