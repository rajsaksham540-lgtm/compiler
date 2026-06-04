# 🇮🇳 हिंदी Python संकलक — Hindi Python Compiler

> Python code लिखें हिंदी keywords में — execute करें browser में!

---

## ✅ कैसे चलाएं (How to Run)

### तरीका 1 — सीधे Double-Click करें (सबसे आसान)

1. **ZIP extract करें** — `hindi-python-compiler.zip` पर right-click → "Extract All"
2. **`index.html`** फ़ाइल पर **double-click** करें
3. Browser में खुल जाएगा — बस!
4. ऊपर **▶ चलाएं** button दबाएं

> ⚠️ पहली बार इंटरनेट ज़रूरी है (Skulpt library load होती है)।  
> उसके बाद browser cache में आ जाती है।

---

### तरीका 2 — VS Code Live Server (Developers के लिए)

1. [VS Code](https://code.visualstudio.com/) install करें
2. Extension install करें: **Live Server** (Ritwick Dey)
3. `index.html` खोलें → नीचे "Go Live" click करें
4. Browser में `http://127.0.0.1:5500` खुल जाएगा

---

### तरीका 3 — Python का simple server

```bash
# Terminal/Command Prompt खोलें
cd hindi-python-compiler

# Python 3
python -m http.server 8080

# अब browser में जाएं:
# http://localhost:8080
```

---

## ⌨️ हिंदी Keywords (Keyword Reference)

| हिंदी          | Python    | उपयोग                        |
|----------------|-----------|-------------------------------|
| `प्रिंट`        | `print`   | कुछ print करना               |
| `अगर`           | `if`      | condition check               |
| `वरना`          | `else`    | otherwise                     |
| `वरना_अगर`      | `elif`    | else if                       |
| `के_लिए`        | `for`     | for loop                      |
| `जबकि`          | `while`   | while loop                    |
| `में`           | `in`      | in (loop/membership)          |
| `फंक्शन`        | `def`     | function define करना         |
| `वापस`          | `return`  | value return करना             |
| `वर्ग`          | `class`   | class बनाना                  |
| `आयात`          | `import`  | module import करना            |
| `से`            | `from`    | from (import के साथ)          |
| `श्रेणी`        | `range`   | number range                  |
| `लंबाई`         | `len`     | length निकालना               |
| `सूची`          | `list`    | list बनाना                   |
| `शब्दकोश`       | `dict`    | dictionary                    |
| `सच`            | `True`    | सही (boolean)                 |
| `झूठ`           | `False`   | गलत (boolean)                 |
| `कोई_नहीं`      | `None`    | null/None                     |
| `और`            | `and`     | logical AND                   |
| `या`            | `or`      | logical OR                    |
| `नहीं`          | `not`     | logical NOT                   |
| `पूर्णांक`      | `int`     | integer convert               |
| `दशमलव`         | `float`   | float convert                 |
| `स्ट्रिंग`      | `str`     | string convert                |
| `पास`           | `pass`    | खाला block                    |
| `तोड़`          | `break`   | loop तोड़ना                  |
| `जारी`          | `continue`| अगले iteration पर जाना       |
| `कोशिश`         | `try`     | try block                     |
| `पकड़`          | `except`  | exception पकड़ना             |
| `अंततः`         | `finally` | finally block                 |
| `वैश्विक`       | `global`  | global variable               |
| `लैम्बडा`       | `lambda`  | anonymous function            |
| `है`            | `is`      | identity check                |
| `है_नहीं`       | `is not`  | not identity check            |

---

## 📝 उदाहरण Programs

### 1. नमस्ते दुनिया
```
प्रिंट("नमस्ते दुनिया!")
```

### 2. For Loop
```
के_लिए i में श्रेणी(1, 6):
    प्रिंट("संख्या:", i)
```

### 3. अगर-वरना (If-Else)
```
संख्या = 42
अगर संख्या > 0:
    प्रिंट("सकारात्मक है")
वरना:
    प्रिंट("शून्य या नकारात्मक है")
```

### 4. फंक्शन (Function)
```
फंक्शन जोड़(a, b):
    वापस a + b

प्रिंट(जोड़(5, 3))
```

### 5. FizzBuzz
```
के_लिए i में श्रेणी(1, 21):
    अगर i % 15 == 0:
        प्रिंट("FizzBuzz")
    वरना_अगर i % 3 == 0:
        प्रिंट("Fizz")
    वरना_अगर i % 5 == 0:
        प्रिंट("Buzz")
    वरना:
        प्रिंट(i)
```

---

## ⚡ Shortcuts

| Shortcut           | काम                |
|--------------------|--------------------|
| `Ctrl + Enter`     | Code चलाएं (Run)   |
| Keyword पर Click  | Editor में insert   |

---

## 🛠️ Technical Details

- **Engine:** [Skulpt](https://skulpt.org/) — Python 3 in the browser (WebAssembly-free)
- **No server needed** — pure HTML + JavaScript
- **Internet:** पहली बार ज़रूरी है (CDN se Skulpt load होता है)
- **Supported:** सभी modern browsers (Chrome, Firefox, Edge, Safari)

---

## 📁 Files

```
hindi-python-compiler/
├── index.html     ← मुख्य file (यही चलाएं)
└── README.md      ← यह instructions file
```

---

Made with ❤️ for Hindi-speaking Python learners 🇮🇳
