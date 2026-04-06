# Chapter 6 — Input, Focus, and Keyboard Handling

> **What you will build in this chapter:**
> A polished input component with command history (up/down arrows), multi-line
> support (Shift+Enter), cursor movement, paste detection, and clean Ctrl+C
> cancellation via `AbortController`.
>
> **TypeScript concepts introduced:** `useReducer`, `WeakRef`, class types,
> readonly class properties
>
> **End of chapter:** the interactive REPL from Chapter 5 supports history,
> multi-line input, cursor movement, and cancellation.

---

## 6.1 What "Good" Input Feels Like

The input box from Chapter 4 works but lacks the behaviours every developer takes for granted in a terminal. Press the up arrow — nothing happens. Type a long response — it does not wrap. Paste a block of code — it treats it as rapid keystrokes and submits mid-paste. Press Ctrl+C while the assistant is thinking — the process exits rather than cancelling the request.

These are not cosmetic improvements. History navigation is how users correct and refine prompts. Multi-line input is how they paste code. `AbortController` is what separates a polished tool from one you have to kill with Ctrl+C and restart. This chapter builds all of them.

---

## 6.2 Tracking Input State with `useReducer`

The input component manages several related pieces of state that change together: the text value, the cursor position, whether the user is in history-navigation mode, and the current history index. Managing each with a separate `useState` creates subtle bugs — React batches some state updates and not others, and callbacks close over stale values.

`useReducer` solves this by keeping all related state in one object and updating it with a pure function. Instead of calling four separate setters, you dispatch a single action and the reducer returns the new state atomically:

```typescript
// src/components/InputBox.tsx

import React, { useReducer } from "react"

interface InputState {
  value:        string
  cursorOffset: number    // character index of the cursor within value
  historyIndex: number    // -1 means not in history mode
  draft:        string    // saved current input before entering history mode
}

type InputAction =
  | { type: "type";         char: string }
  | { type: "backspace" }
  | { type: "moveCursor";   delta: -1 | 1 }
  | { type: "historyUp";    entry: string }
  | { type: "historyDown";  entry: string | null }  // null = back to draft
  | { type: "newline" }
  | { type: "clear" }

function inputReducer(state: InputState, action: InputAction): InputState {
  switch (action.type) {
    case "type": {
      const before = state.value.slice(0, state.cursorOffset)
      const after  = state.value.slice(state.cursorOffset)
      return {
        ...state,
        value:        before + action.char + after,
        cursorOffset: state.cursorOffset + action.char.length,
      }
    }
    case "backspace": {
      if (state.cursorOffset === 0) return state
      const before = state.value.slice(0, state.cursorOffset - 1)
      const after  = state.value.slice(state.cursorOffset)
      return {
        ...state,
        value:        before + after,
        cursorOffset: state.cursorOffset - 1,
      }
    }
    case "moveCursor":
      return {
        ...state,
        cursorOffset: Math.max(
          0,
          Math.min(state.value.length, state.cursorOffset + action.delta)
        ),
      }
    case "historyUp":
      return {
        ...state,
        draft:        state.historyIndex === -1 ? state.value : state.draft,
        value:        action.entry,
        cursorOffset: action.entry.length,
        historyIndex: state.historyIndex + 1,
      }
    case "historyDown":
      return {
        ...state,
        value:        action.entry ?? state.draft,
        cursorOffset: (action.entry ?? state.draft).length,
        historyIndex: Math.max(-1, state.historyIndex - 1),
      }
    case "newline":
      return {
        ...state,
        value:        state.value.slice(0, state.cursorOffset) + "\n"
                      + state.value.slice(state.cursorOffset),
        cursorOffset: state.cursorOffset + 1,
      }
    case "clear":
      return { value: "", cursorOffset: 0, historyIndex: -1, draft: "" }
  }
}
```

The `useReducer` hook takes the reducer function and initial state. It returns the current state and a `dispatch` function:

```typescript
const [state, dispatch] = useReducer(inputReducer, {
  value:        "",
  cursorOffset: 0,
  historyIndex: -1,
  draft:        "",
})

// Typed dispatch — TypeScript checks that every action matches InputAction
dispatch({ type: "type", char: "h" })
dispatch({ type: "backspace" })
dispatch({ type: "moveCursor", delta: -1 })
```

Because `InputAction` is a discriminated union, TypeScript will error if you dispatch an action with the wrong shape or a misspelled `type`.

---

## 6.3 Command History

History lets the user press the up arrow to recall what they typed in previous sessions. The history needs to persist across restarts — so it lives on disk, not in memory.

The storage format is simple: each session appends submitted prompts to a JSON-lines file at `~/.my-assistant/history.json`. Reading it in reverse gives the most recent entries first.

```typescript
// src/history.ts

import { readFile, appendFile, mkdir } from "fs/promises"
import { homedir }                     from "os"
import { join }                        from "path"

const HISTORY_FILE = join(homedir(), ".my-assistant", "history.json")

interface HistoryEntry {
  value:     string
  timestamp: number
}

export async function addToHistory(value: string): Promise<void> {
  const entry: HistoryEntry = { value, timestamp: Date.now() }
  await mkdir(join(homedir(), ".my-assistant"), { recursive: true })
  await appendFile(HISTORY_FILE, JSON.stringify(entry) + "\n")
}

export async function loadHistory(limit = 100): Promise<string[]> {
  try {
    const raw     = await readFile(HISTORY_FILE, "utf-8")
    const entries = raw
      .split("\n")
      .filter(Boolean)
      .map(line => JSON.parse(line) as HistoryEntry)
      .reverse()          // most recent first
      .slice(0, limit)
      .map(e => e.value)

    // Remove consecutive duplicates
    return entries.filter((v, i) => i === 0 || v !== entries[i - 1])
  } catch {
    return []   // file does not exist yet
  }
}
```

The hook that wires history to the keyboard uses a `useRef` to store the loaded entries — we do not want a re-render every time the history array loads. The `draft` value is saved the moment the user first presses up, so pressing down all the way restores what they were typing:

```typescript
// src/hooks/useHistory.ts

import { useState, useRef, useEffect } from "react"
import { loadHistory }                  from "../history.js"

export function useHistory() {
  const entriesRef = useRef<string[]>([])

  useEffect(() => {
    loadHistory().then(entries => {
      entriesRef.current = entries
    })
  }, [])

  function getEntry(index: number): string | null {
    return entriesRef.current[index] ?? null
  }

  return { getEntry, total: () => entriesRef.current.length }
}
```

Inside the input component, up and down arrows dispatch to the reducer:

```typescript
const history = useHistory()

// In useInput callback:
if (key.upArrow) {
  const nextIndex = state.historyIndex + 1
  const entry     = history.getEntry(nextIndex)
  if (entry !== null) {
    dispatch({ type: "historyUp", entry })
  }
}

if (key.downArrow) {
  const prevIndex = state.historyIndex - 1
  const entry     = prevIndex >= 0 ? history.getEntry(prevIndex) : null
  dispatch({ type: "historyDown", entry })
}
```

---

## 6.4 Multi-line Input

A single Enter key submits the prompt. Shift+Enter inserts a newline. The `key` object from `useInput` has a `shift` boolean that distinguishes them:

```typescript
// In useInput callback:
if (key.return) {
  if (key.shift || key.meta) {
    // Shift+Enter or Option+Enter — insert a newline
    dispatch({ type: "newline" })
  } else {
    // Plain Enter — submit
    if (state.value.trim()) {
      onSubmit(state.value)
      await addToHistory(state.value)
      dispatch({ type: "clear" })
    }
  }
}
```

One additional case worth handling: a backslash at the end of a line followed by Enter, which is the Unix shell convention for line continuation. Update your `useInput` handler to detect it:

```typescript
// src/components/InputBox.tsx — in the useInput callback

if (key.return) {
  const atBackslash = state.value[state.cursorOffset - 1] === "\\"
  if (atBackslash) {
    // Replace the trailing \ with a newline
    dispatch({ type: "backspace" })
    dispatch({ type: "newline" })
  } else if (key.shift || key.meta) {
    dispatch({ type: "newline" })
  } else if (state.value.trim()) {
    onSubmit(state.value)
    addToHistory(state.value)
    dispatch({ type: "clear" })
  }
  return
}
```

When the input contains newlines, the displayed text wraps across multiple terminal rows. The cursor position must account for this: `cursorLine` is the visual row and `cursorColumn` is the display-width column within that row (important for wide characters like CJK glyphs that occupy two columns).

---

## 6.5 Cursor Movement

Left and right arrows move the cursor one character at a time. Home and End jump to the start and end of the current line. The reducer handles all of these with the `moveCursor` action and direct offset calculations:

```typescript
if (key.leftArrow) {
  dispatch({ type: "moveCursor", delta: -1 })
}

if (key.rightArrow) {
  dispatch({ type: "moveCursor", delta: 1 })
}

// Ctrl+A — go to start of line (bash convention)
if (key.ctrl && input === "a") {
  const lineStart = state.value.lastIndexOf("\n", state.cursorOffset - 1) + 1
  dispatch({ type: "moveCursor", delta: lineStart - state.cursorOffset })
}

// Ctrl+E — go to end of line
if (key.ctrl && input === "e") {
  const nextNewline = state.value.indexOf("\n", state.cursorOffset)
  const lineEnd     = nextNewline === -1 ? state.value.length : nextNewline
  dispatch({ type: "moveCursor", delta: lineEnd - state.cursorOffset })
}
```

An alternative to the reducer approach is a `Cursor` class that wraps the text and its offset together. Each method returns a new `Cursor` instead of mutating — you never have a cursor offset pointing past the end of the string:

```typescript
// src/utils/Cursor.ts

export class Cursor {
  constructor(
    readonly text:   string,
    readonly offset: number = 0,
  ) {}

  insert(char: string): Cursor {
    const before = this.text.slice(0, this.offset)
    const after  = this.text.slice(this.offset)
    return new Cursor(before + char + after, this.offset + char.length)
  }

  backspace(): Cursor {
    if (this.offset === 0) return this
    const before = this.text.slice(0, this.offset - 1)
    const after  = this.text.slice(this.offset)
    return new Cursor(before + after, this.offset - 1)
  }

  moveLeft():  Cursor { return new Cursor(this.text, Math.max(0, this.offset - 1)) }
  moveRight(): Cursor { return new Cursor(this.text, Math.min(this.text.length, this.offset + 1)) }
}
```

Our project uses the reducer from section 6.2, which stores the same data (`value` + `cursorOffset`) in plain state fields. Either approach works — the class form is useful if cursor operations need to compose across many callsites.

---

## 6.6 Paste Detection

When a user pastes a block of code, the terminal sends it as a rapid burst of characters. Without paste detection, the input handler fires once per character — the submission check could trigger mid-paste if the pasted text contains a newline.

Modern terminals support **bracketed paste mode**: the terminal wraps paste events with special escape sequences (`\x1b[200~` to start, `\x1b[201~` to end). Ink's keypress parser detects these sequences and sets an `isPasted` flag on the event.

Create `src/hooks/usePasteHandler.ts`:

```typescript
// src/hooks/usePasteHandler.ts

import { useState, useRef, useCallback } from "react"
import type { Key }                       from "ink"

const PASTE_TIMEOUT_MS = 100

export function usePasteHandler(onPaste: (text: string) => void) {
  const [isPasting, setIsPasting] = useState(false)
  const bufferRef  = useRef("")
  const timerRef   = useRef<ReturnType<typeof setTimeout> | null>(null)

  const flush = useCallback(() => {
    if (bufferRef.current) {
      onPaste(bufferRef.current)
      bufferRef.current = ""
    }
    setIsPasting(false)
    timerRef.current = null
  }, [onPaste])

  // Wrap the raw useInput handler — call this instead of your own onInput
  const wrappedOnInput = useCallback((input: string, key: Key, event: any) => {
    if (event?.keypress?.isPasted) {
      // This character came from a paste event
      setIsPasting(true)
      bufferRef.current += input

      // Reset the flush timer — we keep collecting until no more chars arrive
      if (timerRef.current) clearTimeout(timerRef.current)
      timerRef.current = setTimeout(flush, PASTE_TIMEOUT_MS)
      return
    }

    // Normal typed input — pass through
    return false
  }, [flush])

  return { wrappedOnInput, isPasting }
}
```

The key insight is the timeout: each pasted character resets a 100ms timer. Only after 100ms of silence does the buffer flush as a single paste event. This prevents the input handler from seeing individual paste characters as typed keystrokes.

---

## 6.7 Cancellation with `AbortController`

When the user presses Ctrl+C while the assistant is generating a response, the right behaviour is to cancel the in-progress API call — not exit the process. `AbortController` is the standard way to do this in JavaScript.

An `AbortController` has two parts: the `controller` you hold, and its `signal` you pass to any operation that should be cancellable. When you call `controller.abort()`, the signal fires and any operation listening to it stops:

```typescript
// src/utils/abortController.ts

export function createAbortController(): AbortController {
  return new AbortController()
}
```

Pass the signal into the Anthropic SDK call — the SDK will cancel the request when the signal fires:

```typescript
// src/main.ts — updated to accept a signal

export async function askClaude(
  prompt:  string,
  options: { model: string; signal?: AbortSignal }
): Promise<string> {
  const client = new Anthropic()

  const response = await client.messages.create(
    {
      model:      options.model,
      max_tokens: 1024,
      messages:   [{ role: "user", content: prompt }],
    },
    { signal: options.signal }   // ← the SDK respects this signal
  )

  const block = response.content[0]
  return block.type === "text" ? block.text : ""
}
```

In the UI, create the controller when a request starts and store it in a ref. When Ctrl+C arrives, call `abort()`. When the request completes, clear the ref:

```typescript
// src/components/App.tsx (updated)

import React, { useState, useRef } from "react"
import { useInput }                  from "ink"

function App({ model }: { model: string }) {
  const [isAsking, setIsAsking]   = useState(false)
  const [response, setResponse]   = useState("")
  const controllerRef             = useRef<AbortController | null>(null)

  useInput((input, key) => {
    // Ctrl+C while a request is running — cancel it
    if (key.ctrl && input === "c") {
      if (controllerRef.current) {
        controllerRef.current.abort()
        controllerRef.current = null
        setIsAsking(false)
        return
      }
      // No request running — exit
      process.exit(0)
    }
  })

  async function handleSubmit(prompt: string) {
    const controller        = new AbortController()
    controllerRef.current   = controller
    setIsAsking(true)
    setResponse("")

    try {
      const { askClaude } = await import("../main.js")
      const text = await askClaude(prompt, {
        model,
        signal: controller.signal,
      })
      setResponse(text)
    } catch (error) {
      if (error instanceof Error && error.name === "AbortError") {
        setResponse("(cancelled)")
      }
    } finally {
      controllerRef.current = null
      setIsAsking(false)
    }
  }

  // ... rest of component
}
```

Add `createChildAbortController` to `src/utils/abortController.ts` — a child controller that aborts when the parent aborts, but uses a `WeakRef` so the parent does not keep the child alive after it is no longer needed:

```typescript
// src/utils/abortController.ts

export function createChildAbortController(
  parent: AbortController
): AbortController {
  const child    = new AbortController()
  const childRef = new WeakRef(child)

  parent.signal.addEventListener("abort", () => {
    childRef.deref()?.abort(parent.signal.reason)
  })

  return child
}
```

`WeakRef` holds a reference to an object without preventing it from being garbage collected. `childRef.deref()` returns the child if it still exists, or `undefined` if it was collected. This prevents a memory leak where a long-lived parent controller accumulates references to every short-lived child controller it spawned.

---

## 6.8 Focus Management

When the UI has multiple interactive components — say, an input box and a file picker modal — only one should receive keyboard input at a time. This is **focus**. Ink has a built-in focus system based on `useFocus` and `useFocusManager`:

```typescript
import { useFocus, useFocusManager } from "ink"

function InputBox({ id }: { id: string }) {
  const { isFocused } = useFocus({ id })

  useInput((input, key) => {
    // Only handle input when this component is focused
  }, { isActive: isFocused })

  return (
    <Box borderStyle={isFocused ? "single" : undefined}>
      <Text dimColor={!isFocused}>{">"} input here</Text>
    </Box>
  )
}

function App() {
  const { focus } = useFocusManager()

  return (
    <Box flexDirection="column">
      <InputBox id="main-input" />
      <InputBox id="search-input" />
    </Box>
  )
}
```

A more advanced pattern is a focus stack: when a modal opens it pushes itself onto the stack and receives all keyboard events; when it closes it pops and focus returns to whatever was underneath. For our project, a simpler approach works: a single `focusedComponent` string in app state, and `useInput` on each component checks `{ isActive: focusedComponent === "input" }`.

---

## 6.9 The Complete Input Component

Putting everything together into `src/components/InputBox.tsx`:

```typescript
// src/components/InputBox.tsx

import React, { useReducer, useRef } from "react"
import { Box, Text, useInput }        from "ink"
import { useHistory }                 from "../hooks/useHistory.js"
import { usePasteHandler }            from "../hooks/usePasteHandler.js"
import { addToHistory }               from "../history.js"
import type { InputState, InputAction } from "../types.js"

function inputReducer(state: InputState, action: InputAction): InputState {
  // ... from section 6.2
}

interface InputBoxProps {
  onSubmit:  (value: string) => void
  disabled?: boolean
}

export function InputBox({ onSubmit, disabled }: InputBoxProps): React.ReactNode {
  const [state, dispatch] = useReducer(inputReducer, {
    value: "", cursorOffset: 0, historyIndex: -1, draft: "",
  })

  const history              = useHistory()
  const { wrappedOnInput,
          isPasting }        = usePasteHandler(pasted => {
    dispatch({ type: "type", char: pasted })
  })

  useInput((input, key, event) => {
    if (disabled) return

    // Let paste handler intercept paste events first
    if (wrappedOnInput(input, key, event) !== false) return

    if (key.return) {
      if (key.shift || key.meta) {
        dispatch({ type: "newline" })
      } else if (state.value.trim()) {
        onSubmit(state.value)
        addToHistory(state.value)
        dispatch({ type: "clear" })
      }
      return
    }

    if (key.backspace || key.delete) { dispatch({ type: "backspace" });      return }
    if (key.leftArrow)               { dispatch({ type: "moveCursor", delta: -1 }); return }
    if (key.rightArrow)              { dispatch({ type: "moveCursor", delta:  1 }); return }

    if (key.upArrow) {
      const entry = history.getEntry(state.historyIndex + 1)
      if (entry !== null) dispatch({ type: "historyUp", entry })
      return
    }

    if (key.downArrow) {
      const entry = state.historyIndex > 0
        ? history.getEntry(state.historyIndex - 1)
        : null
      dispatch({ type: "historyDown", entry })
      return
    }

    if (!key.ctrl && !key.meta && input) {
      dispatch({ type: "type", char: input })
    }
  })

  // Build displayed value with cursor block
  const before  = state.value.slice(0, state.cursorOffset)
  const after   = state.value.slice(state.cursorOffset)
  const cursor  = disabled ? "" : "█"

  return (
    <Box flexDirection="column" paddingLeft={1}>
      {isPasting && <Text dimColor>Pasting...</Text>}
      <Box>
        <Text color="cyan">{">"} </Text>
        <Text>{before}</Text>
        <Text backgroundColor="cyan" color="black">{cursor}</Text>
        <Text>{after}</Text>
      </Box>
    </Box>
  )
}
```

---

## Chapter Summary

| Concept | What it does |
|---|---|
| `useReducer` | Manages related state in one object updated atomically by a pure function |
| `InputAction` discriminated union | Each action type is typed separately — TypeScript catches wrong shapes |
| Command history | Entries stored on disk, loaded into a ref, navigated with up/down arrows |
| Draft preservation | First up-arrow press saves current input so down-arrow restores it |
| Multi-line input | `key.shift` distinguishes Shift+Enter (newline) from Enter (submit) |
| Cursor tracking | Offset into the string; separate `cursorLine`/`cursorColumn` for display |
| Bracketed paste | Terminal wraps pastes in escape sequences; handler buffers with a timeout |
| `AbortController` | Created per-request, signal passed to SDK, `abort()` called on Ctrl+C |
| `WeakRef` | Holds a reference without preventing garbage collection — used for child controllers |
| `isActive` on `useInput` | Pauses input handling without unmounting — the basis of focus management |
| Focus stack | Modal-style focus: push to give focus to a component, pop to return it |

Next chapter we connect all the pieces to the real Claude API — the agentic loop that drives the assistant from the first user message through every tool call to the final answer.
