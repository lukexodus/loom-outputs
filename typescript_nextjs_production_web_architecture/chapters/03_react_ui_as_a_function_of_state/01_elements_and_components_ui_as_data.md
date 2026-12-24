## Elements and Components: UI as Data

### Advance Organizer

**Prerequisite refresher**

- **Browser runtime (ch00.it10):** the browser parses HTML into the DOM (Document Object Model), a tree of objects that represents the page and that JavaScript can change.
- **Object shapes (ch01.it03):** TypeScript decides whether an object fits a type by looking at its properties.
- **Typed functions (ch01.it04):** annotating parameters and return values lets `tsc` check every call.

**The problem.** To put one heading inside a card with plain DOM code, you give the browser a list of instructions:

```ts
const card = document.createElement("article");
const heading = document.createElement("h2");
heading.textContent = "Dune";
card.append(heading);
document.body.append(card);
```

A page with hundreds of pieces needs hundreds of such steps, and the shape of the page is hard to see in them.

**React** is a JavaScript library (installable, reusable code) for building user interfaces. With React, you *describe* what should be on the screen, and React performs the DOM steps.

| Where you are | Question answered |
| --- | --- |
| **This unit** | How does a description become a page the first time? |
| Next unit | What happens when the data changes? |
| Chapter 4 | *Where* does this code run? |

---

> [!question] Entry Prediction  
> Commit to an answer before reading on. (`<BookCard />` is React notation that you will take apart below.)
>
> 
>
```tsx
function BookCard() {
  console.log("A");
  return <h2>Dune</h2>;
}
console.log("B");
const x = <BookCard />;
console.log("C");
```
>
> 1. Which letters print?
> 2. Is `x` an `<h2>` on the page?

> [!check]- Answer & Why  
> Only **B** and **C** print. `x` is not on any page and is not a DOM node. It is a plain object that says "I want a `BookCard` here". Writing `<BookCard />` records the request without calling the function. React calls it later, if you hand the object to React.

---

### Intuition to Formalism (Concreteness Fading)

#### Step 1: One tag becomes one object

Think of an order slip and a cooked meal. The slip describes the meal but cannot be eaten.

```tsx
const el = <h2 className="title">Dune</h2>;
```

This tag-like syntax is **JSX**. A file containing it ends in `.tsx`. JavaScript engines do not understand JSX, so a tool **compiles** it (translates it into ordinary JavaScript) first:

```js
import { jsx as _jsx } from "react/jsx-runtime";
const el = _jsx("h2", { className: "title", children: "Dune" });
```

The function call returns an object. Simplified to the two fields that matter here:

```js
{ type: "h2", props: { className: "title", children: "Dune" } }
```

This object is a **React element**: a description of one thing you want on screen.

| In the JSX | In the element object |
| --- | --- |
| Tag name `h2` | `type: "h2"` |
| Attribute `className="title"` | `props.className` |
| Content between the tags | `props.children` |

**Props** (short for properties) is the single object holding everything you said about the element.

#### Step 2: Nested tags become nested objects (worked expansion)

Inside JSX, braces `{}` mean "evaluate this JavaScript **expression** (code that produces a value) and put the result here".

```tsx
const pages = 400 + 12;
const card = (
  <article className="card">
    <h2>Dune</h2>
    <p>Pages: {pages}</p>
  </article>
);
```

Expand it from the outside in:

1. The outer tag is `article`, so `type` is `"article"`.
2. It has two child tags, so `children` is an array of two elements.
3. `<h2>` has one piece of content, so its `children` is that one value.
4. `<p>` has two pieces (literal text, then a braced value), so its `children` is an array. The braces have already produced `412`.

```js
{ type: "article", props: { className: "card", children: [
  { type: "h2", props: { children: "Dune" } },
  { type: "p",  props: { children: ["Pages: ", 412] } },
] } }
```

You have objects inside arrays inside objects, the same structures as in ch00.it04.

#### Step 3: A component is a function from props to elements

A **component** is a function that receives a props object and returns something React can show, usually elements. Its name starts with a capital letter.

**From sketch to components.** Suppose you are handed this:

```text
Library
┌──────────────────┐
│ Dune             │
│ Pages: 412       │
│ On shelf         │
└──────────────────┘
┌──────────────────┐
│ Emma             │
│ Pages: 474       │
│ Borrowed         │
└──────────────────┘
```

| Move | Reason | Result |
| --- | --- | --- |
| 1. Find the repeated box | Repeated shape means one function | `BookCard` |
| 2. List what differs between boxes | Differences must be inputs | `title`, `pages`, `available` |
| 3. Give each difference a type | `tsc` can then check every use | `string`, `number`, `boolean` |
| 4. Write the box, then the page that holds it | Small pieces compose into big ones | `BookCard`, then `Shelf` |

```tsx
type BookCardProps = {
  title: string;
  pages: number;
  available: boolean;
};

function BookCard({ title, pages, available }: BookCardProps) {
  return (
    <article className="card">
      <h2>{title}</h2>
      <p>Pages: {pages}</p>
      {available ? <p>On shelf</p> : <p>Borrowed</p>}
    </article>
  );
}

function Shelf() {
  return (
    <section>
      <h1>Library</h1>
      <BookCard title="Dune" pages={412} available={true} />
      <BookCard title="Emma" pages={474} available={false} />
    </section>
  );
}
```

The `condition ? a : b` form picks one of two values. It works inside braces because it is an expression. An `if` statement does not produce a value, so it cannot go there.

Using your component looks like using a tag, but `type` is now **the function itself**:

```js
// <BookCard title="Dune" pages={412} available={true} />
{ type: BookCard, props: { title: "Dune", pages: 412, available: true } }
```

Text props can use quotes. Numbers, booleans, objects, and variables need braces.

TypeScript checks props the way it checks any function argument:

| Mistake | What `tsc` reports |
| --- | --- |
| `pages="412"` | `string` is not assignable to `number` |
| `available` left out | Property `available` is missing |
| `color="red"` added | Property `color` does not exist (excess property check) |

#### Step 4: Render, then commit

To show `<Shelf />`, React works in two phases.

- **Render:** React calls your component functions to find out what they describe. If an element's `type` is a function, React calls it with the element's `props`. It repeats this on the result until it reaches built-in tags, text, or nothing.
- **Commit:** React creates the matching DOM nodes and puts them on the page.

In React, "render" does **not** mean "draw on the screen".

```mermaid
flowchart TD
    A["Element: type = Shelf"] -->|"RENDER: call Shelf"| B["section element containing two BookCard elements"]
    B -->|"RENDER: call BookCard twice"| C["Element tree with only built-in tags and text"]
    C -->|"COMMIT: create and insert nodes"| D["DOM nodes on the page"]
```

| Moment | Functions called so far | Page content |
| --- | --- | --- |
| `<Shelf />` written | none | empty |
| Render: `Shelf` | `Shelf` | empty |
| Render: each `BookCard` | `Shelf`, `BookCard`, `BookCard` | empty |
| Commit | same | the whole library |

The resulting DOM, with line breaks added for reading:

```html
<section>
  <h1>Library</h1>
  <article class="card"><h2>Dune</h2><p>Pages: 412</p><p>On shelf</p></article>
  <article class="card"><h2>Emma</h2><p>Pages: 474</p><p>Borrowed</p></article>
</section>
```

`Shelf` and `BookCard` do not appear. Components are your organizing tool, and the DOM receives only built-in tags and text.

#### Runnable experiment: watch the two phases

**Vite** is a tool that compiles `.tsx` files and serves the result to your browser. Run:

```bash
npm create vite@latest ui-lab -- --template react-ts
cd ui-lab
npm install
```

Replace everything in `src/main.tsx` with:

```tsx
import { createRoot } from "react-dom/client";

function Price({ amount }: { amount: number }) {
  console.log("rendering Price");
  return <p className="price">{amount}</p>;
}

const rootNode = document.getElementById("root");
if (rootNode === null) throw new Error("Missing #root");

const element = <Price amount={45} />;
console.log("element:", element.type === Price, element.props);
console.log("before:", rootNode.innerHTML);

createRoot(rootNode).render(element);
console.log("right after render():", rootNode.innerHTML);

setTimeout(() => console.log("later:", rootNode.innerHTML), 100);
```

Here `createRoot(rootNode)` tells React which DOM node it manages, and `.render(element)` hands it the description.

> [!question] Predict the console  
> Write down the five lines in order, including what each `innerHTML` shows.

> [!check]- Answer & Why
>
> 1. `element: true {amount: 45}`: the element stores the function and its props.
> 2. `before:` (empty): making an element changes no DOM.
> 3. `right after render():` (still empty): for this first call, `render()` *schedules* the work and returns. Your current script runs to completion first.
> 4. `rendering Price`: now React calls the component.
> 5. `later: <p class="price">45</p>`: the commit has happened.
>
> The 100 ms delay is only a convenient probe for this experiment, not a way to detect commits in real applications.

Now run `npm run dev`, open the address it prints, and open the browser's developer console. Refresh the page after each edit so you start clean.

#### Faded example: you fill the gaps

```tsx
function Badge({ label }: { label: string }) {
  return <span className="badge">{label}</span>;
}

function Profile({ name, level }: { name: string; level: number }) {
  return (
    <div>
      <h3>{name}</h3>
      <Badge label={"Level " + level} />
    </div>
  );
}

const el = <Profile name="Ada" level={2 + 1} />;
```

> [!question] Fill the four blanks
>
> 
>
```js
// el
{ type: ____, props: { name: "Ada", level: ____ } }

// returned by Profile
{ type: "div", props: { children: [
  { type: "h3", props: { children: "Ada" } },
  { type: ____, props: { label: "Level 3" } },
] } }
```
>
> Final DOM: `____`

> [!check]- Answer & Why
>
> - `el.type` is `Profile`, the function, because the tag is capitalized.
> - `level` is `3`, because braces are evaluated when the element is made.
> - The second child's type is `Badge`. `Profile` returning it does not call `Badge`; React does that next.
> - DOM: `<div><h3>Ada</h3><span class="badge">Level 3</span></div>`. Both component names are gone.

---

### First-Principles Mechanism & Misconceptions

#### Why describe first and build second?

A description is an ordinary value. You can store it in a variable, pass it to a function, or return it, and React can read the whole description before touching the page. Your components say **what**, and React handles **how**.

The working rule is $\text{elements} = \text{Component}(\text{props})$. A component should behave as a calculation: the same props give the same description. During render, do not edit the DOM or change variables that live outside the function. React may call a component more than once, and its development checking tool, `StrictMode`, does so deliberately to expose such mistakes.

#### Misconception 1: "JSX is HTML pasted into JavaScript"

> [!question] Predict  
> What appears on the page?
>
> 
>
```tsx
const note = "<b>sale</b>";
const el = <p>{note}</p>;
```

> [!check]- Answer & Why  
> **Refute:** the page shows the characters `<b>sale</b>` literally, not a bold word. A braced string becomes **text**. It is never parsed as HTML.
>
> **Repair:** JSX is syntax for building JavaScript objects. If you want bold text, describe a bold element: `<p><b>sale</b></p>`.

This default matters for security, because text from a user is displayed rather than turned into markup. The protection has limits. React has an explicit opt-out named `dangerouslySetInnerHTML`, and escaping text does not decide whether a link address from a user is safe to follow.

| HTML habit | JSX rule |
| --- | --- |
| `class="x"` | `className="x"` |
| `<label for="q">` | `<label htmlFor="q">` |
| `<br>` | `<br />` (every tag must close) |
| Several top-level tags | Wrap them in one parent, or in `<>...</>`, a wrapper that adds no DOM node |

#### Misconception 2: "Writing `<Card />` creates DOM nodes"

> [!question] Predict  
> If `const c = <Card />;` is the only line that mentions `c`, how many DOM nodes does it create?

> [!check]- Answer & Why  
> **Refute:** zero. It does not even call `Card`.
>
> **Repair:** keep three stages separate: **element** (a request), **render** (React calls components), **commit** (DOM changes). In the experiment above, the empty `innerHTML` readings are your evidence.

#### Boundary conditions

| The model says | Where it stops |
| --- | --- |
| Data goes in, a page comes out | Covers only the first display. Changing data is the next unit. |
| React calls components, then updates the DOM | Says nothing about *where* the code runs. Chapter 4 adds that. |
| Props are type-checked | Types are erased. Data arriving from outside must still be parsed with a runtime schema. |
| Vite shows your page | Its development server compiles without type-checking. Run `npm run build` to check types. |

---

### Contrasting Cases

#### Case A: four lines that look alike

| Code | What you get | Your component runs on this line? | Page changes on this line? |
| --- | --- | --- | --- |
| `<h2>Hi</h2>` | Element with `type: "h2"` | No component involved | No |
| `<BookCard {...props} />` | Element with `type: BookCard` | No | No |
| `BookCard(props)` | Element with `type: "article"` | Yes, because you called it | No |
| `document.createElement("h2")` (**non-example**) | A real DOM node, not a React element | No component involved | No, not until appended |

`{...props}` copies each property of the object into the element's props. Row 3 is legal JavaScript but breaks React's rules: let React call your components by writing them as tags.

Capitalization is part of the meaning. `<bookCard />` would mean a built-in tag named `"bookCard"`, and TypeScript rejects it because no such tag exists.

#### Case B: what shows nothing, and what surprises

| Braced value | Shown on page |
| --- | --- |
| `false`, `true`, `null`, `undefined` | Nothing |
| `0` | The character `0` |
| A plain object such as `{ title: "Dune" }` | Error: not a valid React child |

The `&&` operator returns its left side if that side is falsy (treated as false), and otherwise its right side:

```tsx
{count && <p>New items</p>}      // count = 0 shows "0"
{count > 0 && <p>New items</p>}  // count = 0 shows nothing
```

#### Case C: a component that wraps other content

Some boxes have a fixed frame and variable contents. Whatever you place between a component's tags arrives as `props.children`. Its type, `ReactNode`, means "anything React can show": elements, text, numbers, nothing, or arrays of these.

```tsx
import type { ReactNode } from "react";

type PanelProps = { heading: string; children: ReactNode };

function Panel({ heading, children }: PanelProps) {
  return (
    <section>
      <h2>{heading}</h2>
      {children}
    </section>
  );
}

const view = (
  <Panel heading="New arrivals">
    <BookCard title="Dune" pages={412} available={true} />
  </Panel>
);
```

`BookCard` has fixed slots for specific data. `Panel` has an open slot for any content.

---

### Exit Check (Unassisted Production)

Close the sections above and answer on paper or in your editor before opening any key.

> [!question] 1. Mechanism recall  
> In your own words: what does `<BookCard title="X" pages={1} available={false} />` evaluate to, and what happens in render and in commit?

> [!check]- Answer & Why  
> It evaluates to an element object roughly like `{ type: BookCard, props: { title: "X", pages: 1, available: false } }`. In **render**, React calls function types with their props until the description contains only built-in tags and text. In **commit**, React creates and inserts the DOM nodes. The separation exists because a description is data that React can read before changing the page.

> [!question] 2. Discrimination  
> Assume `rootNode` is an empty DOM node. What prints, and what ends up inside it?
>
> 
>
```tsx
function Tag({ text }: { text: string }) {
  console.log(text);
  return <li>{text}</li>;
}
const a = <Tag text="a" />;
const b = <Tag text="b" />;
createRoot(rootNode).render(<ul>{b}</ul>);
console.log("c");
```

> [!check]- Answer & Why  
> Prints `c`, then `b`. The content is `<ul><li>b</li></ul>`. `a` is an element that was never handed to React, so its component is never called. `b` comes after `c` because this first `render()` call only schedules the work.

> [!question] 3. Novel transfer: sketch to typed tree  
> Build this. "Online" appears only for online members. The unread line appears only when the count is above zero.
>
> 
>
```text
Team
  Mina (Designer)
  Online
  3 unread

  Theo (Developer)
```
>
> Write the prop types and components, reuse a wrapper for the heading, and hand-expand the element for Theo's row.

> [!check]- Answer & Why
>
> 
>
```tsx
import type { ReactNode } from "react";

type MemberProps = {
  name: string;
  role: "Designer" | "Developer";
  online: boolean;
  unread: number;
};

function Member({ name, role, online, unread }: MemberProps) {
  return (
    <article>
      <h3>{name} ({role})</h3>
      {online && <p>Online</p>}
      {unread > 0 && <p>{unread} unread</p>}
    </article>
  );
}

function Panel({ heading, children }: { heading: string; children: ReactNode }) {
  return (
    <section>
      <h2>{heading}</h2>
      {children}
    </section>
  );
}

function TeamPage() {
  return (
    <Panel heading="Team">
      <Member name="Mina" role="Designer" online={true} unread={3} />
      <Member name="Theo" role="Developer" online={false} unread={0} />
    </Panel>
  );
}
```
>
> 
>
```js
{ type: Member, props: { name: "Theo", role: "Developer", online: false, unread: 0 } }
```
>
> **Why it works:** the repeated row is one component, and its differences are props. The literal union rejects misspelled roles. `unread > 0` prevents a stray `0`. The expansion keeps `type: Member` because making an element does not call the function.

> [!question] 4. Spiral link: references and DOM nodes
>
> 
>
```tsx
const title = <h2>Menu</h2>;
const page = <div>{title}{title}</div>;
```
>
> How many `h2` *element objects* were made? After commit, how many `h2` *DOM nodes* exist? How does this differ from `box.append(node, node)`?

> [!check]- Answer & Why  
> **One** element object, referenced twice (ch00.it04). After commit there are **two** DOM nodes, because an element is a description and can describe two places. A DOM node is the thing itself and can sit in only one place, so `box.append(node, node)` leaves **one** node (ch00.it10).

**Gate:** move on when you can do question 3 without looking and can explain every line of question 2. If not, redo the runnable experiment, adding a `console.log` to each component you write.

---

### Retention Anchors

**Primitives**

- **JSX:** syntax that compiles to calls producing element objects.
- **Element:** data with a `type` and `props`.
- **Component:** a function from typed props to something React can show.
- **Render:** React calls components to work out the description.
- **Commit:** React applies the result to the DOM.

**Causal edges**

- Lowercase tag → `type` is a string. Capitalized tag → `type` is your function.
- Braces → the expression is evaluated when the element is made.
- Element handed to React → render → commit → visible DOM.

**Refuted**

- ~~JSX is HTML inside JavaScript.~~ It builds objects, and braced strings are text.
- ~~`<Card />` creates DOM nodes.~~ It creates a description.
- ~~Components appear in the DOM.~~ Only built-in tags and text do.

**Next Steps:** ch03.it02 asks what happens when the data behind a description changes.
