<!DOCTYPE html>
<html lang="en">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale-1.0">
    <title>Calculator</title>
    <link rel="stylesheet" href="calculator.css">
</head>

<body>

    <div class="calcWrapper">
        <div class="calcScreen" id="screen"></div>
        <div class="topRow">
            <button id="btn_del">del</button>
            <button id="btn_divide">/</button>
            <button id="btn_multiply">*</button>
            <button id="btn_subtract">-</button>

        </div>
        <div class="innerWrap">

            <div class="outerNumBtmRow">
                <div class="middleNumbers">
                    <button id="btn_1">1</button>
                    <button id="btn_2">2</button>
                    <button id="btn_3">3</button>
                    <button id="btn_4">4</button>
                    <button id="btn_5">5</button>
                    <button id="btn_6">6</button>
                    <button id="btn_7">7</button>
                    <button id="btn_8">8</button>
                    <button id="btn_9">9</button>
                </div>
                <div class=" bottomRow">
                    <button id="btn_0">0</button>
                    <button id="btn_decimal">.</button>
                </div>
            </div>
            <div class="sideColumn">
                <button id="btn_add">+</button>
                <button id="btn_enter">Enter</button>
            </div>
        </div>





    </div>

    <script src="calculator.js"></script>

</body onresize="calcSizeSetup">

</html>