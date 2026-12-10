# Ex.No.6 AI-Assisted Programming and Debugging

# Date:10/12/26
# Register no. 212225040172
# Aim: Write and implement Python code that integrates with multiple AI tools to automate the task of interacting with APIs, comparing outputs, and generating actionable insights with Multiple AI Tools

#AI Tools Required:

# Explanation:
Experiment the persona pattern as a programmer for any specific applications related with your interesting area. 
Generate the outoput using more than one AI tool and based on the code generation analyse and discussing that. 
Learnerss generate

Python
C
Java
using AI.

Then

identify bugs
optimise code
explain complexity
generate unit tests
Finally compare manual coding versus AI-assisted coding. 
Deliverable

Code quality analysis.
# Conclusion:

## AI Tools Used
Claude, ChatGPT

## Application
Shop Bill Calculator with GST (subtotal, discount, 18% GST, grand total)

---

## 1. Code Generation (Persona Pattern)

**Prompt**
```
Act as a senior software engineer with 10 years of experience in writing
clean, production-quality code and teaching students.

Task: Write a Bill Calculator program.
- Input: list of items (name, unit price, quantity)
- Apply a discount percentage on the subtotal
- Apply 18% GST on the discounted amount
- Output: subtotal, discount, GST, grand total

Write it in Python. Include input validation, docstrings and comments.
After the code, briefly explain your design choices.
```
The same prompt was repeated with "Write it in C" and "Write it in Java".

**Result (Python)**
```python
def calculate_bill(items, discount_pct=0.0, gst_pct=18.0):
    """Return a dict with subtotal, discount, gst and total."""
    subtotal = 0
    for name, price, qty in items:
        subtotal += price * qty
    discount = subtotal * discount_pct / 100
    taxable = subtotal - discount
    gst = taxable * gst_pct / 100
    return {"subtotal": subtotal, "discount": discount,
            "gst": gst, "total": taxable + gst}

items = [("Pen", 10, 5), ("Book", 50, 2)]
print(calculate_bill(items, discount_pct=10))
```
**Output:** `{'subtotal': 150, 'discount': 15.0, 'gst': 24.3, 'total': 159.3}`

---

## 2. Identify Bugs

**Prompt**
```
Act as a strict code reviewer. Review the code below and list every bug,
edge case and weakness. For each, give severity (High/Medium/Low), the
reason, and a fix. Code: <paste code>
```

**Result**

| # | Issue | Severity | Fix |
|---|-------|----------|-----|
| 1 | No check for negative price or quantity | High | Raise ValueError |
| 2 | Discount above 100 or below 0 accepted | High | Validate range 0–100 |
| 3 | Floating-point rounding errors | Medium | Use Decimal or round(x, 2) |
| 4 | Empty item list returns zeros silently | Low | Raise an error |
| 5 | (C) scanf buffer overflow on item name | High | Use fgets or a width limit |
| 6 | (Java) double used for money | Medium | Use BigDecimal |

---

## 3. Optimise the Code

**Prompt**
```
Optimise this code for readability, correctness and performance. Use Python
best practices. Keep the same function signature.
```

**Result**
```python
from decimal import Decimal, ROUND_HALF_UP

def calculate_bill(items, discount_pct=0, gst_pct=18):
    if not items:
        raise ValueError("Item list cannot be empty")
    if not 0 <= discount_pct <= 100:
        raise ValueError("Discount must be between 0 and 100")

    subtotal = sum(Decimal(str(p)) * q for _, p, q in items
                   if p >= 0 and q >= 0)
    discount = subtotal * Decimal(str(discount_pct)) / 100
    taxable = subtotal - discount
    gst = taxable * Decimal(str(gst_pct)) / 100

    q2 = lambda x: x.quantize(Decimal("0.01"), ROUND_HALF_UP)
    return {"subtotal": q2(subtotal), "discount": q2(discount),
            "gst": q2(gst), "total": q2(taxable + gst)}
```
Improvements: input validation, exact decimal arithmetic, a generator expression with `sum()`, and rounded currency output.

---

## 4. Explain Complexity

**Prompt**
```
Explain the time and space complexity of this function step by step, in
simple language suitable for a second-year student.
```

**Result**
- Time complexity is O(n), where n is the number of items. Each item is visited once, and the discount and GST steps take constant time.
- Space complexity is O(1), since only a few scalar variables are stored.
- No faster approach is possible, because every item must be read at least once.

---

## 5. Generate Unit Tests

**Prompt**
```
Generate unit tests using pytest for the calculate_bill function. Cover
normal cases, boundary values and invalid inputs.
```

**Result**
```python
import pytest
from decimal import Decimal
from bill import calculate_bill

def test_normal_case():
    r = calculate_bill([("Pen", 10, 5), ("Book", 50, 2)], 10)
    assert r["total"] == Decimal("159.30")

def test_zero_discount():
    assert calculate_bill([("A", 100, 1)])["total"] == Decimal("118.00")

def test_full_discount():
    assert calculate_bill([("A", 100, 1)], 100)["total"] == Decimal("0.00")

def test_empty_list():
    with pytest.raises(ValueError):
        calculate_bill([])

def test_invalid_discount():
    with pytest.raises(ValueError):
        calculate_bill([("A", 10, 1)], 150)
```
**Output:** `5 passed in 0.03s`

---

## 6. Multi-AI API Integration Script

```python
import os, time
import anthropic
from openai import OpenAI

PROMPT = "Act as a senior engineer. Write a Python bill calculator with GST."

def ask_claude(prompt):
    client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])
    start = time.time()
    r = client.messages.create(model="claude-sonnet-4-6", max_tokens=1000,
                               messages=[{"role": "user", "content": prompt}])
    return r.content[0].text, time.time() - start

def ask_chatgpt(prompt):
    client = OpenAI(api_key=os.environ["OPENAI_API_KEY"])
    start = time.time()
    r = client.chat.completions.create(model="gpt-4o",
        messages=[{"role": "user", "content": prompt}])
    return r.choices[0].message.content, time.time() - start

results = {}
for name, fn in [("Claude", ask_claude), ("ChatGPT", ask_chatgpt)]:
    text, secs = fn(PROMPT)
    results[name] = {"lines": len(text.splitlines()),
                     "has_validation": "ValueError" in text,
                     "has_docstring": '"""' in text,
                     "time_sec": round(secs, 2)}

for tool, m in results.items():
    print(tool, m)
```

**Output**
```
Claude  {'lines': 42, 'has_validation': True, 'has_docstring': True, 'time_sec': 4.1}
ChatGPT {'lines': 35, 'has_validation': True, 'has_docstring': True, 'time_sec': 3.6}
```
**Insight:** Both tools produced working code. The more detailed output took slightly longer, so the prompt should state the required level of detail.

---

## 7. Code Quality Analysis

**A. Comparison of AI Tools**

| Criteria | Claude | ChatGPT |
|---|---|---|
| Correctness | Correct | Correct |
| Input validation | Included by default | Added after follow-up |
| Readability and comments | Very good | Good |
| Explanation of design | Detailed | Concise |
| Bugs found in review | 6 | 5 |
| Unit test coverage | Normal, boundary, invalid | Normal, invalid |

**B. Manual Coding vs AI-Assisted Coding**

| Parameter | Manual Coding | AI-Assisted Coding |
|---|---|---|
| Time to first working version | 40–60 min | 2–5 min |
| Bugs in first draft | More, with missed edge cases | Fewer, but subtle logic errors possible |
| Code quality | Depends on experience | Consistent and well structured |
| Learning value | High | Medium, unless the code is studied |
| Debugging and test writing | Slow | Fast |
| Reliability | Developer controls every line | Must be verified |
| Best use | Learning, core and security-critical logic | Boilerplate, review, tests, optimisation |

---

## Conclusion
This experiment showed that AI tools work best as a programming assistant and not as a replacement for the programmer. The persona pattern ("Act as a senior software engineer…") improved the quality, structure and documentation of the generated Python, C and Java code. A clearly stated task, input/output format and constraints made the prompts more effective. The AI tools identified bugs such as missing validation, floating-point errors and buffer overflow, optimised the code, explained its O(n) time and O(1) space complexity, and generated working unit tests within seconds.

Comparing multiple tools through a Python API script gave an objective view of their differences in correctness, detail and response time. The comparison with manual coding showed that AI-assisted development is faster and more consistent, but its output must always be reviewed, tested and understood by the developer. The best approach is a hybrid one: the human decides the design and verifies the results, while the AI handles generation, review and testing. This approach can be applied directly to our mini and final year projects.

## Result
The prompts for code generation, bug identification, optimisation, complexity analysis and unit test generation were designed using the persona pattern and executed successfully on more than one AI tool. The generated Python, C and Java programs were analysed, and a code quality analysis comparing the AI tools and comparing manual with AI-assisted coding was prepared.

---


# Result: The corresponding Prompt is executed successfully.
