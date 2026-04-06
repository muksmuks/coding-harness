# Chapter 4 — Terminal UI with React and Ink

> **What you will build in this chapter:**
> `src/ui.tsx` — a terminal UI shell with a streaming text area, an animated
> spinner, and a status line. This becomes the face of the assistant.
>
> **TypeScript concepts introduced:** generics, React component types,
> `React.ReactNode`, props interfaces
>
> **End of chapter:** `bun run src/ui.tsx` renders an animated spinner and
> a status line in the terminal.

---

## 4.1 Why Not Just `console.log`?

`console.log` works until the response starts streaming. When the assistant is printing tokens one at a time, `console.log` adds a newline after every call. The output jumps around. There is no way to update a line already printed, show a spinner alongside text, or keep a status bar pinned at the bottom while new content scrolls above it.

A terminal UI library solves this by controlling the cursor directly — it moves the cursor to any position, redraws only the lines that changed, and manages layout so components do not interfere with each other. This is what Ink does, and it does it using React.

---

## 4.2 React in a Terminal

React was designed for browsers, but its core idea — describe what the UI should look like given some state, and let the framework figure out what changed — applies to any output surface. Ink replaces the browser DOM with the terminal. Instead of `<div>` and `<span>`, you use `<Box>` and `<Text>`. Instead of CSS, you use props like `flexDirection` and `paddingLeft`. The reconciler and hook system are the same React you may already know.

This means everything you already know about React — `useState`, `useEffect`, `useCallback`, component composition, conditional rendering — works exactly the same way in the terminal.

Install Ink and React:

```bash
bun add ink react
bun add -d @types/react
```

Before writing any `.tsx` files, add JSX support to `tsconfig.json`:

```json
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "strict": true,
    "jsx": "react-jsx",
    "outDir": "./dist"
  },
  "include": ["src/**/*"]
}
```

`"jsx": "react-jsx"` tells TypeScript how to transform JSX syntax. Bun handles this automatically at runtime, but without it `bun tsc --noEmit` will error on every `.tsx` file with *"Cannot use JSX unless the '--jsx' flag is provided."*

---

## 4.3 Generics and Component Props

Before writing any components, we need to understand one TypeScript feature that shows up in every React component: **generics**.

A generic is a type that takes another type as a parameter, written with angle brackets `<T>`. You have already seen `DeepImmutable<T>` and `ReadonlyArray<T>` — both take a type argument and produce a new type from it. React uses the same pattern for component props.

When you write a React component, its props have a specific shape. You declare that shape as an interface and pass it to the `React.FC` generic — or more commonly in modern React, you just annotate the function parameter directly:

```typescript
// Props interface — defines exactly what this component accepts
interface SpinnerProps {
  label:  string
  active: boolean
}

// The component — TypeScript checks every usage against SpinnerProps
function Spinner({ label, active }: SpinnerProps): React.ReactNode {
  return <Text>{active ? "⠋ " : "✓ "}{label}</Text>
}

// Usage — TypeScript errors if you pass the wrong props
<Spinner label="Loading" active={true} />   // ✅
<Spinner label="Loading" active="yes" />    // ❌ active must be boolean
<Spinner />                                  // ❌ label is required
```

`React.ReactNode` is the return type of any component — it covers JSX elements, strings, numbers, arrays of elements, and `null`. Use it as the return type of every component you write.

The `{ label, active }: SpinnerProps` syntax is **destructuring** — it pulls named properties out of the props object so you can use them directly as variables.

---

## 4.4 `Box` and `Text` — The Two Building Blocks

Every Ink UI is built from two components: `Box` and `Text`.

`Text` renders a string to the terminal. It accepts styling props that control how the text looks:

```tsx
import { Text } from "ink"

// Plain text
<Text>Hello world</Text>

// Bold and colored
<Text bold color="green">Success</Text>

// Dimmed — useful for secondary information
<Text dimColor>~/projects/my-app</Text>

// Background color with contrasting text
<Text backgroundColor="blue" color="white"> RUNNING </Text>
```

`Box` is the layout container. It behaves like a CSS flexbox `div` — you nest `Text` and other `Box` components inside it and use props to control how they arrange themselves:

```tsx
import { Box, Text } from "ink"

// Horizontal row — items sit side by side
<Box flexDirection="row" gap={1}>
  <Text>Left</Text>
  <Text>Right</Text>
</Box>

// Vertical column (the default) — items stack top to bottom
<Box flexDirection="column" paddingLeft={2}>
  <Text>First line</Text>
  <Text>Second line</Text>
</Box>

// flex={1} tells a box to grow and fill remaining space
<Box flexDirection="row">
  <Text>Pinned left</Text>
  <Box flex={1} />          {/* spacer */}
  <Text>Pinned right</Text>
</Box>
```

The layout model is the same Yoga flexbox engine used in React Native. If you know CSS flexbox, you already know this. If not, the two rules to remember are: `flexDirection="row"` puts children side by side, and `flex={1}` on a child makes it expand to fill the available space.

---

## 4.5 Your First Component

Create `src/ui.tsx`. Start with a component that shows a simple status line at the bottom of the screen — a permanent fixture every interaction will see:

```tsx
// src/ui.tsx

import React from "react"
import { Box, Text, render } from "ink"

interface StatusLineProps {
  model:   string
  costUSD: number
}

function StatusLine({ model, costUSD }: StatusLineProps): React.ReactNode {
  return (
    <Box flexDirection="row" paddingLeft={1} paddingRight={1}>
      <Text dimColor>{model}</Text>
      <Box flex={1} />
      <Text dimColor>${costUSD.toFixed(4)}</Text>
    </Box>
  )
}

// Mount the component and see it in the terminal
render(<StatusLine model="claude-opus-4-6" costUSD={0} />)
```

Run it:

```bash
bun run src/ui.tsx
```

You should see a line with the model name on the left and `$0.0000` on the right. The `<Box flex={1} />` between them acts as a spacer, pushing the two pieces to opposite ends.

---

## 4.6 State and Re-rendering

React re-renders a component whenever its state changes. `useState` returns a value and a setter — call the setter and React updates the component:

```typescript
const [count, setCount] = useState(0)
// count is the current value
// setCount(1) triggers a re-render with count === 1
```

The type of `count` is inferred from the initial value. If you pass `0`, TypeScript infers `number`. If TypeScript cannot infer the right type from the initial value, pass it as a generic argument: `useState<string | null>(null)`.

Here is a component that updates a cost counter every second to show re-rendering in action:

```tsx
// src/ui.tsx — updated

import React, { useState, useEffect } from "react"
import { Box, Text, render } from "ink"

interface StatusLineProps {
  model: string
}

function StatusLine({ model }: StatusLineProps): React.ReactNode {
  const [costUSD, setCostUSD] = useState(0)

  // useEffect runs after render — the empty [] means "run once on mount"
  useEffect(() => {
    const timer = setInterval(() => {
      setCostUSD(prev => prev + 0.0001)  // increment every second
    }, 1000)

    // Return a cleanup function — runs when the component unmounts
    return () => clearInterval(timer)
  }, [])

  return (
    <Box flexDirection="row" paddingLeft={1} paddingRight={1}>
      <Text dimColor>{model}</Text>
      <Box flex={1} />
      <Text dimColor>${costUSD.toFixed(4)}</Text>
    </Box>
  )
}

render(<StatusLine model="claude-opus-4-6" />)
```

Run it and watch the cost number tick upward. This demonstrates the full React loop: state changes, React re-renders, Ink updates only the characters that changed on screen.

---

## 4.7 Animated Spinner

The spinner needs to animate — its character changes on a timer. Ink provides a `useInput` hook for keyboard events and a custom `useInterval` hook for timer-based updates. For our spinner we use a simple `setInterval` inside `useEffect`, which is the same pattern as any React timer:

```tsx
// src/components/Spinner.tsx

import React, { useState, useEffect } from "react"
import { Box, Text } from "ink"

const FRAMES = ["⠋", "⠙", "⠹", "⠸", "⠼", "⠴", "⠦", "⠧", "⠇", "⠏"]

interface SpinnerProps {
  label:  string
  active: boolean
}

export function Spinner({ label, active }: SpinnerProps): React.ReactNode {
  const [frame, setFrame] = useState(0)

  useEffect(() => {
    if (!active) return   // do not animate when inactive

    const timer = setInterval(() => {
      setFrame(prev => (prev + 1) % FRAMES.length)
    }, 80)

    return () => clearInterval(timer)
  }, [active])   // re-run when active changes

  if (!active) {
    return (
      <Box>
        <Text color="green">✓ </Text>
        <Text>{label}</Text>
      </Box>
    )
  }

  return (
    <Box>
      <Text color="cyan">{FRAMES[frame]} </Text>
      <Text>{label}</Text>
    </Box>
  )
}
```

The `[active]` dependency array on `useEffect` means React re-runs the effect whenever `active` changes. If `active` goes from `true` to `false`, the old interval is cleared by the cleanup function and no new one is started. If it goes back to `true`, a fresh interval begins.

The Claude Code source takes this further with color interpolation as the spinner slows down, but the core pattern is identical — frame counter incremented on an interval, modulo the number of frames:

```tsx
// src/components/Spinner/SpinnerGlyph.tsx (from the Claude Code source)

const SPINNER_FRAMES = [...DEFAULT_CHARACTERS, ...[...DEFAULT_CHARACTERS].reverse()]

export function SpinnerGlyph({ frame, messageColor }: Props): React.ReactNode {
  const spinnerChar = SPINNER_FRAMES[frame % SPINNER_FRAMES.length]

  return (
    <Box flexWrap="wrap" height={1} width={2}>
      <Text color={messageColor}>{spinnerChar}</Text>
    </Box>
  )
}
```

---

## 4.8 Streaming Text

When the assistant generates a response token by token, the UI needs to grow the displayed text incrementally. This is just state — the displayed string is stored in `useState` and each new token is appended:

```tsx
// src/components/ResponseArea.tsx

import React, { useState, useEffect } from "react"
import { Box, Text } from "ink"

interface ResponseAreaProps {
  stream: AsyncIterable<string>  // an async generator that yields tokens
}

export function ResponseArea({ stream }: ResponseAreaProps): React.ReactNode {
  const [text, setText] = useState("")

  useEffect(() => {
    let cancelled = false

    async function consume() {
      for await (const token of stream) {
        if (cancelled) break
        setText(prev => prev + token)
      }
    }

    consume()

    return () => { cancelled = true }
  }, [stream])

  return (
    <Box paddingLeft={1} paddingRight={1} flexDirection="column">
      <Text wrap="wrap">{text}</Text>
    </Box>
  )
}
```

`AsyncIterable<string>` is a TypeScript type for any object that can be iterated with `for await...of` — including the async generators we will build in Chapter 8. The `wrap="wrap"` prop on `Text` tells Ink to wrap long lines at the terminal width rather than truncating them.

The `cancelled` flag inside the effect handles a subtle React pattern: if the `stream` prop changes before the previous stream finishes, the cleanup function sets `cancelled = true` and the old loop stops consuming. This prevents a stale stream from writing into state after a new one has started.

To verify `ResponseArea` works before Chapter 8 wires in a real API stream, add a mock generator at the bottom of `src/components/ResponseArea.tsx` and call `render` from it directly:

```tsx
// src/components/ResponseArea.tsx — add at the bottom to test

import { render } from "ink"

async function* mockTokens(): AsyncIterable<string> {
  const words = ["Streaming ", "text ", "appears ", "word ", "by ", "word."]
  for (const word of words) {
    await new Promise(r => setTimeout(r, 150))
    yield word
  }
}

render(<ResponseArea stream={mockTokens()} />)
```

Run it:

```bash
bun run src/components/ResponseArea.tsx
```

You will see the words appear one at a time. Remove or comment out those last four lines (the mock generator and `render` call) when you are done — `ResponseArea` will be imported and driven by the real API stream in Chapter 8.

---

## 4.9 Keyboard Input

Ink's `useInput` hook fires a callback whenever the user presses a key. It takes a function and an options object — pass `isActive: false` to pause input handling without unmounting the component:

```tsx
import { useInput } from "ink"

useInput((input, key) => {
  if (key.escape) {
    // user pressed Escape
  }

  if (key.return) {
    // user pressed Enter
  }

  if (key.ctrl && input === "c") {
    // user pressed Ctrl+C
    process.exit(0)
  }

  if (!key.ctrl && !key.meta) {
    // user typed a regular character — input is the character string
    setTyped(prev => prev + input)
  }
}, { isActive: true })
```

`input` is the raw string of what was typed. `key` is an object with boolean flags for special keys: `key.return`, `key.escape`, `key.backspace`, `key.delete`, `key.upArrow`, `key.downArrow`, `key.ctrl`, `key.meta`, `key.shift`.

Here is a minimal input box that collects typed characters and submits on Enter:

```tsx
// src/components/InputBox.tsx

import React, { useState } from "react"
import { Box, Text, useInput } from "ink"

interface InputBoxProps {
  onSubmit: (value: string) => void
}

export function InputBox({ onSubmit }: InputBoxProps): React.ReactNode {
  const [value, setValue] = useState("")

  useInput((input, key) => {
    if (key.return) {
      onSubmit(value)
      setValue("")
      return
    }

    if (key.backspace || key.delete) {
      setValue(prev => prev.slice(0, -1))
      return
    }

    if (!key.ctrl && !key.meta) {
      setValue(prev => prev + input)
    }
  })

  return (
    <Box>
      <Text color="cyan">{">"} </Text>
      <Text>{value}</Text>
      <Text color="cyan">█</Text>  {/* cursor */}
    </Box>
  )
}
```

---

## 4.10 Composing the App

Now we assemble the pieces into a single `App` component and mount it. This is the root of the terminal UI — every later chapter will add to it:

```tsx
// src/ui.tsx — final version for this chapter

import React, { useState } from "react"
import { Box, Text, render } from "ink"
import { Spinner }      from "./components/Spinner.js"
import { InputBox }     from "./components/InputBox.js"

interface AppProps {
  model: string
}

function App({ model }: AppProps): React.ReactNode {
  const [question, setQuestion]   = useState("")
  const [isAsking, setIsAsking]   = useState(false)
  const [costUSD, setCostUSD]     = useState(0)

  function handleSubmit(value: string) {
    if (!value.trim()) return
    setQuestion(value)
    setIsAsking(true)

    // In Chapter 8 we replace this with a real API call
    setTimeout(() => {
      setIsAsking(false)
      setCostUSD(prev => prev + 0.002)
    }, 2000)
  }

  return (
    <Box flexDirection="column" height="100%">

      {/* Response area — grows to fill available space */}
      <Box flex={1} flexDirection="column" paddingLeft={1} paddingTop={1}>
        {question ? (
          <Box flexDirection="column" gap={1}>
            <Box>
              <Text bold color="cyan">You: </Text>
              <Text>{question}</Text>
            </Box>
            <Spinner
              label={isAsking ? "Thinking..." : "Done"}
              active={isAsking}
            />
          </Box>
        ) : (
          <Text dimColor>Ask me anything about your code.</Text>
        )}
      </Box>

      {/* Input box */}
      {!isAsking && (
        <Box paddingLeft={1} paddingBottom={1}>
          <InputBox onSubmit={handleSubmit} />
        </Box>
      )}

      {/* Status line — always visible at the bottom */}
      <Box
        flexDirection="row"
        paddingLeft={1}
        paddingRight={1}
        borderStyle="single"
        borderTop
        borderBottom={false}
        borderLeft={false}
        borderRight={false}
      >
        <Text dimColor>{model}</Text>
        <Box flex={1} />
        <Text dimColor>${costUSD.toFixed(4)}</Text>
      </Box>

    </Box>
  )
}

render(<App model="claude-opus-4-6" />)
```

Create the component files in the right places:

```
src/
├── ui.tsx              ← root app + entry point
├── types.ts            ← from Chapter 3
├── main.ts             ← from Chapter 2
└── components/
    ├── Spinner.tsx     ← animated spinner
    ├── InputBox.tsx    ← keyboard input
    └── ResponseArea.tsx ← streaming text
```

Run the app:

```bash
bun run src/ui.tsx
```

You will see the placeholder message, an input prompt, and the status line. Type a question and press Enter — the spinner animates for two seconds, then stops. In Chapter 8 we replace that `setTimeout` with a real Claude API call.

---

## Chapter Summary

| Concept | What it does |
|---|---|
| Ink | Renders React components to the terminal instead of a browser DOM |
| `Box` | Flexbox layout container — `flexDirection`, `flex`, `padding`, `gap` |
| `Text` | Renders styled text — `bold`, `color`, `dimColor`, `backgroundColor` |
| `render()` | Mounts the root component to the terminal — like `ReactDOM.render` |
| Generics in React | `useState<T>`, `React.ReactNode`, typed props interfaces |
| `useState` | Stores mutable state — re-renders the component when updated |
| `useEffect` | Runs side effects after render — timers, subscriptions, cleanup |
| `useInput` | Ink hook that fires on every keypress — `input` string + `key` flags |
| Spinner animation | Frame counter incremented on an interval, modulo number of frames |
| Streaming text | Append each token to a state string inside a `for await` loop |
| Component composition | Small single-purpose components assembled into a root `App` |

Next chapter we build the CLI layer — the argument parser that decides whether to open the interactive UI or run a one-shot command and exit.
