let varArrNumbers = [];

const btn1 = document
  .getElementById("btn_1")
  .addEventListener("click", function (number) {
    // make the value appear inside the screen

    const screen = document.querySelector("#screen");
    varArrNumbers.push(1);
    //console.log(varArrNumbers.join(""));
    screen.textContent = varArrNumbers.join("");
  });

const btn2 = document
  .getElementById("btn_2")
  .addEventListener("click", function (number) {
    // make the value appear inside the screen

    const screen = document.querySelector("#screen");
    varArrNumbers.push(2);
    //console.log(varArrNumbers);
    screen.textContent = varArrNumbers.join("");
  });

const btn3 = document
  .getElementById("btn_3")
  .addEventListener("click", function (number) {
    // make the value appear inside the screen

    const screen = document.querySelector("#screen");
    varArrNumbers.push(3);
    //console.log(varArrNumbers);
    screen.textContent = varArrNumbers.join("");
  });

const btn4 = document
  .getElementById("btn_4")
  .addEventListener("click", function (number) {
    // make the value appear inside the screen

    const screen = document.querySelector("#screen");
    varArrNumbers.push(4);
    //console.log(varArrNumbers);
    screen.textContent = varArrNumbers.join("");
  });

const btn5 = document
  .getElementById("btn_5")
  .addEventListener("click", function (number) {
    // make the value appear inside the screen

    const screen = document.querySelector("#screen");
    varArrNumbers.push(5);
    //console.log(varArrNumbers);
    screen.textContent = varArrNumbers.join("");
  });

const btn6 = document
  .getElementById("btn_6")
  .addEventListener("click", function (number) {
    // make the value appear inside the screen

    const screen = document.querySelector("#screen");
    varArrNumbers.push(6);
    //console.log(varArrNumbers);
    screen.textContent = varArrNumbers.join("");
  });

const btn7 = document
  .getElementById("btn_7")
  .addEventListener("click", function (number) {
    // make the value appear inside the screen

    const screen = document.querySelector("#screen");
    varArrNumbers.push(7);
    //console.log(varArrNumbers);
    screen.textContent = varArrNumbers.join("");
  });

const btn8 = document
  .getElementById("btn_8")
  .addEventListener("click", function (number) {
    // make the value appear inside the screen

    const screen = document.querySelector("#screen");
    varArrNumbers.push(8);
    //console.log(varArrNumbers);
    screen.textContent = varArrNumbers.join("");
  });

const btn9 = document
  .getElementById("btn_9")
  .addEventListener("click", function (number) {
    // make the value appear inside the screen

    const screen = document.querySelector("#screen");
    varArrNumbers.push(9);
    //console.log(varArrNumbers);
    screen.textContent = varArrNumbers.join("");
  });

const btn0 = document
  .getElementById("btn_0")
  .addEventListener("click", function (number) {
    // make the value appear inside the screen

    const screen = document.querySelector("#screen");
    varArrNumbers.push(0);
    //console.log(varArrNumbers);
    screen.textContent = varArrNumbers.join("");
  });

const btnSubtract = document
  .getElementById("btn_subtract")
  .addEventListener("click", function (number) {
    // make the value appear inside the screen

    const screen = document.querySelector("#screen");
    //console.log(lastLength(varArrNumbers.length));
    var lastItem = varArrNumbers[varArrNumbers.length - 1];
    if (!isNaN(lastItem)) {
      varArrNumbers.push("-");
    }
    screen.textContent = varArrNumbers.join("");
  });

const btnDecimal = document
  .getElementById("btn_decimal")
  .addEventListener("click", function (number) {
    // make the value appear inside the screen

    const screen = document.querySelector("#screen");
    varArrNumbers.push(".");
    //console.log(varArrNumbers);
    screen.textContent = varArrNumbers.join("");
  });

const btnMultiply = document
  .getElementById("btn_multiply")
  .addEventListener("click", function (number) {
    // make the value appear inside the screen

    const screen = document.querySelector("#screen");
    //console.log(lastLength(varArrNumbers.length));
    var lastItem = varArrNumbers[varArrNumbers.length - 1];
    if (!isNaN(lastItem)) {
      varArrNumbers.push("*");
    }
    screen.textContent = varArrNumbers.join("");
  });

const btnDivide = document
  .getElementById("btn_divide")
  .addEventListener("click", function (number) {
    // make the value appear inside the screen

    const screen = document.querySelector("#screen");
    //console.log(lastLength(varArrNumbers.length));
    var lastItem = varArrNumbers[varArrNumbers.length - 1];
    if (!isNaN(lastItem)) {
      varArrNumbers.push("/");
    }
    screen.textContent = varArrNumbers.join("");
  });

const btnAdd = document
  .getElementById("btn_add")
  .addEventListener("click", function (number) {
    // make the value appear inside the screen

    const screen = document.querySelector("#screen");
    //console.log(lastLength(varArrNumbers.length));
    var lastItem = varArrNumbers[varArrNumbers.length - 1];
    if (!isNaN(lastItem)) {
      varArrNumbers.push("+");
    }
    screen.textContent = varArrNumbers.join("");
  });

function lastLength(array) {
  return array[array.length - 1];
}

const btnDel = document
  .getElementById("btn_del")
  .addEventListener("click", function (number) {
    // make the value appear inside the screen

    const screen = document.querySelector("#screen");
    varArrNumbers.pop();
    //console.log(varArrNumbers);
    screen.textContent = varArrNumbers.join("");
  });

const btnEnter = document
  .getElementById("btn_enter")
  .addEventListener("click", function (number) {
    // make the value appear inside the screen

    const screen = document.querySelector("#screen");

    let arrayJoined = varArrNumbers.join("");
    screen.textContent = eval(arrayJoined);
  });

let varScreen = document.getElementById("screen");