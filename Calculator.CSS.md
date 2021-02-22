html,
body {
  height: 100%;
}
div {
  border: none;
}
.calcWrapper {
  height: 50%;
  width: 50%;
  display: flex;
  flex-direction: column;
}

button {
  border-radius: 5px;
  font-size: 1.5rem;
  background: cadetblue;
}

.calcScreen {
  background-color: green;
  flex: 1;
}

.topRow {
  flex: 1;
  display: flex;
  flex-direction: row;
}

.topRow > button {
  flex: 1;
  margin: 1%;
  text-align: center;
}

.innerWrap {
  display: flex;
  flex-direction: row;
  flex: 4;
}

.sideColumn {
  flex: 1;
  display: flex;
  flex-direction: column;
}

.sideColumn > button {
  flex: 1;
  margin: 3%;
}

.outerNumBtmRow {
  display: flex;
  flex-direction: column;
  flex: 3;
}

.middleNumbers {
  display: flex;
  flex-direction: row;
  flex: 3;
  flex-wrap: wrap;
}
.middleNumbers > button {
  flex: 1 30%;
  margin: 1%;
  text-align: center;
  justify-content: space-around;
}

.bottomRow {
  flex: 1;
  display: flex;
  flex-direction: row;
}

.bottomRow > button {
  flex: 1;
  margin: 1%;
}

.bottomRow > button:nth-of-type(1) {
  flex: 2;
}

