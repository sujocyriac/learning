---
epoch: 1797507556372
mode: agent
backendId: claude
sessionId: "72c9c9b4-e38e-454a-ae1f-1015d10bfdf7"
topic: "SOLID violation: Liskov Substitution Principle"
model: '{"baseModelId":"default","effort":"low"}'
tags:
  - copilot-conversation
usage: '{"usedTokens":22287,"contextWindow":1000000,"inputTokens":399,"outputTokens":0,"cacheReadTokens":21888,"cacheWriteTokens":0,"updatedAt":1797507592708}'
---

**user**: What this means 3.6 SOLID violation
Point out which SOLID rule a subclass breaks and fix it. (Also: "explain Liskov Substitution Principle using React components.")
<!-- copilot-message {"notes":["Untitled 1.md"]} -->
[Timestamp: 2026/12/17 17:09:16]

**ai**: The attached note (`Untitled 1.md`) isn't saved to disk yet, so I don't have the specific code snippet for exercise 3.6. But the phrasing — *"which SOLID rule a subclass breaks"* — is the textbook signature of the **Liskov Substitution Principle (LSP)**, and the classic example is the **Square/Rectangle** problem. Let me explain that, then the fix, then LSP via React.

## Which rule a subclass breaks: LSP

LSP says: a subclass should be usable anywhere its parent is expected, **without the caller knowing or caring which one it got**, and without the subclass changing the parent's promised behavior.

> If `S` is a subtype of `T`, objects of type `T` may be replaced with objects of type `S` without altering any of the desirable properties of the program.

Subclasses break this when they **override a method to behave *differently* than the parent contract** — usually by throwing, doing nothing, or changing a return value in a way the parent didn't allow.

## The canonical violation: Square inherits Rectangle

```java
class Rectangle {
    protected int width, height;
    void setWidth(int w)  { width = w; }
    void setHeight(int h) { height = h; }
    int area() { return width * height; }
}

class Square extends Rectangle {
    @Override void setWidth(int w)  { width = w; height = w; }   // forces square
    @Override void setHeight(int h) { height = h; width = h; }
}
```

The bug: `Rectangle` promises width and height are **independent**. A caller can do:

```java
Rectangle r = new Square();
r.setWidth(5);
r.setHeight(3);
assert r.area() == 15;   // FAILS — Square gives 9
```

`Square` is *not* substitutable for `Rectangle` because it silently breaks the parent's `setWidth`/`setHeight` contract. It **is** a rectangle in geometry, but it's **not** one in *behavior*, and LSP cares about behavior, not "is-a" in the real world.

## The fix: don't inherit

Make them siblings under a shared abstraction that only promises what both honor — a read-only shape interface:

```java
interface Shape {
    int area();
}

class Rectangle implements Shape {
    private int width, height;
    void setWidth(int w)  { width = w; }
    void setHeight(int h) { height = h; }
    public int area() { return width * height; }
}

class Square implements Shape {
    private int side;
    void setSide(int s) { side = s; }
    public int area() { return side * side; }
}
```

Now neither type can be passed where the other's setters are expected, so the violation is impossible. **Rule of thumb:** if a subclass overrides a method and weakens its postcondition, throws `UnsupportedOperationException`, or returns `null`/does nothing where the parent promised a result — it's an LSP break. Prefer composition or a narrower interface over a forced inheritance.

---

## LSP explained with React components

In React the same idea maps cleanly onto **component contracts = props + rendered behavior**.

**The violation** — a "special" variant that drops or reinterprets a prop:

```jsx
function Button({ label, onClick }) {
  return <button onClick={onClick}>{label}</button>;
}

function GhostButton({ label, onClick }) {
  // Breaks the contract: silently ignores onClick, drops the click behavior
  return <button className="ghost" disabled>{label}</button>;
}
```

`GhostButton` looks like a `Button` and accepts the same props, but it **doesn't honor `onClick`** — a caller swapping `GhostButton` in where `Button` was expected gets a dead button. That's an LSP violation: the subtype changed the parent's promised behavior.

**The fix** — keep the contract the same; vary only what's meant to vary (styling), and never remove behavior:

```jsx
function Button({ label, onClick, variant = "solid" }) {
  const className = variant === "ghost" ? "ghost" : "solid";
  return <button className={className} onClick={onClick}>{label}</button>;
}

// Both are substitutable — same props, same click behavior, only style differs
<Button label="Save" onClick={save} />
<Button label="Cancel" onClick={cancel} variant="ghost" />
```

**React-specific LSP rules of thumb:**

- **A component that takes a `label`/`value`/`onClick` prop must use it** — not ignore it, not repurpose it. Dropping or redefining a prop's meaning breaks substitutability.
- **Don't narrow with `if` + throw** for some prop combinations while the generic parent accepts them all.
- **Keep prop *types* compatible**: a child that widens a prop is fine (contravariant); a child that *narrows* what it accepts (e.g., `value: number` → `value: 1|2|3`) is an LSP risk.
- **Hooks must preserve behavior too**: a "special" version of a component that skips an effect or memoization the parent relied on is the same kind of break.
- The clean React equivalent of the `Square`/`Rectangle` fix is a **union of variants** (one component, `variant` prop) or **composition** (a shared base + injected renderer), rather than a subclass/child that guts a parent's behavior.

---

Want me to save this explanation as a note in your vault (e.g., under `Interview Preparation/`), or paste the actual 3.6 code so I can point out the exact violation in *your* snippet?
<!-- copilot-message {"tools":["Read (read): Untitled 1.md","Glob (read)"]} -->
[Timestamp: 2026/12/17 17:09:16]