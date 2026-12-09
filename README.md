# Lab Programs: Full Small Runnable Code

HTML programs (1, 2, 3, 11): save as `.html` and open in the browser.
React programs (4, 5, 6, 7): `npm create vite@latest myapp -- --template react`, then `cd myapp`, `npm install`, replace `src/App.jsx` with the code, `npm run dev`.
Node programs (8, 9, 10, 12, 13): save as `.js`, run `node file.js`.

---

## 1. Registration Form (index.html)

```html
<!DOCTYPE html>
<html>
<body>
<form>
  Username <input id="u"> <span id="eu" style="color:red"></span><br>
  Email <input id="e"> <span id="ee" style="color:red"></span><br>
  Mobile <input id="m"> <span id="em" style="color:red"></span><br>
  Password <input type="password" id="p"> <span id="ep" style="color:red"></span><br>
  Confirm <input type="password" id="c"> <span id="ec" style="color:red"></span><br>
  Branch
  <select id="b"><option>CSE</option><option>ISE</option><option>ECE</option></select><br>
  Photo <input type="file" id="pic"><br>
  <button type="button" onclick="reg()">Register</button>
  <button type="reset">Reset</button>
</form>
<div id="out"></div>

<script>
function reg() {
  var u = document.getElementById("u").value;
  var e = document.getElementById("e").value;
  var m = document.getElementById("m").value;
  var p = document.getElementById("p").value;
  var c = document.getElementById("c").value;
  var ok = true;

  document.getElementById("eu").innerText = "";
  document.getElementById("ee").innerText = "";
  document.getElementById("em").innerText = "";
  document.getElementById("ep").innerText = "";
  document.getElementById("ec").innerText = "";

  if (u.length < 6) {
    document.getElementById("eu").innerText = "Min 6 characters";
    ok = false;
  }
  if (!/^\S+@\S+\.\S+$/.test(e)) {
    document.getElementById("ee").innerText = "Invalid email";
    ok = false;
  }
  if (!/^\d{10}$/.test(m)) {
    document.getElementById("em").innerText = "Must be 10 digits";
    ok = false;
  }
  if (!/[a-zA-Z]/.test(p) || !/\d/.test(p)) {
    document.getElementById("ep").innerText = "Need letters and numbers";
    ok = false;
  }
  if (p != c) {
    document.getElementById("ec").innerText = "Passwords do not match";
    ok = false;
  }
  if (!ok) return;

  var card = document.createElement("div");
  card.style.border = "1px solid black";
  card.style.padding = "10px";
  card.style.width = "200px";
  card.innerHTML = "<h3>" + u + "</h3><p>" + e + "</p><p>" + m + "</p><p>" +
                   document.getElementById("b").value + "</p>";

  var f = document.getElementById("pic").files[0];
  if (f) {
    var img = document.createElement("img");
    img.src = URL.createObjectURL(f);
    img.width = 80;
    card.appendChild(img);
  }
  document.getElementById("out").innerHTML = "";
  document.getElementById("out").appendChild(card);
}
</script>
</body>
</html>
```

---

## 2. DOM Manipulation (dom.html)

```html
<!DOCTYPE html>
<html>
<body>
<div id="box">Box</div>
<ul><li>Apple</li><li>Mango</li><li>Grapes</li></ul>
<p>Para one</p>
<p class="note">Old text</p>
<button>One</button> <button>Two</button>

<script>
document.getElementById("box").style.backgroundColor = "yellow";

var li = document.querySelectorAll("li");
for (var i = 0; i < li.length; i++) {
  li[i].style.color = "blue";
}

var btn = document.querySelectorAll("button");
for (var i = 0; i < btn.length; i++) {
  btn[i].onclick = function () {
    this.innerText = "Clicked!";
  };
}

var p = document.querySelectorAll("p");
for (var i = 0; i < p.length; i++) {
  p[i].style.fontSize = "24px";
}

document.querySelector(".note").innerText = "New text";
</script>
</body>
</html>
```

---

## 3. Event Handling (events.html)

```html
<!DOCTYPE html>
<html>
<body>
<button id="btn">Click me</button>
<p id="msg"></p>

<input id="txt" placeholder="Type here">
<p id="out"></p>

<input type="password" id="pw" placeholder="Password">
<p id="st"></p>

<script>
// click anywhere on the page
document.body.onclick = function () {
  alert("Body clicked");
};

// button click: change text, show message
document.getElementById("btn").onclick = function () {
  this.innerText = "Clicked";
  document.getElementById("msg").innerText = "Success!";
};

// oninput: runs on every keystroke, copies text to paragraph
document.getElementById("txt").oninput = function () {
  document.getElementById("out").innerText = this.value;
};

// oninput: password strength by length
document.getElementById("pw").oninput = function () {
  var n = this.value.length;
  if (n < 6) {
    document.getElementById("st").innerText = "Weak";
  } else if (n < 10) {
    document.getElementById("st").innerText = "Medium";
  } else {
    document.getElementById("st").innerText = "Strong";
  }
};
</script>
</body>
</html>
```

---

## 4. React Class Lifecycle (src/App.jsx)

```jsx
import React from "react";

class App extends React.Component {
  constructor(props) {
    super(props);
    this.state = { city: "Mysore" };
    console.log("constructor");
  }
  static getDerivedStateFromProps() {
    console.log("getDerivedStateFromProps");
    return null;
  }
  componentDidMount() {
    console.log("componentDidMount");
    setTimeout(() => this.setState({ city: "Bangalore" }), 2000);
  }
  shouldComponentUpdate() {
    console.log("shouldComponentUpdate");
    return true;
  }
  getSnapshotBeforeUpdate(prevProps, prevState) {
    console.log("getSnapshotBeforeUpdate");
    return prevState.city;
  }
  componentDidUpdate(prevProps, prevState, snapshot) {
    console.log("componentDidUpdate: " + snapshot + " -> " + this.state.city);
  }
  render() {
    console.log("render");
    return <h1>City: {this.state.city}</h1>;
  }
}

export default App;
```

Open the browser console (F12) to see the order.
If logs appear twice, remove `<StrictMode>` in `src/main.jsx`.

---

## 5. Error Boundaries (src/App.jsx)

```jsx
import React from "react";

class ErrorBoundary extends React.Component {
  state = { error: null };
  static getDerivedStateFromError(error) {
    return { error: error.message };
  }
  render() {
    if (this.state.error) {
      return <h3>Error: {this.state.error}</h3>;
    }
    return this.props.children;
  }
}

function Divide({ a, b }) {
  if (b === 0) throw new Error("Division by zero");
  return <p>{a / b}</p>;
}

function Item({ i }) {
  const arr = [10, 20, 30];
  if (i < 0 || i >= arr.length) throw new Error("Array index out of bound");
  return <p>{arr[i]}</p>;
}

export default function App() {
  return (
    <div>
      <ErrorBoundary><Divide a={10} b={0} /></ErrorBoundary>
      <ErrorBoundary><Item i={5} /></ErrorBoundary>
    </div>
  );
}
```

---

## 6. useState and useEffect (src/App.jsx)

```jsx
import { useState, useEffect } from "react";

function Age({ age }) {
  const [a, setA] = useState(age);
  const [input, setInput] = useState("");

  useEffect(() => {
    console.log("Age is " + a);
  }, [a]);

  return (
    <div>
      <h1>Age: {a}</h1>
      <input value={input} onChange={(e) => setInput(e.target.value)} />
      <button onClick={() => setA(input)}>Update</button>
    </div>
  );
}

export default function App() {
  return <Age age={20} />;
}
```

---

## 7. React Router (src/App.jsx)

Extra install: `npm install react-router-dom`

```jsx
import { BrowserRouter, Routes, Route, Link, useParams } from "react-router-dom";

const tasks = [
  { id: 1, name: "Study" },
  { id: 2, name: "Code" },
];

function Dashboard() {
  return (
    <ul>
      {tasks.map((t) => (
        <li key={t.id}><Link to={"/task/" + t.id}>{t.name}</Link></li>
      ))}
    </ul>
  );
}

function TaskDetails() {
  const { taskId } = useParams();
  const t = tasks.find((x) => x.id == taskId);
  if (!t) {
    return <h2>No such task</h2>;
  }
  return <h2>{t.name} (ID: {taskId})</h2>;
}

function Settings() {
  return <label><input type="checkbox" /> Dark mode</label>;
}

function NotFound() {
  return <h2>404 - Page Not Found</h2>;
}

export default function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Dashboard</Link> | <Link to="/settings">Settings</Link>
      </nav>
      <Routes>
        <Route path="/" element={<Dashboard />} />
        <Route path="/task/:taskId" element={<TaskDetails />} />
        <Route path="/settings" element={<Settings />} />
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  );
}
```

---

## 8. Console Input to File (input.js)

```js
const fs = require("fs");
const readline = require("readline");

const rl = readline.createInterface({ input: process.stdin, output: process.stdout });

rl.question("Enter text: ", function (data) {
  fs.writeFileSync("output.txt", data);
  console.log("Saved to output.txt");
  rl.close();
});
```

---

## 9. Custom Module

**fileOperations.js**
```js
const fs = require("fs");

exports.readFile = function (file) {
  return fs.readFileSync(file, "utf8");
};
exports.writeFile = function (file, data) {
  fs.writeFileSync(file, data);
};
exports.appendFile = function (file, data) {
  fs.appendFileSync(file, data);
};
```

**app.js** (run `node app.js`)
```js
const fo = require("./fileOperations");

fo.writeFile("test.txt", "Hello\n");
fo.appendFile("test.txt", "World\n");
console.log(fo.readFile("test.txt"));
```

---

## 10. Node Events (events.js)

```js
const EventEmitter = require("events");
const em = new EventEmitter();

function greet(name) {
  console.log("Hello " + name);
}

em.on("greet", greet);              // add listener
em.emit("greet", "NIE");            // prints Hello NIE
em.removeListener("greet", greet);  // remove listener
em.emit("greet", "NIE");            // prints nothing
console.log("Listener removed");
```

---

## 11. onclick, onmouseover, onkeyup, onfocus (events2.html)

```html
<!DOCTYPE html>
<html>
<body>
<button onclick="alert('Clicked')">Click</button>
<p onmouseover="this.style.color='red'">Hover over me</p>
<input onkeyup="document.getElementById('o').innerText = this.value" placeholder="Type">
<p id="o"></p>
<input onfocus="this.style.background='yellow'" placeholder="Focus me">
</body>
</html>
```

---

## 12. MongoDB Native Driver

Needs MongoDB running locally. Setup: `npm install mongodb`

**employees.json**
```json
[
  { "empId": 101, "name": "Ravi", "designation": "Developer" },
  { "empId": 102, "name": "Asha", "designation": "Tester" }
]
```

**mongo.js** (run `node mongo.js`)
```js
const fs = require("fs");
const { MongoClient } = require("mongodb");

async function main() {
  const client = new MongoClient("mongodb://127.0.0.1:27017");
  await client.connect();
  const col = client.db("CompanyDB").collection("employees");

  const data = JSON.parse(fs.readFileSync("employees.json", "utf8"));
  await col.insertMany(data);

  await col.updateOne({ empId: 101 }, { $set: { designation: "Manager" } });

  const all = await col.find().toArray();
  fs.writeFileSync("updated_employees.json", JSON.stringify(all, null, 2));

  console.log("Export completed successfully");
  await client.close();
}

main();
```

---

## 13. Express CRUD, Teachers (server.js)

Setup: `npm install express`, run `node server.js`.

```js
const express = require("express");
const app = express();
app.use(express.json());

let teachers = {};
let id = 1;

app.post("/teachers", (req, res) => {
  teachers[id] = req.body;
  id++;
  res.json({ message: "Added" });
});

app.get("/teachers", (req, res) => {
  res.json(teachers);
});

app.get("/teachers/:id", (req, res) => {
  if (!teachers[req.params.id]) return res.status(404).json({ error: "Not found" });
  res.json(teachers[req.params.id]);
});

app.put("/teachers/:id", (req, res) => {
  if (!teachers[req.params.id]) return res.status(404).json({ error: "Not found" });
  teachers[req.params.id] = req.body;
  res.json({ message: "Updated" });
});

app.delete("/teachers/:id", (req, res) => {
  if (!teachers[req.params.id]) return res.status(404).json({ error: "Not found" });
  delete teachers[req.params.id];
  res.json({ message: "Deleted" });
});

app.listen(3000);
```


Run these in Command Prompt in a second window while node server.js is running in the first. Windows 10 and later include curl.

curl -X POST localhost:3000/teachers -H "Content-Type: application/json" -d "{\"name\":\"Ravi\",\"department\":\"CSE\",\"experience\":5,\"email\":\"ravi@nie.ac.in\"}"
curl localhost:3000/teachers

curl localhost:3000/teachers/1

curl -X PUT localhost:3000/teachers/1 -H "Content-Type: application/json" -d "{\"name\":\"Ravi\",\"department\":\"ISE\",\"experience\":6,\"email\":\"ravi@nie.ac.in\"}"


curl -X DELETE localhost:3000/teachers/1

curl -X POST localhost:3000/teachers -H "Content-Type: application/json" -d "{\"name\":\"Ravi\",\"department\":\"CSE\",\"experience\":5,\"email\":\"ravi@nie.ac.in\"}"
curl localhost:3000/teachers
curl localhost:3000/teachers/1
curl -X PUT localhost:3000/teachers/1 -H "Content-Type: application/json" -d "{\"name\":\"Ravi\",\"department\":\"ISE\",\"experience\":6,\"email\":\"ravi@nie.ac.in\"}"
curl -X DELETE localhost:3000/teachers/1
# labexam