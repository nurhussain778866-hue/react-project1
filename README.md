import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";
import "./App.css";
ReactDOM.createRoot(document.getElementById("root")).render(
<React.StrictMode>
<App />
</React.StrictMode>
);
App.jsx Code
Replace src/App.jsx with:
import { useState } from "react";
function App() {
const [count, setCount] = useState(0);
const increment = () => {
setCount(count + 1);
};
const decrement = () => {
setCount(count - 1);
};
const reset = () => {
setCount(0);
};
return (
<div className="container">
<h1>Counter App</h1>
<h2>{count}</h2>
<div className="buttons">
<button onClick={increment}>Increment</button>
<button onClick={decrement}>Decrement</button>
<button onClick={reset}>Reset</button>
</div>
</div>
);
}
export default App;
App.css Code
Replace src/App.css with:
body {
margin: 0;
font-family: Arial, sans-serif;
background-color: #f4f6f8;
}
.container {
text-align: center;
margin-top: 100px;
}
h1 {
color: #333;
}
h2 {font-size: 60px;margin: 20px 0;
}
.buttons button {
margin: 10px;
padding: 10px 20px;
font-size: 18px;
border: none;
border-radius: 5px;
background-color: #4cafef;
color: white;
cursor: pointer;
}
.buttons button:hover {
background-color: #3a8edb;
}
