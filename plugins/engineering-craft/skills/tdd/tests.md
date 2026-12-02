# Good and Bad Tests

## Good Tests

**Integration-style at the public seam**: Test observable behavior through real module interfaces, not mocks of internal parts.

```python
# Python (pytest) — GOOD: Tests observable behavior through public interface
def test_register_match_result_updates_standings():
    tournament = create_tournament(players=["ana", "bruno"])
    result = tournament.record_match(white="ana", black="bruno", outcome="1-0")
    assert result.accepted is True
    assert tournament.leaderboard()[0].player == "ana"
```

```typescript
// TypeScript — GOOD: Tests observable behavior
test("user can checkout with valid cart", async () => {
  const cart = createCart();
  cart.add(product);
  const result = await checkout(cart, paymentMethod);
  expect(result.status).toBe("confirmed");
});
```

Characteristics:
- Tests behavior users or callers actually care about
- Exercises the public interface only
- Survives internal refactors
- Describes **WHAT**, not **HOW**
- Focused on one logical behavioral outcome per test

## Bad Tests

**Implementation-detail tests**: Coupled to internal structure.

```typescript
// BAD: Coupled to internal collaborator call signature
test("checkout calls paymentService.process", async () => {
  const mockPayment = jest.mock(paymentService);
  await checkout(cart, payment);
  expect(mockPayment.process).toHaveBeenCalledWith(cart.total);
});
```

Red flags:
- Mocking internal collaborators that you own
- Testing private functions/methods (`_helper`) directly
- Asserting on internal call counts or call order
- Test breaks during refactoring when external behavior is unchanged
- Bypassing the module interface to query raw storage when the interface itself exposes retrieval

**Tautological tests**: Expected value restates the implementation, so the test passes by construction.

```python
# BAD: Recomputes expected value using the same logic
def test_calculate_total_sums_items():
    items = [{"price": 10}, {"price": 5}]
    expected = sum(i["price"] for i in items)
    assert calculate_total(items) == expected

# GOOD: Independent known literal
def test_calculate_total_sums_items():
    assert calculate_total([{"price": 10}, {"price": 5}]) == 15
```
