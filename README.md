# Ex06 BMI Calculator
## Date:07-12-2026

## AIM
To create a BMI calculator using React Router 

## ALGORITHM
### STEP 1 State Initialization
Manage the current page (Home or Calculator) using React Router.

### STEP 2 User Input
Accept weight and height inputs from the user.

### STEP 3 BMI Calculation
Calculate the BMI based on user input.

### STEP 4 Categorization
Classify the BMI result into categories (Underweight, Normal weight, Overweight, Obesity).

### STEP 5 Navigation
Navigate between pages using React Router.

## PROGRAM
# App.jsx
```

import React, { useState } from "react";
import "./App.css";

function App() {
  const [height, setHeight] = useState("");
  const [weight, setWeight] = useState("");
  const [bmi, setBmi] = useState(null);
  const [category, setCategory] = useState("");

  const calculateBMI = () => {
    if (height <= 0 || weight <= 0 || !height || !weight) {
      alert("Please enter valid height and weight");
      return;
    }

    const heightInMeters = height / 100;
    const result = weight / (heightInMeters * heightInMeters);

    setBmi(result.toFixed(2));

    if (result < 18.5) {
      setCategory("Underweight");
    } else if (result < 25) {
      setCategory("Normal Weight");
    } else if (result < 30) {
      setCategory("Overweight");
    } else {
      setCategory("Obese");
    }
  };

  const reset = () => {
    setHeight("");
    setWeight("");
    setBmi(null);
    setCategory("");
  };

  return (
    <div className="container">
      <div className="calculator">
        <h1>BMI Calculator</h1>
        <p className="subtitle">
          Calculate Your Body Mass Index
        </p>

        <label>Height (cm)</label>
        <input
          type="number"
          placeholder="Enter your height"
          value={height}
          onChange={(e) => setHeight(e.target.value)}
        />

        <label>Weight (kg)</label>
        <input
          type="number"
          placeholder="Enter your weight"
          value={weight}
          onChange={(e) => setWeight(e.target.value)}
        />

        <button onClick={calculateBMI}>
          Calculate BMI
        </button>

        <button className="reset" onClick={reset}>
          Reset
        </button>

        {bmi !== null && (
          <div className="result">
            <h2>Your BMI: {bmi}</h2>
            <h3>{category}</h3>
          </div>
        )}
      </div>

      <footer>
        Name: Rohith V | Register Number: 212224220083
      </footer>
    </div>
  );
}

export default App;

```
# App.css
```

.container {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 25px;
  font-family: Arial, sans-serif;
}

.calculator {
  width: 100%;
  max-width: 420px;
  background: white;
  padding: 30px;
  border-radius: 15px;
  box-shadow: 0 5px 20px #b8c5d6;
}

h1 {
  text-align: center;
  color: #164e9b;
}

.subtitle {
  text-align: center;
  color: gray;
  margin-bottom: 25px;
}

label {
  display: block;
  margin-top: 15px;
  font-weight: bold;
}

input {
  width: 100%;
  padding: 12px;
  margin-top: 8px;
  border: 1px solid #aaa;
  border-radius: 7px;
  font-size: 16px;
}

button {
  width: 100%;
  padding: 13px;
  margin-top: 20px;
  border: none;
  border-radius: 7px;
  background: #1769d2;
  color: white;
  font-size: 16px;
  cursor: pointer;
}

button:hover {
  background: #104b9c;
}

.reset {
  margin-top: 10px;
  background: #555;
}

.result {
  margin-top: 25px;
  padding: 18px;
  text-align: center;
  background: #e8f2ff;
  border-radius: 10px;
  color: #164e9b;
}

footer {
  margin-top: 30px;
  padding: 15px;
  text-align: center;
  font-weight: bold;
}

@media (max-width: 480px) {
  .calculator {
    padding: 20px;
  }

  h1 {
    font-size: 27px;
  }
}

```
# index.css
```

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: #eef4fc;
  min-height: 100vh;
}

```
# main.jsx
```
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App.jsx";
import "./index.css";

ReactDOM.createRoot(document.getElementById("root")).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```
# index.html
```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>BMI Calculator</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

## OUTPUT
![alt text](<Screenshot (67).png>)


## RESULT
The program for creating BMI Calculator using React Router is executed successfully.
