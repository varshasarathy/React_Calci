# Ex 04 Simple Calculator - React Project
## Date: 27-11-2026
## Name : VARSHA SARATHI
## Reg No : 212223040233

## AIM
To  develop a Simple Calculator using React.js with clean and responsive design, ensuring a smooth user experience across different screen sizes.

## ALGORITHM
### STEP 1
Create a React App.

### STEP 2
Open a terminal and run:
  <ul><li>npx create-react-app simple-calculator</li>
  <li>cd simple-calculator</li>
  <li>npm start</li></ul>

### STEP 3
Inside the src/ folder, create a new file Calculator.js and define the basic structure.

### STEP 4
Plan the UI: Display screen, number buttons (0-9), operators (+, -, *, /), clear (C), and equal (=).

### STEP 5
Create a new file Calculator.css in src/ and add the styling.

### STEP 6
Open src/App.js and modify it.

### STEP 7
Start the development server.
  npm start

### STEP 8
Open http://localhost:3000/ in the browser.

### STEP 9
Test the calculator by entering numbers and operations.

### STEP 10
Fix styling issues and refine content placement.

### STEP 11
Deploy the website.

### STEP 12
Upload to GitHub Pages for free hosting.

## PROGRAM
### main.jsx:
```
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App.jsx'
import './style.css'

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
)

```
### calci.css:
```

@import url('https://fonts.googleapis.com/css2?family=DM+Mono:wght@400;500&family=Manrope:wght@400;500;600;700;800&display=swap');

:root {
  font-family: 'Manrope', sans-serif;
  color: #f4f5fb;
  background: #10131d;
  font-synthesis: none;
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  min-width: 320px;
  min-height: 100vh;
}

button {
  font: inherit;
}

/* Main Page */
.page {
  min-height: 100vh;
  display: flex;
  flex-direction: column;
  align-items: center;
  position: relative;
  overflow: hidden;
  padding: 28px 22px 22px;
  background: radial-gradient(ellipse at 50% 42%, #1c2234, #121622 45%, #0d1018);
}

/* Background Effects */
.ambient {
  position: absolute;
  border-radius: 50%;
  filter: blur(90px);
  opacity: 0.22;
  pointer-events: none;
}

.ambient-one {
  width: 260px;
  height: 260px;
  background: #a34c55;
  top: 20%;
  left: -140px;
}

.ambient-two {
  width: 300px;
  height: 300px;
  background: #4b5fc0;
  bottom: 8%;
  right: -170px;
}

/* Header */
.topbar {
  width: min(100%, 1050px);
  display: flex;
  justify-content: space-between;
  align-items: center;
  position: relative;
  z-index: 1;
}

.brand {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 14px;
  font-weight: 800;
  letter-spacing: 2px;
}

.brand-icon {
  display: grid;
  place-items: center;
  width: 34px;
  height: 34px;
  border-radius: 11px;
  background: #292e40;
  color: #e58b82;
}

.brand-accent,
.top-tag svg {
  color: #e58b82;
}

.top-tag {
  display: flex;
  align-items: center;
  gap: 7px;
  color: #a7adbf;
  font-size: 10px;
  font-weight: 700;
  letter-spacing: 1.5px;
}

/* Hero Section */
.hero {
  margin: 48px 0 27px;
  text-align: center;
  position: relative;
  z-index: 1;
}

.eyebrow {
  margin: 0 0 12px;
  color: #df9186;
  font-size: 10px;
  font-weight: 800;
  letter-spacing: 3px;
}

h1 {
  margin: 0;
  font-size: clamp(32px, 6vw, 49px);
  font-weight: 800;
  letter-spacing: -2.5px;
}

h1 span {
  color: #e69a8c;
}

.subtitle {
  margin: 11px 0 0;
  color: #9299ad;
  font-size: 13px;
}

/* Calculator */
.calculator {
  width: min(100%, 360px);
  padding: 20px;
  position: relative;
  z-index: 1;
  border: 1px solid #34394b;
  border-radius: 25px;
  background: linear-gradient(145deg, rgba(37, 42, 59, 0.96), rgba(24, 28, 41, 0.98));
  box-shadow: 0 28px 80px rgba(0, 0, 0, 0.38), inset 0 1px 0 rgba(255, 255, 255, 0.06);
}

.calc-head {
  display: flex;
  justify-content: space-between;
  padding: 1px 3px 15px;
  color: #8d95aa;
  font-size: 9px;
  font-weight: 800;
  letter-spacing: 1.8px;
}

.live-dot {
  color: #8ac6a6;
}

.screen {
  min-height: 106px;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  align-items: flex-end;
  padding: 15px 16px;
  overflow: hidden;
  border: 1px solid #303649;
  border-radius: 15px;
  background: #111520;
}

.history {
  min-height: 18px;
  color: #737c91;
  font: 12px 'DM Mono', monospace;
}

.display {
  max-width: 100%;
  overflow-x: auto;
  color: #f6f5f5;
  font: 34px 'DM Mono', monospace;
  letter-spacing: -1.5px;
  white-space: nowrap;
  scrollbar-width: none;
}

/* Calculator Buttons */
.keypad {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
  margin-top: 16px;
}

.key {
  height: 57px;
  border: 1px solid #3b4154;
  border-radius: 13px;
  color: #e9eaf0;
  background: #30364a;
  box-shadow: 0 4px 0 #202536;
  font-size: 17px;
  font-weight: 700;
  cursor: pointer;
  transition: 0.12s;
}

.key:hover {
  background: #3d455c;
  border-color: #606a83;
}

.key:active {
  transform: translateY(3px);
  box-shadow: 0 1px 0 #202536;
}

.key.utility {
  color: #e7a094;
  background: #3a303d;
  border-color: #59414b;
  font-size: 13px;
}

.key.operator {
  color: #eaa193;
  background: #403342;
  border-color: #634953;
  font-size: 20px;
}

.key.equals {
  color: #171a24;
  background: #e69a8c;
  border-color: #e69a8c;
  box-shadow: 0 4px 0 #a65f5a;
  font-size: 21px;
}

.key.equals:hover {
  background: #f0ad9f;
}

.hint {
  margin: 17px 0 0;
  color: #777f93;
  text-align: center;
  font-size: 10px;
}

/* Footer */
footer {
  width: min(100%, 1050px);
  margin-top: auto;
  padding-top: 38px;
  position: relative;
  z-index: 1;
  text-align: center;
}

.footer-line {
  width: 42px;
  height: 2px;
  margin: 0 auto 15px;
  border-radius: 4px;
  background: #d9857d;
}

footer p {
  margin: 5px 0;
  color: #969daf;
  font-size: 11px;
}

footer strong {
  color: #e9a094;
  font-weight: 800;
}

.register {
  font-size: 10px;
}

.copyright {
  display: block;
  margin-top: 13px;
  color: #5e667a;
  font-size: 8px;
  letter-spacing: 2px;
}

/* Responsive Design */
@media (max-height: 760px) {
  .hero {
    margin: 27px 0 20px;
  }

  .key {
    height: 51px;
  }

  footer {
    padding-top: 22px;
  }
}

@media (max-width: 420px) {
  .page {
    padding-right: 16px;
    padding-left: 16px;
  }

  .calculator {
    padding: 16px;
  }

  .keypad {
    gap: 8px;
  }

  .key {
    height: 54px;
  }
}

```
### App.jsx:
```
import { useState } from 'react'
import { Delete, Calculator as CalculatorIcon, Sparkles } from 'lucide-react'

const keys = [
  { label: 'AC', type: 'utility' }, { label: 'DEL', type: 'utility' }, { label: '%', type: 'operator' }, { label: '÷', type: 'operator' },
  { label: '7' }, { label: '8' }, { label: '9' }, { label: '×', type: 'operator' },
  { label: '4' }, { label: '5' }, { label: '6' }, { label: '−', type: 'operator' },
  { label: '1' }, { label: '2' }, { label: '3' }, { label: '+', type: 'operator' },
  { label: '00' }, { label: '0' }, { label: '.' }, { label: '=', type: 'equals' },
]

function calculate(expression) {
  const clean = expression.replaceAll('×', '*').replaceAll('÷', '/').replaceAll('−', '-').replaceAll('%', '/100')
  if (!/^[0-9+*/().\-\s]+$/.test(clean)) return 'Error'
  try {
    const result = Function(`"use strict"; return (${clean})`)()
    if (!Number.isFinite(result)) return 'Error'
    return String(Number(result.toFixed(10)))
  } catch {
    return 'Error'
  }
}

export default function App() {
  const [display, setDisplay] = useState('0')
  const [history, setHistory] = useState('')
  const [justCalculated, setJustCalculated] = useState(false)

  function press(label) {
    if (label === 'AC') {
      setDisplay('0'); setHistory(''); setJustCalculated(false); return
    }
    if (label === 'DEL') {
      setDisplay(value => value.length <= 1 || value === 'Error' ? '0' : value.slice(0, -1))
      setJustCalculated(false); return
    }
    if (label === '=') {
      const result = calculate(display)
      setHistory(display + ' =')
      setDisplay(result)
      setJustCalculated(true)
      return
    }
    setDisplay(value => {
      if (value === 'Error' || justCalculated) {
        setJustCalculated(false)
        return ['+', '−', '×', '÷', '%'].includes(label) && value !== 'Error' ? value + label : label === '.' ? '0.' : label
      }
      if (value === '0' && label !== '.') return label
      if (label === '.' && value.split(/[+−×÷]/).at(-1).includes('.')) return value
      return value + label
    })
    setHistory('')
  }

  return (
    <main className="page">
      <div className="ambient ambient-one" />
      <div className="ambient ambient-two" />
      <header className="topbar">
        <div className="brand"><span className="brand-icon"><CalculatorIcon size={19} /></span><span>CALC<span className="brand-accent">ULUS</span></span></div>
        <span className="top-tag"><Sparkles size={13} /> SIMPLE & SMART</span>
      </header>

      <section className="hero">
        <p className="eyebrow">EVERYDAY MATHEMATICS</p>
        <h1>Simple <span>Calculator.</span></h1>
        <p className="subtitle">A clean space for quick calculations.</p>
      </section>

      <section className="calculator" aria-label="Calculator">
        <div className="calc-head"><span>STANDARD</span><span className="live-dot">● READY</span></div>
        <div className="screen">
          <div className="history">{history || ' '}</div>
          <div className="display" aria-live="polite">{display}</div>
        </div>
        <div className="keypad">
          {keys.map(({ label, type = 'number' }) => (
            <button
              key={label}
              className={`key ${type}`}
              onClick={() => press(label)}
              aria-label={label === 'DEL' ? 'Delete last digit' : label}
            >
              {label === 'DEL' ? <Delete size={19} /> : label}
            </button>
          ))}
        </div>
        <p className="hint">Tip: Use AC to reset your calculation</p>
      </section>

      <footer>
        <div className="footer-line" />
        <p>Designed & developed by <strong>AKASH G</strong></p>
        <p className="register">Register Number: <strong>212224100004</strong></p>
        <span className="copyright">REACT • HTML • CSS • JAVASCRIPT</span>
      </footer>
    </main>
  )
}

```
## OUTPUT

<img width="1440" height="900" alt="Screenshot 2026-11-27 at 2 52 17 PM" src="https://github.com/user-attachments/assets/d1345c16-8711-49a1-8a20-67511596fa10" />

<img width="1440" height="900" alt="Screenshot 2026-11-27 at 2 52 29 PM" src="https://github.com/user-attachments/assets/018f97cb-9843-40fd-986f-745855a348a1" />



## RESULT
The program for developing a simple calculator in React.js is executed successfully.
