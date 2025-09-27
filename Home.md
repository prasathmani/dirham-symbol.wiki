
### Basic Usage

```jsx
import { DirhamSymbol } from "dirham-symbol";

function App() {
  return (
    <div>
      <DirhamSymbol>100</DirhamSymbol>
    </div>
  );
}
```

### Custom Styling

```jsx
import { DirhamSymbol } from "dirham-symbol";

function App() {
  return (
    <div>
      <DirhamSymbol style={{ fontSize: "24px", color: "#gold" }}>1,500</DirhamSymbol>
    </div>
  );
}
```

### CSS Classes

The component includes default CSS classes that you can override:

```css
.dirham-symbol {
  font-size: 1.2em;
  color: #green;
}

.dirham-container {
  gap: 0.5rem;
}
```