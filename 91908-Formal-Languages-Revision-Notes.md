# AS91908: Formal Languages Revision Notes

Welcome to the **Formal Languages** revision guide for **NZQA NCEA Level 3 (91908)**. These notes are aligned with the 2026 Assessment Specifications and based on the [Computer Science Field Guide (CSFG)](https://www.csfieldguide.org.nz/en/chapters/formal-languages/).

---

## 1. What is a Formal Language?

A **formal language** is a set of strings composed of symbols from a predefined **alphabet** ($\Sigma$) that strictly follows a precise set of structural rules (syntax/grammar).

* **Formal vs. Natural Languages:** Unlike human languages (English, Te Reo Māori), formal languages are completely **unambiguous**. A string either strictly belongs to the language (is valid) or does not.
* **Core Application:** Defining programming language syntax, web forms validation (emails, phone numbers), file formats (HTML, JSON), and designing computer compilers/interpreters.

---

## 2. Regular Expressions (RegEx) & Pattern Matching

A **Regular Expression** defines a search pattern to match and validate strings sequentially.

### Essential Syntax Elements
* **Literal Characters:** Match exact symbols (e.g., `cat` matches "cat").
* **Character Classes `[...]`:** Match any single character inside brackets (e.g., `[a-z]`, `[0-9]`).
* **Quantifiers:**
  * `*` (Kleene Star): Zero or more occurrences.
  * `+`: One or more occurrences.
  * `?`: Zero or one occurrence (optional).
* **Anchors:** `^` (start of string), `$` (end of string).
* **Grouping & Alternation:** `(a|b)` matches either `a` or `b`.

### Practical Use Cases
* **Data Validation:** Checking that input matches a valid email address, phone number, or date format before saving to a database.
* **Search & Lexical Analysis:** Finding keywords, identifiers, and token boundaries in code files.

---

## 3. Finite-State Automata (FSA)

A **Finite-State Automaton (FSA)** is a theoretical machine with a finite number of states that processes an input string symbol-by-symbol to accept or reject it. 

### Key Components
1. **States ($Q$):** Represented as circles.
2. **Start State ($q_0$):** Indicated by an incoming unlabelled arrow.
3. **Accepting/Final States ($F$):** Indicated by double-bordered circles.
4. **Transitions ($\delta$):** Directed arrows labelled with input symbols specifying the state change.


```

```
   ┌───┐   a    ╔═══╗

```

───► │ 1 │ ─────► ║ 2 ║
└───┘        ╚═══╝
▲   │          │
│ b │          │ b
└───┘          ▼
┌───┐
│ 3 │
└───┘

```

* **Equivalence:** Every Regular Expression has an equivalent Deterministic Finite Automaton (DFA), and vice versa.
* **Limitations of FSAs:** FSAs have no external memory. They **cannot count** or process recursively nested structures (e.g., checking if arbitrary numbers of parentheses are balanced like `(((...)))`).

---

## 4. Context-Free Grammars (CFGs) & Parsing

To handle recursive, nested language structures, we use **Context-Free Grammars (CFGs)**.

### Components of a CFG
* **Terminals:** Atomic symbols that appear in the final strings (e.g., `+`, `*`, `0`, `1`, `if`).
* **Non-Terminals:** Variables replaced by other symbols according to rules (e.g., `<Expr>`, `<Statement>`).
* **Production Rules:** Rules defining how non-terminals expand (e.g., `<Expr> ::= <Expr> + <Expr> | number`).
* **Start Symbol:** The initial non-terminal from which derivations begin.

### Parsing & Syntax Trees
* **Parsing:** The process of analyzing a string against a CFG to determine its structural hierarchy.
* **Parse Tree / Concrete Syntax Tree:** A visual tree representation demonstrating how non-terminals expand down to terminal leaves.


```

```
      <Expr>
     /   |  \

```

    +   
|             |
number(3)     number(5)

```

---

## 5. Compilers, Lexing, & The Language Hierarchy

Translating high-level source code into machine code relies directly on formal languages at each stage of a compiler:


```

Source Code ──► [ Lexical Analysis (Lexer) ] ──► Tokens ──► [ Syntax Analysis (Parser) ] ──► Abstract Syntax Tree
(Uses RegEx / FSAs)                          (Uses CFG / Pushdown Automata)

```

1. **Lexical Analysis (Lexing):** Reads raw character streams and groups them into meaningful tokens (keywords, numbers, operators) using **Regular Expressions** and **FSAs**.
2. **Syntax Analysis (Parsing):** Takes tokens and builds a syntax tree according to a **Context-Free Grammar**.

### Computational Complexity & The Chomsky Hierarchy

| Language Class | Machine / Automaton Required | Can Process | Examples |
| :--- | :--- | :--- | :--- |
| **Regular Languages** | Finite-State Automata (FSA) | Sequential patterns, simple tokens | RegEx, Email rules, HTML tags |
| **Context-Free Languages** | Pushdown Automata (PDA - FSA + Stack) | Nested brackets, mathematical expressions | Programming syntax (Python, C++), HTML/XML structures |
| **Context-Sensitive / Unrestricted** | Turing Machine | Arbitrary computations | Complete computational systems |

* **Computational Limit:** Increased expressiveness requires higher computational complexity to parse. While regular languages are fast $O(n)$ to parse, general unrestricted languages can be undecidable or intractable.

---

## 6. Overlap with Artificial Intelligence & Natural Languages

* **Natural Language Processing (NLP):** Human languages (like English) do not fit strictly into Context-Free Grammars due to context dependencies, slang, and semantic ambiguity.
* **AI Parser Assistance:** Modern AI tools use probabilistic models and deep neural networks alongside traditional formal grammars to interpret and translate natural language queries.

---

## 7. Video Resources & Interactive Demos

* [CS Field Guide: Formal Languages Chapter](https://www.csfieldguide.org.nz/en/chapters/formal-languages/)
* [YouTube: RegEx in 100 Seconds (Fireship)](https://www.youtube.com/watch?v=sXQxhojSdZM)
* [YouTube: State Machines & FSAs Explained (Computerphile)](https://www.youtube.com/watch?v=vhnPtzGSoe0)
* [YouTube: Context Free Grammars & Parsing (Computerphile)](https://www.youtube.com/watch?v=5_kI4at3p24)
* [Interactive Demo: CSFG FSA Builder & RegEx Tester](https://www.csfieldguide.org.nz/en/chapters/formal-languages/#finite-state-automata)

```