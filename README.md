# Stylish-Stopwatch-
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Saurabh Stopwatch</title>
    <style type="text/css">
        h1{
            font-size: 190px;
            text-align: center;
            margin-top: 170px;
            font-style: italic;
            color: saddlebrown;
            text-shadow: 10px 3px 10px salmon;
            
        }
        .buttons{
            text-align: center;
            margin-top: 50px;
        }
        button{
            font-size: 30px;
            margin: 10px;
            padding: 12px 25px;
            cursor: pointer;
            border: none;
            border-radius: 10px;
            background: linear-gradient(135deg, #ff9966, #ff5e62);
            color: white;
            font-weight: bold;
            box-shadow: 0 5px 15px rgba(0,0,0,0.3);
            transition: all 0.3s ease;
        }
        button:hover{
            transform: scale(1.1);
            background: linear-gradient(135deg, #36d1dc, #5b86e5);
            box-shadow: 0 8px 20px rgba(0,0,0,0.5);
        }
        button:active{
            transform: scale(0.95);
        }
    </style>
</head>
<body>
    <h1 id="display">00 : 00 : 00 : 000</h1>
    <div class="buttons">
        <button onclick="start()">Start</button>
        <button onclick="stop()">Stop</button>
        <button onclick="reset()">Reset</button>
    </div>

<script type="text/javascript">
    let hr = 0, min = 0, sec = 0, ms = 0;
    let timer = false;

    function start(){
        if(!timer){
            timer = true;
            runStopwatch();
        }
    }

    function stop(){
        timer = false;
    }

    function reset(){
        timer = false;
        hr = 0; min = 0; sec = 0; ms = 0;
        document.getElementById("display").innerText = "00 : 00 : 00 : 000";
    }

    function runStopwatch(){
        if(timer){
            ms += 10;
            if(ms >= 1000){
                ms = 0;
                sec++;
            }
            if(sec == 60){
                sec = 0;
                min++;
            }
            if(min == 60){
                min = 0;
                hr++;
            }

            let h = hr < 10 ? "0"+hr : hr;
            let m = min < 10 ? "0"+min : min;
            let s = sec < 10 ? "0"+sec : sec;
            let milli = ms < 100 ? (ms < 10 ? "00"+ms : "0"+ms) : ms;

            document.getElementById("display").innerText = h + " : " + m + " : " + s + " : " + milli;

            setTimeout(runStopwatch, 10);
        }
    }
</script>
</body>
</html>

