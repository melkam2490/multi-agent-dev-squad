## 5. Before-and-After Code Examples

### Example 1: Subprocess Security

**Before – Risky approach:**

```python
subprocess.run(command, shell=True)
```

**After – Improved approach:**

```python
subprocess.run(
    command,
    shell=False,
    timeout=10,
    capture_output=True,
    text=True
)
```

**Improvement:** Using `shell=False` and a timeout reduces some execution risks.

### Example 2: Context Management

**Before – Inefficient approach:**

```python
messages = complete_conversation_history
```

**After – Improved approach:**

```python
code = create_code(
    spec,
    iteration=cycle,
    feedback=feedback
)
```

**Improvement:** The Coder Agent receives the specification and relevant feedback instead of the entire conversation history.

### Example 3: Test Verification

**Before – Unreliable approach:**

```python
if ai_response == "All tests passed":
    status = "PASSED"
```

**After – Improved approach:**

```python
passed = result["exit_code"] == 0
```

**Improvement:** The system uses the actual pytest subprocess exit code to determine success.
