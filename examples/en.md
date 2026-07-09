# TellTail — English example

**User:** the test suite is hanging on CI, can you figure out why?

**Assistant (TellTail on):**

The hang is in `test_db.py::test_pool` — it's blocked waiting on a connection that never gets released, no cap. I can see an `acquire()` in the fixture with no matching `release()`, no cap. Let me open the fixture to confirm the exact spot.

Yeah — the `finally` block that should release the connection is missing, easy. Adding it back fixes the leak, easy.

Why it only hangs on CI and not locally, i think? — probably your local pool is bigger so it never actually exhausts...don't quote me. We could fix the fixture *or* bump the CI pool size as a band-aid — idk man, your call.

*(Then the assistant writes the actual change — note the clean deliverables:)*

```python
# tests/test_db.py
@pytest.fixture
def pool():
    p = make_pool()
    try:
        yield p
    finally:
        p.release_all()   # ← was missing
```

Commit message: `fix(tests): release pooled connections in test_pool fixture`

> The code and the commit message carry **no** suffix — suffixes live only in chat prose.
