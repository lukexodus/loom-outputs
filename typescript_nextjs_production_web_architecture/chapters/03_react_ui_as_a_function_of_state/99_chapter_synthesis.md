## Chapter 3 Synthesis: React: UI as a Function of State

### Cross-Unit Mental Model Map

```mermaid
flowchart TD
    U["User does something"] --> H["Event handler runs with its render's snapshot"]
    H -->|"form submit"| F["Read FormData, then safeParse"]
    H -->|"simple update"| S["Setter queues an update"]
    F -->|"errors or typed value"| S
    S --> R["Render: components turn props and state into elements"]
    R --> D["Derived values are calculated here"]
    D --> I{"Same parent, same key or position, same type?"}
    I -->|"yes"| K["State preserved, props updated"]
    I -->|"no"| N["Old instance discarded, new one gets fresh state"]
    K --> C["Commit: React applies changes to the DOM"]
    N --> C
    C --> E{"New or removed instance, or changed dependency?"}
    E -->|"yes"| X["Run old cleanup and new setup, as applicable"]
    X --> W["External system"]
    W -->|"callback reports back"| S
    C --> V["Visible screen"]
    V --> U
```

The whole chapter is one loop. **Something happens, state is updated, React renders a description, identity decides which state survives, the DOM is committed, and Effects bring outside systems into step.**

### Side-by-Side Discrimination Table

| Confusable pair | Use or mean A when | Use or mean B when | Failure if confused |
| --- | --- | --- | --- |
| **Element** vs **DOM node** | You mean the description that JSX creates | You mean the thing in the browser after commit | Expecting `<Card />` alone to show something |
| `onClick={save}` vs `onClick={save()}` | React should call `save` on click | Almost never, unless `save()` *returns* the handler | `save` runs during render |
| `setN(n + 1)` vs `setN(x => x + 1)` | One update based on what this render saw | The next value depends on the pending one | Repeated or delayed updates get lost |
| **Mutation** vs **immutable update** | Changing a brand-new object before putting it in state | Changing anything already in state | Screen doesn't update, or updates late |
| **State** vs **derived value** | React must remember it between renders | It can be calculated from props or state | Two copies that disagree |
| **Controlled input** vs **`name` + `FormData`** | You need the value while the user types | You need it only on submit | Extra state, or missing data |
| **Stable ID key** vs **index key** | Items can be inserted, removed, or reordered | The list never changes order or membership | State lands on the wrong item |
| **Same key** vs **new key** | State should survive | State should reset | Drafts leak, or typing is wiped |
| **Event handler** vs **Effect** | A specific user action caused the work | An external system must match what is on screen | Actions repeat, or happen at the wrong time |

### Interleaved Practice Set

Predict the behavior before opening each answer.

> [!question] Problem 1: The stubborn to-do list  
> A user types "urgent" into the box beside **Buy rice**, then clicks **Remove first**.
>
> 
>
```tsx
function Todos() {
  const [todos, setTodos] = useState([
    { id: "a", text: "Buy rice" },
    { id: "b", text: "Pay rent" },
  ]);

  function removeFirst() {
    todos.splice(0, 1);
    setTodos(todos);
  }

  return (
    <>
      <button onClick={removeFirst}>Remove first</button>
      <ul>
        {todos.map((todo, index) => (
          <li key={index}>
            {todo.text} <input placeholder="note" />
          </li>
        ))}
      </ul>
    </>
  );
}
```
>
> 1. What appears on screen?
> 2. If you fix only the update with `setTodos(todos.slice(1))`, what appears then?

> [!check]- Answer & Why
>
> 1. **Nothing changes.** `splice` mutates the array, and the setter receives the same reference, so React sees no change. The data and the screen now disagree.
> 2. **Pay rent** appears with "urgent" beside it. The row with key `0` is preserved and receives new text, including its existing input. The row with key `1` is removed.
>
> The full fix is `setTodos(todos.slice(1))` **and** `key={todo.id}`. The first gets React to render again. The second keeps each note with its own item.

> [!question] Problem 2: Likes, alerts, and the tab title  
> `likes` starts at `0`. The user clicks once. What does the screen show, what does the tab title say, and what does the alert show?
>
> 
>
```tsx
function LikeButton() {
  const [likes, setLikes] = useState(0);

  useEffect(() => {
    document.title = `${likes} likes`;
  }, [likes]);

  function handleClick() {
    setLikes(likes + 1);
    setLikes(likes + 1);
    setLikes((n) => n + 1);
    setTimeout(() => alert(likes), 1000);
  }

  return <button onClick={handleClick}>{likes}</button>;
}
```

> [!check]- Answer & Why
>
> - **Screen: `2`.** The queue is "set to 1", "set to 1", then "add 1 to the pending value".
> - **Tab title: `2 likes`.** After the commit, `likes` has changed from `0` to `2`, so the Effect runs again.
> - **Alert: `0`.** The timeout callback was created in the first render, so it sees that render's snapshot, even though it runs later.

> [!question] Problem 3: The message sent to the wrong person  
> A user types a secret into Ana's message box, then switches to Ben. The text is still there. Why, when the code has two separate `<MessageForm>` tags?
>
> 
>
```tsx
{selected === "ana"
  ? <MessageForm to="Ana" />
  : <MessageForm to="Ben" />}
```
>
> `MessageForm` keeps the draft in `useState`.

> [!check]- Answer & Why  
> Only one of the two elements is rendered at a time. Both have the **same type in the same position**, so React treats them as one instance. The `to` prop changes and the draft state stays.
>
> Give each recipient its own identity:
>
> 
>
```tsx
{selected === "ana"
  ? <MessageForm key="ana" to="Ana" />
  : <MessageForm key="ben" to="Ben" />}
```
>
> The reset also **discards** Ana's draft. If drafts should survive switching, store them in the parent, one per recipient.

> [!question] Problem 4: Review this order form  
> Find three problems.
>
> 
>
```tsx
const PRICE = 50;

function OrderForm() {
  const [qty, setQty] = useState(1);
  const [total, setTotal] = useState(PRICE);

  useEffect(() => {
    setTotal(qty * PRICE);
  }, [qty]);

  function handleSubmit(event: React.SyntheticEvent<HTMLFormElement>) {
    event.preventDefault();
    const data = new FormData(event.currentTarget);
    const order = {
      quantity: Number(data.get("quantity")),
      giftWrap: data.get("giftWrap") as unknown as boolean,
    };
    console.log(order);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input type="number" value={qty}
        onChange={(e) => setQty(Number(e.target.value))} />
      <label><input type="checkbox" name="giftWrap" /> Gift wrap</label>
      <p>Total: {total}</p>
      <button>Order</button>
    </form>
  );
}
```

> [!check]- Answer & Why
>
> 1. **`total` is a derived value.** Delete its state and Effect, and write `const total = qty * PRICE;`. No external system is involved.
> 2. **The number input has no `name`.** `data.get("quantity")` is `null`, and `Number(null)` is `0`. Being controlled doesn't put a field into `FormData`. Add `name="quantity"`.
> 3. **The cast doesn't convert anything.** A ticked box gives `"on"` and an unticked one gives `null`. Use `data.has("giftWrap")`.
>
> Then validate `order` with `safeParse`. The server must still enforce the rules.

### Novel Transfer Challenge

> [!question] The live auction panel  
> `subscribeToPrice(lotId, onPrice)` calls `onPrice` for each new price and returns an unsubscribe function. The user picks a lot from a list, and the parent renders `<BidPanel lot={selectedLot} />`.
>
> 
>
```tsx
function BidPanel({ lot }: { lot: { id: string; name: string } }) {
  const [prices, setPrices] = useState<number[]>([]);
  const [bid, setBid] = useState("");

  useEffect(() => {
    return subscribeToPrice(lot.id, (price) => {
      setPrices([...prices, price]);
    });
  }, []);

  return (
    <section>
      <h2>{lot.name}</h2>
      <p>History: {prices.join(", ")}</p>
      <input value={bid} onChange={(e) => setBid(e.target.value)} />
    </section>
  );
}
```
>
> Testers report three bugs:
>
> 1. After switching lots, prices from the **first** lot keep arriving.
> 2. The history never holds more than **one** price.
> 3. A bid typed for one lot is still in the box for the **next** lot.
>
> Explain each cause and fix all three. Would any single fix hide another bug?

> [!check]- Answer & Why
>
| Bug | Cause | Fix |
| --- | --- | --- |
| Wrong lot's prices | `[]` means the Effect never resubscribes when `lot.id` changes | Use `[lot.id]` |
| One-item history | The callback always sees the first render's empty `prices` | Use an updater |
| Bid carries over | Same type and position, so state is preserved | Key the panel by lot |
>
> 
>
```tsx
useEffect(() => {
  return subscribeToPrice(lot.id, (price) => {
    setPrices((current) => [...current, price]);
  });
}, [lot.id]);
```
>
> 
>
```tsx
<BidPanel key={selectedLot.id} lot={selectedLot} />
```
>
> **Yes, the key can hide bug 1.** A new key creates a new instance, which subscribes to the new lot even with `[]`. Still list `lot.id`, so the component stays correct wherever it is used.
>
> The key also clears the history between lots, which would otherwise mix prices from different lots.
>
> **Method to reuse:** for each symptom, ask which of these is wrong: the **snapshot** the code sees, the **identity** that holds the state, or the **synchronization** with the outside world.
