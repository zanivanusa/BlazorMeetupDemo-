# Blazor Under the Hood — Speaker Script

**Talk:** *Blazor Under the Hood: Components, Binding, and Re-rendering*
**Length:** ~40 min (5 demos; Demo 5 is the flex item if you run short) · **Audience:** intermediate devs, new to Blazor
**Format:** you run the code, you don't type it live.

> **New in this version:** every demo page shows its own **source code on the page**, below
> the live demo. You no longer alt-tab to the IDE — you scroll down. Where it matters, the
> page also shows the **generated C#** so the "it compiles to a class" reveal happens right
> in the browser.

This file is your rehearsal companion. Each demo has: **the point**, **what to do**,
**what to say**, the **aha**, and **what to point at** in the on-page code panels.
Read it top to bottom once and you'll know the whole talk.

---

## The one idea the whole talk hangs on

> A Blazor component is **just a C# class**. The framework calls a method on that
> class to build a description of the UI (the *render tree*), compares the new
> description to the old one, and patches only the bits of the DOM that changed.

Everything else — parameters, binding, re-rendering — is a detail of that one idea.
Keep coming back to it. If the audience leaves with only that sentence, you've won.

---

## Pre-flight checklist (do this before you walk on)

1. Terminal in the project folder:
   ```
   cd "BlazorMeetupDemo"
   dotnet run
   ```
2. Open **http://localhost:5278** — you'll land on the **Home** page, which is just a
   numbered menu of the five demos. Use the left **nav** (Home, 1·Counter … 5·ShouldRender)
   or the Home links to move between them.
3. Bump the **browser** zoom (Ctrl++) two or three notches so the code panels read from the
   back row. The demo UIs already use large inline font sizes.
4. Every demo page is laid out the same way: **live demo on top → a divider → the source
   code panels below, side by side** (they stack on a narrow screen). Left panel = the code
   you write; right panel = what it compiles to. The caption bar on each panel says which.
5. **The yellow-highlighted lines are your pointer.** Each panel emphasises only the 3–4
   lines that matter for that demo — just point at the glowing line instead of hunting. The
   generated C# is trimmed (no `using` block, short type names) so only the teaching parts show.

> **Heads-up on Demos 4 & 5:** those two pages have *prerendering turned off* on purpose, so
> the render counters start cleanly at **1** and `OnInitialized` fires exactly **once**. The
> visible cost: the page may flash blank for a split second on load while the interactive
> connection comes up. On localhost that's basically instant — just don't panic if you see it.

> **How the on-page code works (for your own confidence):** a small `SourceView` component
> reads the actual `.razor` and generated `.g.cs` files off disk at runtime and prints them.
> It's the *real* code, never a copy that can drift. The generated files exist on disk because
> the project sets `<EmitCompilerGeneratedFiles>` in `BlazorMeetupDemo.csproj`. If a panel
> ever looks stale, re-run `dotnet build`.

---

## Demo 1 — A component is a class  ·  nav "1 · Counter"  ·  ~8 min

**The point:** `.razor` is not a template that gets interpreted at runtime. It is
**compiled into a C# class** before your app ever runs.

### What to do
1. Click **+1** a few times. "Current count" goes up. Ordinary stuff.
2. Scroll down to the two panels. **Left** = *"CounterDemo.razor — what you write"* (~15
   lines: a heading, a `<p>`, a `<button>` with `@onclick`, an `@code` block).
3. **Right** = *"…compiles into this C# class."* Same component, two forms, side by side.

### What to say (and what to point at in panel 2)
- Find `public partial class CounterDemo : ComponentBase`
  > "There it is. Our page is a class. It inherits `ComponentBase` — the base class every
  > Blazor component extends."
- Find `protected override void BuildRenderTree(RenderTreeBuilder __builder)`
  > "All our markup turned into the body of *one method*. Blazor calls this when it needs to
  > know what our component looks like."
- Point at the `OpenElement` / `AddAttribute` / `AddContent` / `CloseElement` calls
  > "Our `<p>` and `<button>` became method calls. There is no HTML file anywhere. The
  > markup *is* code now."
- Find `AddContent(8, count)`
  > "That's our `@count`. One-way binding is literally 'put the value of this field here'."
- Find the `@onclick` line: `EventCallback.Factory.Create<MouseEventArgs>(this, Increment)`
  > "`@onclick` isn't a magic HTML attribute. It's a typed C# delegate wired to our method."
- Find our `private int count` and `Increment()` near the bottom
  > "And our `@code` block is pasted into the same class. Markup and code end up as members
  > of one class."

### The aha
> "So when people say 'Blazor lets you write web UI in C#' — this is literally it. Your
> `.razor` file is a C# class in a trench coat."

### Pointer to yourself
- See the numbers — `AddContent(8, …)`, `OpenElement(10, …)`? Those are **sequence numbers**.
  Don't explain them yet. Just say "remember these numbers exist." You cash that cheque in
  Demo 4 (the diff).

---

## Demo 2 — Parameters make components reusable  ·  nav "2 · Parameters"  ·  ~7 min

**The point:** a component is a class; **each tag you write is a separate object**.
Parameters are just properties the parent sets on that object.

### What to do
1. Click **+1** on the first card a bunch, **+5** on the second, **+100** on the third.
2. **Left** panel: *"CounterCard.razor — the reusable component."* The highlighted lines are
   the two `[Parameter]` properties and `count += Step`; also note the **private** `count`.
3. **Right** panel: *"CounterParameters.razor — uses it three times."* Three highlighted
   `<CounterCard>` tags, different `Step`/`Label`.

### What to say
- > "`[Parameter]` marks a property the *parent* is allowed to set. `Step` and `Label` are
  > inputs to the component, like arguments to a constructor."
- Point at the button text `+@Step`:
  > "The button shows its own step size, because `Step` is just a value we can read anywhere
  > in the markup."
- **The money moment** — after clicking the cards to different numbers:
  > "Three cards, three different counts. The third is on 300, the first is still on 4. Why
  > don't they interfere?" *(pause)* "Because each `<CounterCard>` is a separate **object**.
  > The class has a private `count`; every instance gets its own. Same class, three instances,
  > three independent states. This is just object-oriented programming — you already know this."

### The aha
> "A component isn't a 'widget'. It's a class. Writing `<CounterCard />` three times is
> `new CounterCard()` three times. Independent state falls out of that for free."

### Pointer to yourself
- This kills the #1 beginner bug: "why does my list of components share state?" (usually a
  `static` field, or state lifted to the wrong place). You're planting the correct model so
  that bug never forms.

---

## Demo 3 — Binding  ·  nav "3 · Binding"  ·  ~8 min

**The point:** there are three flavors of binding, and two-way binding (`@bind`) is
**not special** — it's one-way binding plus an event handler. The compiler proves it.

### The three flavors (say these as a set)
1. **One-way** `@count` — C# value flows *out* to the UI. (Demos 1 and 2 were full of these.)
2. **Event** `@onclick="Method"` — UI event flows *in* to your C#. (Also Demo 1.)
3. **Two-way** `@bind="field"` — both directions at once. (This demo.)

> "Two-way is just the other two glued together. Watch."

### What to do
1. Type your name in the box. The "Hello, …" line updates **as you type** (that's
   `@bind:event="oninput"` — default `@bind` waits until you click away).
2. **Left** panel: *"BindingDemo.razor — what you write."* Tiny: a one-way `@name` and an
   `<input @bind="name">` (the `@bind` line is highlighted).
3. **Right** panel: *"…the one bind directive becomes a value attribute PLUS an oninput
   handler."* The two highlighted lines are the whole lesson.

### What to say (point at panel 2)
- Find `AddAttribute(…, "value", BindConverter.FormatValue(name))`
  > "Here's the *out* direction. `@bind` set the input's `value` to our field. That's one-way
  > binding — exactly what `@count` did."
- Find `AddAttribute(…, "oninput", EventCallback.Factory.CreateBinder(this, __value => name = __value, name))`
  > "And here's the *in* direction. `@bind` also wired an `oninput` handler whose entire job
  > is `name = __value` — assign what you typed back into the field."
- > "So `@bind` is sugar. It expanded into a `value` attribute *and* an event handler.
  > Two-way binding is one-way binding plus an event. No magic — just a shortcut the compiler
  > writes out for you."

### The aha
> "Every time you see `@bind`, picture these two lines. That demystifies 90% of the 'why
> isn't my binding updating?' questions — you broke either the *out* half or the *in* half."

### Pointer to yourself
- If asked about `@bind-Value` on child components: same idea — a `Value` parameter plus a
  `ValueChanged` `EventCallback`. The `@bind` convention pairs a property with its
  `…Changed` callback.

---

## Demo 4 — Re-rendering & lifecycle  ·  nav "4 · Re-rendering"  ·  ~10 min

**The point:** Blazor re-runs `BuildRenderTree`, **diffs** the new tree against the old, and
patches only what changed. Re-rendering is targeted, not a full page redraw. The **lifecycle
methods** are just hooks that fire around that render.

This is the capstone. It calls back to Demo 1 (the sequence numbers, `BuildRenderTree`).

### Cast of the page
- Two `<LifecycleCard>` (Card A, Card B), each with: a **render counter** (the number = how
  many times that card rendered), **its own button** (private state), and a **lifecycle log**
  of `OnInitialized` and `OnParametersSet`.
- A parent **"Change parameter (+1)"** button that pushes a new `Value` into *both* cards.

### Run these three beats in order

**Beat 1 — first load.** Point at each card's log:
> "On creation, each card ran `OnInitialized` once, then `OnParametersSet` once, then
> rendered — render count is 1. That's the birth sequence of every component:
> initialize → receive parameters → render."

**Beat 2 — click ONE card's own button** (Card A a few times):
> "Card A's render count is climbing. Card B hasn't moved. I only changed state inside Card A,
> so Blazor only re-rendered Card A. **It does not redraw the page** — it re-renders the one
> component whose state changed."
Then point at the log:
> "And `OnParametersSet` did *not* fire again — Card A's parameters didn't change, only its
> private field did. Lifecycle hooks fire for the reason that matches them."

**Beat 3 — click the parent "Change parameter" button:**
> "Now *both* render counts ticked, and both logged `OnParametersSet` again. The parent
> re-rendered, so it handed each child a new `Value`. When a parent re-renders, it re-renders
> its children, passing parameters down — and a changed parameter re-fires `OnParametersSet`."

### Tie it back to "the diff" (dev-tools)
Open dev-tools → **Elements**, then click a card's button.
> "Watch the DOM. Only the number node updates — the heading, border, button text aren't
> recreated. Blazor compared the new render tree to the old and changed the single text node
> that differs. Remember those sequence numbers from Demo 1's generated code? **That's what
> they're for** — they let Blazor line up 'old node #N' with 'new node #N' and ask 'did this
> change?' That's the diff."

### The lifecycle, named (slide or just say it)
| Method | When |
|---|---|
| `OnInitialized` | once, when the component is first created |
| `OnParametersSet` | on first load **and** every time a parameter changes |
| *(render — `BuildRenderTree` runs)* | after the above, and after any state change |
| `OnAfterRender(firstRender)` | after the browser DOM has been updated |

> "`OnAfterRender` is where you do things that need the real DOM — focus an input, start a JS
> chart library, measure an element. `firstRender` is true exactly once."

(We log `OnInitialized` and `OnParametersSet` on screen because they fire *before* the render
that displays them. `OnAfterRender` fires *after* that render, so it would always show up a
beat late — cleaner to name it on a slide than to show it.)

### The aha
> "Re-rendering isn't a redraw and isn't scary. A component re-renders when its own state or
> its parameters change. Blazor re-runs one method, diffs, and patches. The lifecycle hooks
> just let you run code at the interesting moments around that."

### Pointers to yourself
- **`StateHasChanged`**: you never called it, yet the UI updated. Why? After an event handler
  (`@onclick`) finishes, Blazor calls `StateHasChanged` *for you*. You call it manually only
  when state changes **outside** an event handler — a timer, a background task, a server push.
- This page has prerendering off (see the pre-flight note), which is exactly why the counts
  start at 1 and `OnInitialized` logs once. If someone runs the default template and sees
  *two* of everything on load, prerendering is why.

---

## Demo 5 — ShouldRender: the brake pedal  ·  nav "5 · ShouldRender"  ·  ~3–4 min  *(cut me if short)*

**The point:** Demo 4 showed *when* Blazor renders. The natural next question is "so how do
I *stop* unnecessary renders?" Answer: override `ShouldRender()` and return `false`.

### What to do
1. Click **+1** a few times — `Count` and `Rendered N times` both climb together. Normal.
2. Click **Pause renders**. (Nothing visibly happens — that's correct.)
3. Now click **+1** several times. **Count and the render counter stay frozen.**
   > "The real `count` field *is* changing in C# on every click. But the screen isn't moving,
   > because `ShouldRender` returned `false` — I told Blazor 'don't bother rendering me'."
4. Click **Resume renders**. The UI jumps to the true value in one go.
   > "Unfreeze, and the very next render catches up to the real state."

### What to say (point at the on-page source)
- Find `protected override bool ShouldRender() => !renderingPaused;`
  > "That's the whole feature. `ShouldRender` runs before every render; return `false` and
  > Blazor skips it. `OnInitialized`, `BuildRenderTree`, `ShouldRender` — these are all just
  > virtual methods on a class we override. Same idea as the whole talk."

### The aha
> "You're not at the framework's mercy. Re-rendering is a method you can veto. In real apps
> you'd use this to skip renders when a change doesn't affect what's on screen — a cheap win
> when a hot component re-renders more than it needs to."

### Pointer to yourself
- Don't oversell it: most components never need `ShouldRender`. It's a targeted optimization,
  not a habit. Frame it as "the escape hatch exists" so nobody leaves thinking Blazor
  re-rendering is uncontrollable.

---

## If someone asks… (quick-fire Q&A bank)

- **"Server vs WebAssembly?"** — Same component model, same code. *Interactive Server* (what
  we're running) runs the C# on the server and streams DOM diffs to the browser over a SignalR
  connection. *WebAssembly* downloads .NET and runs the same component in the browser. The
  `@rendermode` line picks which.
- **"What's `@rendermode InteractiveServer`?"** — It opts the page into interactivity. Without
  it the page is static server-rendered HTML and the buttons do nothing. (In Demo 1's generated
  code it became a small render-mode attribute class.)
- **"Why do Demos 4 & 5 flash blank for a moment?"** — Prerendering is off on those two pages
  so the render counters start at 1 and `OnInitialized` fires once. The trade-off is the brief
  blank before the interactive circuit connects.
- **"Where does the on-page code come from?"** — A `SourceView` component reads the real files
  off disk at runtime. The generated `.g.cs` files exist on disk because the project enables
  `<EmitCompilerGeneratedFiles>`; a Razor *source generator* writes them during build.
- **"Is `@code` the only place for logic?"** — No, you can use a code-behind
  `CounterDemo.razor.cs` as a `partial class`. Note the word **partial** on the generated
  class — that's what lets the markup half and a code-behind half be the same class.
- **"Razor Pages / MVC?"** — Different thing. Shared Razor syntax heritage, but Blazor
  components are stateful and interactive; Razor Pages render once per request.

## 30-second glossary (for your own confidence)

- **Component** — a C# class (from a `.razor` file) that produces UI.
- **`ComponentBase`** — the base class every component inherits; defines the lifecycle hooks.
- **`BuildRenderTree`** — the generated method that describes the UI as builder calls.
- **Render tree** — the in-memory description of the UI that `BuildRenderTree` produces.
- **Diffing** — comparing the new render tree to the old one to find the minimal DOM changes.
- **Parameter** — a `[Parameter]` property the parent sets; an input to the component.
- **Binding** — one-way (`@x`), event (`@onclick`), or two-way (`@bind` = the other two).
- **Render mode** — how/where the component runs interactively (Server, WebAssembly).
- **`StateHasChanged`** — "my state changed, re-render me." Automatic after event handlers.
- **`ShouldRender`** — return `false` to skip a render. The brake to `StateHasChanged`'s gas.
